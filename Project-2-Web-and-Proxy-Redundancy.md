## VYOS Configuration Changes

- Here is the main guide I followed: [GUIDE](https://sysadmins.co.za/achieving-high-availability-with-haproxy-and-keepalived-building-a-redundant-load-balancer/)

### Commands
- Here are the commands I added to both VYOS firewalls
- This top section mainly focuses about natting the main firewall eth0 interface to be able to display the webservers content through the HAProxy's virtual IP address. In addition to this, it is also focused on making it possible to ssh to the webserver through the Vyos wan IP address. 
```
set nat destination rule 30 description 'HTTP webserver forwarding'
set nat destination rule 30 destination address '10.0.17.112'
set nat destination rule 30 destination port '80'
set nat destination rule 30 inbound-interface 'eth0'
set nat destination rule 30 protocol 'tcp'
set nat destination rule 30 translation address '10.0.6.10'
set nat destination rule 30 translation port '80'
set nat destination rule 31 description 'SSH forwarding to webserver'
set nat destination rule 31 destination address '10.0.17.112'
set nat destination rule 31 destination port '22'
set nat destination rule 31 inbound-interface 'eth0'
set nat destination rule 31 protocol 'tcp'
set nat destination rule 31 translation address '10.0.5.100'
set nat destination rule 31 translation port '22'
```
- The main focus of these commands is adding in firewall rules to allow that traffic to pass
```
set firewall name WAN_IN rule 30 action 'accept'
set firewall name WAN_IN rule 30 description 'Allow HTTP traffic'
set firewall name WAN_IN rule 30 destination port '80'
set firewall name WAN_IN rule 30 protocol 'tcp'
set firewall name WAN_IN rule 31 action 'accept'
set firewall name WAN_IN rule 31 description 'Allow SSH traffic'
set firewall name WAN_IN rule 31 destination port '22'
set firewall name WAN_IN rule 31 protocol 'tcp'
```
- Here are the netplan configs for both HAProxy's, this is for HAProxy1
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.0.6.11/24
      gateway4: 10.0.6.1
      nameservers:
        addresses:
          - 10.0.6.1
```
- HAproxy2
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.0.6.12/24
      gateway4: 10.0.6.1
      nameservers:
        addresses:
          - 10.0.6.1
```
- Here is the HAProxy.cfg files for each server starting with HA1
```
frontend my_frontend
  bind *:80
  default_backend my_backend

backend my_backend
  balance roundrobin
  server server1 10.0.5.100:80 check
  server server2 10.0.5.101:80 check backup
```
- Server 2
```
frontend my_frontend
  bind *:80
  default_backend my_backend

backend my_backend
  balance roundrobin
  server server1 10.0.5.100:80 check
  server server2 10.0.5.101:80 check
```
- Here are the keepalive configs, starting with the first HAProxy server
```
vrrp_script chk_haproxy {
    script "killall -0 haproxy"   # Check if HAProxy process is running
    interval 2                    # Check every 2 seconds
    weight 2                      # Weight to influence master election
}

vrrp_instance VI_1 {
    state MASTER
    interface ens160                 # Network interface to bind to
    virtual_router_id 51
    priority 101                  # Higher priority on the primary server
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass YourPassword     # Set a strong authentication password
    }
    virtual_ipaddress {
        10.0.6.10              # Your VIP address
    }
    track_script {
        chk_haproxy
    }
}
```
- And for the 2nd server, the main change is the priority number
```
vrrp_script chk_haproxy {
    script "killall -0 haproxy"   # Check if HAProxy process is running
    interval 2                    # Check every 2 seconds
    weight 2                      # Weight to influence master election
}

vrrp_instance VI_1 {
    state MASTER
    interface ens160                 # Network interface to bind to
    virtual_router_id 51
    priority 100                  # Higher priority on the primary server
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass YourPassword     # Set a strong authentication password
    }
    virtual_ipaddress {
        10.0.6.10              # Your VIP address
    }
    track_script {
        chk_haproxy
    }
}
```
