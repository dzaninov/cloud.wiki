### Install
```
apt install sqlite postgresql unzip nginx nginx-extras
apt install php php-fpm php-curl php-zip php-sqlite3 php-pgsql php-apcu php-imagick
```

### Configure PHP
```
vi /etc/php/7.2/fpm/pool.d/www.conf
---------------------------------------------------
pm = ondemand
...
pm.max_children = 10
...
env[PATH] = /usr/local/bin:/usr/bin:/bin
---------------------------------------------------
```
```
vi /etc/php/7.2/fpm/php.ini
---------------------------------------------------
upload_max_filesize = 25M
post_max_size = 25M
...
opcache.enable=1
opcache.enable_cli=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.save_comments=1
opcache.revalidate_freq=1
---------------------------------------------------
service php7.2-fpm restart
```

### Configure nginx
```
vi /etc/nginx/nginx.conf
---------------------------------------------------
http {
    client_max_body_size 25M;
    server_tokens off;
    more_clear_headers Server;
...
    gzip off;
---------------------------------------------------
```
```
vi /etc/nginx/snippets/common.conf
---------------------------------------------------
index index.html index.htm index.php;
add_header X-Frame-Options "SAMEORIGIN";

location / {
    try_files $uri $uri/ =404;
}

location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
}

location ~ /\.ht {
    deny all;
}
---------------------------------------------------
```
```
vi /etc/nginx/sites-available/example.com
---------------------------------------------------
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/ssl-cert-example-com.pem;
    ssl_certificate_key /etc/ssl/private/ssl-cert-example-com.key;

    root /var/www/example.com;

    include snippets/common.conf;
}
---------------------------------------------------
```
```
mkdir /var/www/example.com

cd /etc/nginx/sites-enabled
rm default
ln -s ../sites-available/example.com

# run after SSL section setup
# service nginx restart
```

### Security check
```
# should show A rating
https://securityheaders.com
```