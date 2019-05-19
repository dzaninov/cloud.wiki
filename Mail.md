### Dovecot setup (IMAPS, auth)
```
apt install dovecot-imapd
adduser dovecot ssl-cert
```
```
vi /etc/dovecot/conf.d/10-auth.conf
---------------------------------------------------
auth_mechanisms = plain login
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/10-mail.conf
---------------------------------------------------
mail_location = maildir:~/Maildir
...
first_valid_uid = 1001
last_valid_uid = 2000
...
first_valid_gid = 1001
last_valid_gid = 2000
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/10-master.conf
---------------------------------------------------
  inet_listener imap {
    port = 0
  }
...
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
  }
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/20-imap.conf
---------------------------------------------------
protocol imap {
  ssl_cert = </etc/ssl/certs/ssl-cert-example-com.pem
  ssl_key = </etc/ssl/private/ssl-cert-example-com.key
---------------------------------------------------
```
Global ssl_cert and ssl_key must stay set to snakeoil for replication to work.

We did not buy us.example.com and uk.example.com certificates.
```
systemctl disable dovecot.socket
service dovecot restart
ufw allow 993/tcp
```

### Postfix Setup (SMTP, SMTPS)
```
apt install postfix

postconf -e 'home_mailbox = Maildir/'
mkdir -p /etc/skel/Maildir/new
mkdir -p /etc/skel/Maildir/cur
mkdir -p /etc/skel/Maildir/tmp
```
```
postconf -e 'inet_protocols = ipv4'
postconf -e 'smtpd_banner = $myhostname ESMTP Ready'
postconf -e 'smtpd_sasl_auth_enable = no'
postconf -e 'smtpd_sasl_type = dovecot'
postconf -e 'smtpd_relay_restrictions = permit_mynetworks,reject_unauth_destination'
postconf -e 'smtpd_recipient_restrictions = permit_mynetworks,defer_unauth_destination'
postconf -e 'smtpd_sasl_path = private/auth'
postconf -e 'smtpd_tls_security_level = may'
postconf -e 'smtp_tls_security_level = may'
postconf -e 'maximal_queue_lifetime = 1h'
postconf -e 'bounce_queue_lifetime = 1h'
```
```
vi /etc/postfix/main.cf
---------------------------------------------------
mydestination = $myhostname, localhost.example.com, localhost, example.com
---------------------------------------------------
```
```
vi /etc/postfix/master.cf
---------------------------------------------------
smtps     inet  n       -       y       -       -       smtpd
  -o smtpd_tls_wrappermode=yes
  -o smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-example-com.pem
  -o smtpd_tls_key_file=/etc/ssl/private/ssl-cert-example-com.key
  -o syslog_name=postfix/smtps
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_reject_unlisted_recipient=no
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
  -o smtpd_sender_restrictions=permit_sasl_authenticated,reject
  -o smtpd_recipient_restrictions=reject_non_fqdn_recipient,reject_unknown_recipient_domain,permit_sasl_authenticated,reject
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
---------------------------------------------------
```
Same as for Dovecot leave global certificate as snakeoil.

It will be used for port 25 incomming and outgoing mail.
```
service postfix restart
ufw allow 25/tcp
ufw allow 465/tcp
```

### User setup
```
adduser --shell /usr/sbin/nologin penguin
```
```
cat <<EOT > /etc/aliases
abuse:          penguin
admin:          penguin
administrator:  penguin
dmarc:          penguin
ftp:            penguin
hostmaster:     penguin
mailer-daemon:  penguin
news:           penguin
nobody:         penguin
noc:            penguin
postmaster:     penguin
root:           penguin
security:       penguin
ubuntu:         penguin
usenet:         penguin
uucp:           penguin
webmaster:      penguin
www:            penguin
EOT

newaliases
```

### Mail client
```
Server:	   example.com
IMAP Port: 993
SMTP Port: 465
Username:  penguin
Password:  same as linux
Security:  SSL/TLS
Method:    Normal password
```