### Server side filtering
```
apt-get install dovecot-sieve dovecot-managesieved dovecot-lmtpd
```
```
vi /etc/dovecot/conf.d/10-auth.conf
---------------------------------------------------
auth_username_format = %Ln
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/10-master.conf
---------------------------------------------------
service lmtp {
  unix_listener /var/spool/postfix/private/dovecot-lmtp {
    user = postfix
    group = postfix
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/20-lmtp.conf
---------------------------------------------------
protocol lmtp {
...
  mail_plugins = $mail_plugins sieve
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/20-managesieve.conf
---------------------------------------------------
protocol sieve {
  ssl_cert = </etc/ssl/certs/ssl-cert-example-com.pem
  ssl_key = </etc/ssl/private/ssl-cert-example-com.key
---------------------------------------------------
```
```
service dovecot restart
```
```
postconf -e 'mailbox_transport = lmtp:unix:private/dovecot-lmtp'
postconf -e 'virtual_transport = lmtp:unix:private/dovecot-lmtp'
service postfix restart
```
```
vi /root/toggle
---------------------------------------------------
for PORT in 22 4190
---------------------------------------------------
```
Use knockd to open port 4190.

Install Sieve Thunderbird Add-on.

Server settings now has Sieve settings.

### Sample Sieve script
```
---------------------------------------------------
require "fileinto";
if address :is :all "from" "penguin@gmail.com"
{
    fileinto "Trash";
}
---------------------------------------------------
```
Make the script active.
