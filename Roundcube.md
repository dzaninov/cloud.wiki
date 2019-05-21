### Alternative to Nextcloud Webmail client

**Advantages:**
- More features than Nextxloud mail
- Decrypt emails using Mailvelope from the browser

**Disadvantages:**
- No synced contacts
- No security scan available to check the configuration

#### Install Roundcube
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
