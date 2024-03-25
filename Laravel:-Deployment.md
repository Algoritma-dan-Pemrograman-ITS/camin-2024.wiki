## Deployment Laravel
Deployment Laravel adalah proses memindahkan aplikasi Laravel dari lingkungan pengembangan ke lingkungan produksi agar dapat diakses oleh pengguna. Proses ini melibatkan beberapa langkah, seperti konfigurasi server web, manajemen basis data, dan penyesuaian kode aplikasi untuk lingkungan produksi.

## Buat Shell Scripting

```shell
#!/bin/bash

#Update
sudo apt-get update -y

#Install dependencies and add PHP8.0 repository
sudo apt-get install  ca-certificates apt-transport-https software-properties-common -y
sudo add-apt-repository ppa:ondrej/php -y

# install nginx
sudo apt-get install nginx -y

#install PHP8.0 version to run the Laravel Project
sudo apt-get update -y
sudo apt-get install php8.0-common php8.0-cli -y

# install PHP package
sudo apt-get install php8.0-mbstring php8.0-xml unzip composer -y
sudo apt-get install php8.0-curl php8.0-mysql php8.0-fpm -y

# install MYSQL
sudo apt-get install mysql-server -y

# Set MYSQL password
sudo apt-get install debconf-utils -y
debconf-set-selections <<< 'mysql-server mysql-server/root_password_again password root'
sudo debconf-set-selections <<< "mysql-server mysql-server/root_password_again password root"

```

## Buat Nginx configuration
Di sites-enable

```shell
server {
        listen 80;
        root /var/www/project/public;
        index index.php index.html index.htm index.nginx-debian.html;

        server_name localhost atau nama domain anda (ganti jangan lupa);

        location / {
                try_files $uri $uri/ /index.php?$query_string;
        }

        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        }

        location ~ /\.ht {
                deny all;
        }
}
```

## Upload Laravel project

```shell
git clone https://github.com/rosyhaqqy/contoh-alpro.git
```

## Buat new Database
Access MySQL
```shell
sudo mysql -u root -p <- default null password

CREATE DATABASE DATABASE_NAME;
CREATE USER 'USER'@'%' IDENTIFIED BY 'PASSWORD';
GRANT ALL PRIVILEGES ON DATABASE_NAME.* TO 'USER'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

## Buat Env

```
sudo cp .env.example .env
sudo nano /var/www/project/.env
```
### Edit .env file
config the DB_DATABASE, DB_USERNAME, DB_PASSWORD and other.

```shell
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```
## Composer

### Composer Install
```
sudo composer install
```

###  Composer Update(optional)

```
sudo composer update
```

### Upgrade Composer 
```
sudo which composer
sudo php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
sudo php composer-setup.php --install-dir=/usr/bin --filename=composer
```

## Artisan
```
sudo php artisan key:generate
sudo php artisan migrate
```

## Some Command
```
sudo service nginx reload
```
## Tambah SSL

```
sudo snap install --classic certbot
```
```
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```
```
sudo certbot --nginx
```


### Referensi utama
- https://github.com/danielcristho/deploy-lemp