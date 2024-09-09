# Network Redundancy

### Setting up the VYOS VM's

### VYOS1

- First we are going to setup the VYOS1 vm. This is one of our two redundant VYOS firewalls on our network. We can set it up by pasting in these configuration settings into an ssh session from our xubuntu-wan.

```
set high-availability vrrp group langroup0 address 10.0.5.1/24
set high-availability vrrp group langroup0 interface 'eth1'
set high-availability vrrp group langroup0 vrid '10'
set high-availability vrrp group optgroup0 address 10.0.6.1/24
set high-availability vrrp group optgroup0 interface 'eth2'
set high-availability vrrp group optgroup0 vrid '20'
set high-availability vrrp group wangroup12 address 10.0.17.112/24
set high-availability vrrp group wangroup12 interface 'eth0'
set high-availability vrrp group wangroup12 vrid '162'
set interfaces ethernet eth0 address '10.0.17.22/24'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth2 address '10.0.6.2/24'
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding allow-from '10.0.6.0/24'
set service dns forwarding listen-address '10.0.5.2'
set service dns forwarding listen-address '10.0.6.2'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos1'
set system name-server '10.0.17.2'
```

### VYOS2

- Now we are going to setup the second VYOS firewall like above using a similar, but edited configuration:

```
set high-availability vrrp group langroup0 address 10.0.5.1/24
set high-availability vrrp group langroup0 interface 'eth1'
set high-availability vrrp group langroup0 vrid '10'
set high-availability vrrp group optgroup0 address 10.0.6.1/24
set high-availability vrrp group optgroup0 interface 'eth2'
set high-availability vrrp group optgroup0 vrid '20'
set high-availability vrrp group wangroup12 address 10.0.17.112/24
set high-availability vrrp group wangroup12 interface 'eth0'
set high-availability vrrp group wangroup12 vrid '162'
set interfaces ethernet eth0 address '10.0.17.82/24'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth2 address '10.0.6.3/24'
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding allow-from '10.0.6.0/24'
set service dns forwarding listen-address '10.0.5.3'
set service dns forwarding listen-address '10.0.6.3'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos2'
set system name-server '10.0.17.2'
```

### Setting up Xubuntu-WAN and Xubuntu-LAN

- Setting up our Xubuntu boxes are a lot more user friendly than the VYOS vm's. On the xubuntu-wan VM, open a terminal window and fill it out like this:

![image](https://github.com/user-attachments/assets/1b1628bd-19fc-4c2d-b659-73083dc398ce)

- Exit that menu, and turn off and on the interface.
- For the xubuntu-lan box, setup your nmtui to look like this:

![image](https://github.com/user-attachments/assets/6ab89bde-9462-4b2c-b777-7031058c8b17)

- The Gateway and DNS server setup will only work given you've setup vrrp correctly (which if you've followed the commands I've listed should be correct.)