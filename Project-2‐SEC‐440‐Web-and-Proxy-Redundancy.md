## VYOS Configuration Changes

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

