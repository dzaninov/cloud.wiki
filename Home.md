## Personal Cloud Wiki

Wiki to setup a AWS EC2 Ubuntu cluster to be used as a personal:
- DNS - bind9 in master/slave configuration
- SMTP - postfix with opendkim (DKIM, SPF and DMARC)
- IMAPS - dovecot
- XMPP - Prosody
- NextCloud - nginx, php-fpm, postgres (File sharing, CalDAV, CardDAV, WebDAV, ...)

Emails are automatically encrypted using GPG and replicated on arrival to any of the
two servers.
The whole setup can run on t3.nano EC2 instance with only 512 MB of memory.

Use the sidebar to navigate pages.
