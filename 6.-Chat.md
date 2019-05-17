### Install
```
apt install prosody
prosodyctl adduser penguin@example.com
```
```
cd /etc/prosody/certs
rm *
ln -s /etc/ssl/private/ssl-cert-example-com.key example.com.key
ln -s /etc/ssl/certs/ssl-cert-example-com.pem example.com.crt
ln -s example.com.key https.key       # for BOSH
ln -s example.com.crt https.crt       # for BOSH
```
```
vi /etc//prosody/prosody.cfg.lua
---------------------------------------------------
                "bosh"; -- Enable BOSH clients, aka "Jabber over HTTP"
...
VirtualHost "example.com"
--      certificate = "/path/to/example.crt"
---------------------------------------------------
service restart prosody
```
```
vi /root/fw
---------------------------------------------------
ufw allow 5222/tcp
---------------------------------------------------
```

### Nginx configuration

Use HTTPS instead of port 5222 to go around corporate filtering
```
/etc/nginx/sites-enabled/example.com
---------------------------------------------------
server {
...
    location /bosh {
        proxy_pass  https://localhost:5281/http-bind;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_buffering off;
        tcp_nodelay on;
    }
}
---------------------------------------------------
service nginx restart
```

### Client configuration
```
Username:       penguin
Domain:         example.com
Password:       as set by prosodyctl adduser
Connect server: example.com

Standard XMPP:
Port:           5222
URL:            Empty

BOSH XMPP:
Port:           443
URL:            https://example.com/bosh
```

### Web client
```
apt install make npm
git clone https://github.com/conversejs/converse.js.git
cd converse.js
make dist
```