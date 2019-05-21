Alternative to using NextClout mail client.

### Install Roundcube
- More features than NextCloud mail
- Possible to decript emails using Mailvelope
- No synced contacts
- No security scan available to check the configuration
- Installs apache which needs to be removed
```
apt install roundcube-sqlite3 roundcube
apt remove apache*
apt autoremove

ln -s /var/lib/roundcube /var/www/example.com
```
```
vi /etc/roundcube/config.inc.php
---------------------------------------------------
$config['default_host'] = 'ssl://example.com';
$config['smtp_server'] = 'ssl://example.com';
$config['smtp_port'] = 465;
---------------------------------------------------
```
Access using:
https://example.com/roundcube
