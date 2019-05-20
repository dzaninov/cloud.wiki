### Download Nextcloud
```
cd /var/lib
wget https://download.nextcloud.com/server/releases/latest.zip
unzip latest.zip
rm latest.zip
mkdir nextcloud/data
chown -R www-data:www-data nextcloud
ln -s /var/lib/nextcloud /var/www/example.com
```

### Configure nginx
```
vi /etc/nginx/snippets/nextcloud.conf
---------------------------------------------------
# Add headers to serve security related headers
# Before enabling Strict-Transport-Security headers please read into this
# topic first.
add_header Strict-Transport-Security "max-age=15768000; includeSubDomains; preload;";
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header X-Robots-Tag none;
add_header X-Download-Options noopen;
add_header X-Permitted-Cross-Domain-Policies none;
add_header Referrer-Policy no-referrer;

location = /robots.txt {
    allow all;
    log_not_found off;
    access_log off;
}

# The following 2 rules are only needed for the user_webfinger app.
# Uncomment it if you're planning to use this app.
# rewrite ^/.well-known/host-meta /nextcloud/public.php?service=host-meta
# last;
#rewrite ^/.well-known/host-meta.json
# /nextcloud/public.php?service=host-meta-json last;

location = /.well-known/carddav {
    return 301 $scheme://$host/nextcloud/remote.php/dav;
}
location = /.well-known/caldav {
    return 301 $scheme://$host/nextcloud/remote.php/dav;
}

location /.well-known/acme-challenge { }

location ^~ /nextcloud {

    # set max upload size
    client_max_body_size 512M;
    fastcgi_buffers 64 4K;

    # Enable gzip but do not remove ETag headers
    gzip on;
    gzip_vary on;
    gzip_comp_level 4;
    gzip_min_length 256;
    gzip_proxied expired no-cache no-store private no_last_modified no_etag auth;
    gzip_types application/atom+xml application/javascript application/json application/ld+json application/manifest+json application/rss+xml application/vnd.geo+json application/vnd.ms-fontobject application/x-font-ttf application/x-web-app-manifest+json application/xhtml+xml application/xml font/opentype image/bmp image/svg+xml image/x-icon text/cache-manifest text/css text/plain text/vcard text/vnd.rim.location.xloc text/vtt text/x-component text/x-cross-domain-policy;

    # Uncomment if your server is build with the ngx_pagespeed module
    # This module is currently not supported.
    #pagespeed off;

    location /nextcloud {
        rewrite ^ /nextcloud/index.php$request_uri;
    }

    location ~ ^/nextcloud/(?:build|tests|config|lib|3rdparty|templates|data)/ {
        deny all;
    }
    location ~ ^/nextcloud/(?:\.|autotest|occ|issue|indie|db_|console) {
        deny all;
    }

    location ~ ^/nextcloud/(?:index|remote|public|cron|core/ajax/update|status|ocs/v[12]|updater/.+|ocs-provider/.+)\.php(?:$|/) {
        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_param HTTPS on;
        #Avoid sending the security headers twice
        fastcgi_param modHeadersAvailable true;
        fastcgi_param front_controller_active true;
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
        #fastcgi_pass php-handler;
        fastcgi_intercept_errors on;
        fastcgi_request_buffering off;
    }

    location ~ ^/nextcloud/(?:updater|ocs-provider)(?:$|/) {
        try_files $uri/ =404;
        index index.php;
    }

    # Adding the cache control header for js and css files
    # Make sure it is BELOW the PHP block
    location ~ \.(?:css|js|woff|svg|gif)$ {
        try_files $uri /nextcloud/index.php$request_uri;
        add_header Cache-Control "public, max-age=15778463";
        # Add headers to serve security related headers  (It is intended
        # to have those duplicated to the ones above)
        # Before enabling Strict-Transport-Security headers please read
        # into this topic first.
        add_header Strict-Transport-Security "max-age=15768000;
        # includeSubDomains; preload;";
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header X-Robots-Tag none;
        add_header X-Download-Options noopen;
        add_header X-Permitted-Cross-Domain-Policies none;
        # Optional: Don't log access to assets
        access_log off;
    }

    location ~ \.(?:png|html|ttf|ico|jpg|jpeg)$ {
        try_files $uri /nextcloud/index.php$request_uri;
        # Optional: Don't log access to other assets
        access_log off;
    }
}
---------------------------------------------------
```
```
vi /var/www/example.com/index.html
---------------------------------------------------
<meta http-equiv="refresh" content="0; url=https://example.com/nextcloud/" />
---------------------------------------------------
```
```
vi /etc/nginx/sites-available/example.com
---------------------------------------------------
server {
...
    include snippets/nextcloud.conf;
---------------------------------------------------
service nginx restart
```

### Setup NextCloud

Pick SQLite as database:
https://example.com/nextcloud
```
sudo -u postgres psql -d template1
> create user "www-data" createdb;
> create database nextcloud owner "www-data";
```
```
su -s /bin/bash www-data
php /var/www/example.com/nextcloud/occ db:convert-type --all-apps pgsql www-data /var/run/postgresql nextcloud
> press enter when prompted for password
```
```
vi /var/www/example.com/nextcloud/config/config.php
---------------------------------------------------
  array (
    0 => 'example.com',
  ),
  'datadirectory' => '/var/lib/nextcloud/data',
  'memcache.local' => '\OC\Memcache\APCu',
...
  'overwrite.cli.url' => 'https://example.com/nextcloud',
---------------------------------------------------
service php7.2-fpm restart
```

### Check configuration

Scan for setup issues:

https://example.com/nextcloud/settings/admin/overview

Scan for security issues:

https://scan.nextcloud.com

### Client setup

CardDAV and CalDAV URL:

https://example.com/nextcloud/remote.php/dav

Thunderbird CardBook CardDAV URL:

https://example.com/nextcloud/remote.php/carddav

Thunderbird Lightning CalDAV URL:

https://example.com/nextcloud/remote.php/dav/calendars/penguin/personal

WebDAV URL:

https://example.com/nextcloud/remote.php/webdav

Install DAVdroid on the phone to sync calendar and contacts

If using S3 reduce Windows client poll interval to every 15 minutes
```
edit %appdata%\Nextcloud\nextcloud.cfg
vi $HOME/.var/app/org.nextcloud.Nextcloud/data/data/Nextcloud/nextcloud.cfg
---------------------------------------------------
[Nextcloud]
remotePollInterval=900000
---------------------------------------------------
```
https://doc.owncloud.org/desktop/latest/advancedusage.html
