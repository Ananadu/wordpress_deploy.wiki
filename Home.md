Lemp setup in ECR2
=================================
Install and configure Nginx as the web server.


1. sudo apt install nginx
1. sudo systemctl enable nginx
1. sudo systemctl start nginx
1. sudo systemctl status nginx 


If firewall is active/going to enable we need to allow NGINX with firewall we using here ufw

* sudo ufw app list
* sudo ufw allow 'Nginx HTTP'
* sudo ufw allow 'Nginx HTTPS'
* sudo ufw allow ssh
* sudo ufw status
* sudo ufw enable


restart nginx :

sudo systemctl restart nginx

http://explorelinux.ddns.net/

Install and configure mysql server 

* sudo apt install mysql-server 
* sudo mysql_secure_installation
* sudo systemctl restart mysql
* sudo systemctl enable mysql

If you enabled ufw allow traffic to mysql on its default port 3306 

   * sudo ufw allow from any to any port 3306 proto tcp


Install and setup PHP :

* apt install php-fpm php-mysql php php-curl php-gd php-intl php-zip 
* add-apt-repository ppa:ondrej/php
* apt-get install php8.1-fpm
* sudo systemctl enable php8.1-fpm
* sudo systemctl start php8.1-fpm


