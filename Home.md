## Personal Cloud Wiki

Wiki to setup a pair of low cost compute instances to be used as personal:

### DNS servers
- bind9 in master/slave configuration

### Mail servers
- postfix (SMTP, SMTPS)
- dovecot (IMAPS)
- opendkim (DKIM)
- SPF and DMARC
- sieve (server side filtering)
- instant mail replication
- GPG mail encryption on arrival

### Chat server
- Prosody (XMPP) 
- BOSH (XMPP over HTTPS)
- Converse.js (Web client)

### Web server (LAMP stack)
- Nginx (HTTP, HTTPS)
- PHP-FPM
- PostgreSQL

### NextCloud
- Calendar (CalDAV)
- Contacts (CardDAV)
- File sharing (WebDAV)
