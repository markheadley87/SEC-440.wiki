## Database Redundancy
### Configuring u1-u3

- To start this tech journal, we need to configure the network interfaces for our database VMs. These configs should look like this using netplan (making sure to assign the correct IP addresses):

![image](https://github.com/user-attachments/assets/b2d19603-f4b9-40ef-a11e-c47fdc175c7f)

- Once you have the configs set, make sure to test them and apply them using ```sudo netplan apply```

### Setting up MariaDB

- To setup mariaDB, we need to install it. Install it using these commands: ```sudo apt install mariadb-server``` and setup the config file ```/etc/mysql/mariadb.conf.d/60-galera.cnf``` like this. Make sure to emulate this on all 3 VMs with the appropriate IP addresses.

![image](https://github.com/user-attachments/assets/518ec996-9cb5-417c-959e-c9a76bf4e54c)

- Also make sure to go into the 50-server.cnf file and comment out the "bind-address" line.

- Once all the configs are setup, you should see at least one host in the galera cluster:

![image](https://github.com/user-attachments/assets/ff5e7a58-d026-4137-9fa2-2acc6a62b0e5)

### Securing the database

- I secured the database by starting a secure database with mariadb using this command: ```sudo mariadb-secure-installation```

- It pops up some options, here's what I chose:
- Unix_socket auth: n
- Root pass change: n
- Remove anon users: Y
- Disallow root login: n
- Remove test database: Y
- Reload privilege tables: Y

- The above screenshot also shows that my cluster is synchronized so that's good.

### Load Balancing

- Now to setup load balancing, I just modified our haproxy config so it looked like this on both:

![image](https://github.com/user-attachments/assets/bb477295-2688-4576-96bf-e33ef172703e)

- Once that file was saved, I restarted HAProxy

### Setting up the Webservers

- I installed php to do my database by running these commands on both machines:
```
setsebool -P httpd_can_network_connect_db on
sudo yum install php php-mysql
sudo systemctl restart httpd.service
```
- Once installed, I wrote my php and html files which should look like this

![image](https://github.com/user-attachments/assets/33c25f09-4bbe-4049-a206-ca798ea33b88)

![image](https://github.com/user-attachments/assets/d4d73324-4bb5-4c90-a810-ecf32464c5c9)

- I then inputted data into the database to use the code with a database table looking like this:

![image](https://github.com/user-attachments/assets/d9d478ca-8b58-4834-8d70-d47519f485c4)


