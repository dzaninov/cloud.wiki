## Cloud Wiki

Wiki to setup a AWS EC2 Ubuntu cluster to be used as a personal:
- DNS (master/slave)
- SMTP (with DKIM, SPF and DMARC)
- IMAP
- XMPP
- CalDAV
- CardDAV
- WebDAV
- File sharing

Using:
- bind9
- postfix
- dovecot
- nginx
- php-fpm
- postgres
- OpenSSL
- NextCloud
- Prosody
- lsyncd
- rsync
- sftp
- ssh
- fail2ban
- opendkim
- knockd
- ufw

Emails are automatically encrypted using GPG and replicated on arrival to any of the
two servers.
The whole setup can run on t3.nano EC2 instance with only 512 MB of memory.

Use the sidebar to navigate pages.
