## Developer Installation
Development environment has been tested in Ubuntu v16.04. Initial requirements include PHP 7.2, Nginx, Redis, NodeJS, Composer and MySQL.

### 1. Install php 7.2
```
sudo apt-get update
sudo apt-get install python-software-properties -y
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php-pear php7.2-curl php7.2-fpm php7.2-dev php7.2-gd php7.2-mbstring php7.2-zip php7.2-mysql php7.2-xml php7.2-bcmath -y
```

### 2. Install Nginx
```
wget https://nginx.org/download/nginx-1.14.0.tar.gz

tar -zxvf nginx-1.14.0.tar.gz

sudo apt-get install build-essential libpcre3 libpcre3-dev zlib1g-dev libssl-dev libgd-dev -y

cd nginx-1.14.0/

./configure --sbin-path=/usr/bin/nginx --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --with-pcre --pid-path=/var/run/nginx.pid --with-http_ssl_module --with-http_image_filter_module=dynamic --modules-path=/etc/nginx/modules --with-http_v2_module

make

sudo make install

# Check the configuration
sudo nginx -V

# Start Nginx
sudo nginx
```
### 3. Configure Nginx
To start automatically on VM startup.
```
sudo nano /lib/systemd/system/nginx.service

# Copy the following into the above file
[Unit]
Description=The NGINX HTTP and reverse proxy server
After=syslog.target network.target remote-fs.target nss-lookup.target

[Service]
Type=forking
PIDFile=/var/run/nginx.pid
ExecStartPre=/usr/bin/nginx -t
ExecStart=/usr/bin/nginx
ExecReload=/usr/bin/nginx -s reload
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### Enable Nginx
```
sudo systemctl enable nginx
```

### 4. Install MySQL Server & Setup Database
```
sudo apt update
sudo apt install mysql-server 

## Create database
```
*** @all TODO Database Setup instructions w/Laravel migrations (once complete features developed and merged to master) ***

### 5. Install Redis
```
wget http://download.redis.io/releases/redis-4.0.10.tar.gz
tar xzf redis-4.0.10.tar.gz
cd redis-4.0.10
make 

# Start the service
cd src
./redis-server

# Start the service and run in backround
cd src
./redis-server --daemonize yes

# Check service is running in background
ps aux | grep redis

# Test the service is running, should see PONG response
cd src
./redis-cli ping
```

### 6. Install Node.js
``` 
sudo apt-get install curl

curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 7. Install Composer
``` 
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === '544e09ee996cdf60ece3804abc52599c22b1f40f4323403c44d44fdfdd586475ca9813a858088ffbc1f233e9b180f061') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer
```
### 8. Install git and clone project

```bash
sudo apt-get install git
cd ~ #go to your home folder
git clone https://github.com/bytecap/bytecap-laravel.git
```

### 9. Run Composer install
From the project directory:
```
composer install
```
### 10. change owner for nginx
```bash
sudo chown -R www-data storage  
sudo chown -R www-data bootstrap/cache 
```
### 11. Copy your own .env
```bash
cp .env.example .env
```

### 12. Create laravel key
```bash
 php artisan key:generate
```

### 13. copy nginx config file

```bash
cd /bytecap-laravel/deployment/
sudo cp nginx.conf /etc/nginx

# edit username in http->server->root (replace chris with your username)
# root /home/yourusername/bytecap-laravel/public;
sudo nano /etc/nginx/nginx.conf

# restart nginx
sudo systemctl restart nginx
```
