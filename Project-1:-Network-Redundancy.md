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

### Setting up MFA for SSH on the webserver

- Setting up MFA while SE Linux is slightly difficult if you don't prep the VM properly. This can be done by logging into the box, and creating a sudo user. Mine will be called "mark" as thats my name. In addition to this, once the user is created, while on the webserver VM, run the command ```ssh mark@localhost``` to create the .ssh file in mark's home directory. This is important and we will need this later. We will be mainly following commands from [this](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-8) tutorial, but doing slight modifications for our own purposes. (These steps like sshing to my localhost user and making sure a non root user was created were the reasons why this part of the lab worked, not doing some of these steps made it incredibly difficult if not impossible given SE Linux was enabled.) 

- First we need to install the epel repositories, we can do that by running this command:

```
sudo yum install epel-release
```
- Which should look like this: 

![image](https://github.com/user-attachments/assets/d81ec410-099f-4572-9da8-4d29052c7bcd)

- Then to create the QR code for scanning into an authenticator app, we install a dependency "qrencode" before installing google-authenticator (This allows us to not type a 22 char code string)
- So we run these two commands

```
sudo yum install qrencode
sudo yum install google-authenticator
```

- Once those are installed, we can run the google authenticator command while logged into our "mark" user

```
google-authenticator
```

- There will be some questions asked to you, follow these answers:

```
Do you want authentication tokens to be time-based (y/n) y
```
```
Do you want me to update your "~/.google_authenticator" file (y/n) y
```
```
Do you want to disallow multiple uses of the same authentication
token? This restricts you to one login about every 30s, but it increases
your chances to notice or even prevent man-in-the-middle attacks (y/n) y
```
```
By default, a new token is generated every 30 seconds by the mobile app.
In order to compensate for possible time-skew between the client and the server,
we allow an extra token before and after the current time. This allows for a
time skew of up to 30 seconds between authentication server and client. If you
experience problems with poor time synchronization, you can increase the window
from its default size of 3 permitted codes (one previous code, the current
code, the next code) to 17 permitted codes (the 8 previous codes, the current
code, and the 8 next codes). This will permit for a time skew of up to 4 minutes
between client and server.
Do you want to do so? (y/n) n
```
```
If the computer that you are logging into isn't hardened against brute-force
login attempts, you can enable rate-limiting for the authentication module.
By default, this limits attackers to no more than 3 login attempts every 30s.
Do you want to enable rate-limiting (y/n) y
```

- Once this is all setup, move the .google_authenticator file into the .ssh file created when we ssh'd into our localhost

```
mv .google_authenticator .ssh/.google_authenticator
```

- Now we are going to modify our ssh cfg files so they use the MFA codes on our phone to login. 
- First we modify the pam.d file. 

```
sudo nano /etc/pam.d/sshd
```

- Add this to the bottom of the file: 
```
auth       required     pam_google_authenticator.so secret=/home/${USER}/.ssh/google_authenticator nullok
```

- Now we modify our ssh_d config:
```
sudo nano /etc/ssh/sshd_config
```

- Once in the file, make changes to these lines:
```
ChallengeResponseAuthentication yes
```
- Disallow root login:
```
PermitRootLogin no
```
- And make sure to use the PAM file:
```
UsePAM yes
```
- Now save those cfg files, exit out of the ssh session, and try to login, it should now work like this:

![image](https://github.com/user-attachments/assets/389b9bf5-8532-4540-a18b-408b5189e7d7)

### Setting up HTTPD to be viewed

- The webserver should have a webpage accessible from our xubuntu-lan VM, lets get that started:
- First we need to install the httpd service
```
sudo yum install httpd
```
- Then we need to enable it
```
sudo systemctl start httpd
sudo systemctl enable httpd
```
- Then we need to use firewall-cmd to open the port in the webserver to allow traffic
```
sudo firewall-cmd --zone=public --permanent --allow-port=80/tcp
```
- This should allow traffic into the webserver on port 80, lets see if that worked. 

![image](https://github.com/user-attachments/assets/72eec932-e2e3-4851-ad68-9ddd00e37237)

- Awesome! It worked, lets change the default page so it shows our name and class:

```
sudo nano /var/www/html/index.html
```
- Delete the contents and add something like "Mark H, SEC-440"
- Once saved, lets refresh the page:

![image](https://github.com/user-attachments/assets/d64735d4-cc6d-400d-a87a-cc263c289f9f)

### Portforwarding the webserver to WAN

- Using the VYOS configuration commands below, it shouldn't take much to portforward the webserver to be able to access it from my WAN firewall address (10.0.17.112)

```
set nat destination rule 30 description 'HTTP webserver forwarding'
set nat destination rule 30 inbound-interface 'eth0'
set nat destination rule 30 destination address '10.0.17.112'
set nat destination rule 30 destination port '80'
set nat destination rule 30 translation address '10.0.5.100'
set nat destination rule 30 translation port '80'
set nat destination rule 30 protocol tcp
commit
save
```
- Then we also add firewall rules to allow the traffic through:
```
set firewall name WAN_IN rule 30 action 'accept'
set firewall name WAN_IN rule 30 description 'Allow HTTP traffic'
set firewall name WAN_IN rule 30 destination port '80'
set firewall name WAN_IN rule 30 protocol 'tcp'
commit
save
```
### Portforwarding SSH to webserver

- This follows the same structure as the HTTP port
```
set nat destination rule 31 description 'SSH forwarding to webserver'
set nat destination rule 31 inbound-interface 'eth0'
set nat destination rule 31 destination address '10.0.17.112'
set nat destination rule 31 destination port '22'
set nat destination rule 31 translation address '10.0.5.100'
set nat destination rule 31 translation port '22'
set nat destination rule 31 protocol tcp
commit
save
```
- And then the firewall rules again:
```
set firewall name WAN_IN rule 31 action 'accept'
set firewall name WAN_IN rule 31 description 'Allow SSH traffic'
set firewall name WAN_IN rule 31 destination port '22'
set firewall name WAN_IN rule 31 protocol 'tcp'
commit
save
```


