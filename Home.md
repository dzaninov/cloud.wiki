## Personal Cloud Wiki

Instructions to setup a pair of low cost compute instances to be used as personal:

### [DNS servers](./DNS-Servers)
- bind9 in master/slave configuration

### [Mail servers](./Mail)
- postfix (SMTP, SMTPS)
- dovecot (IMAPS)
- opendkim (DKIM)
- SPF and DMARC
- sieve (server side filtering)
- instant mail replication
- GPG mail encryption on arrival

### [Chat server](./Chat)
- Prosody (XMPP) 
- BOSH (XMPP over HTTPS)
- Converse.js (Web client)

### [Web server (LAMP stack)](./LAMP)
- Nginx (HTTP, HTTPS)
- PHP-FPM
- PostgreSQL

### [Nextcloud](./Nextcloud)
- Calendar (CalDAV)
- Contacts (CardDAV)
- File sharing (WebDAV)
