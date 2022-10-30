1. make sure you have an internet connection

2. Install command

> sudo yum install httpd -y

3. Allow appache through the firewall

> firewall-cmd --open-port=80/tcp

4. start apache

> systemctl start httpd

5. Enter ip address into browser to confirm installation and function