### Automatic ban
```
apt install fail2ban
```
```
vi /etc/fail2ban/jail.local
---------------------------------------------------
[DEFAULT]
mode = aggressive

[recidive]
enabled = true

[sshd]
enabled = true

[postfix]
enabled = true

[dovecot]
enabled = true

[postfix-sasl]
enabled = true

[nginx-http-auth]
enabled = true

[nginx-limit-req]
enabled = true

[nginx-botsearch]
enabled = true

[roundcube-auth]
enabled = true
---------------------------------------------------
```
```
touch /var/log/roundcube/errors
chown www-data:www-data /var/log/roundcube/errors

service fail2ban reload
fail2ban-client status
```

### Manual ban
```
cat <<EOT > /srv/ban.list
185.234.219.249
193.169.252.112
71.6.146.185
71.6.146.186
EOT
```
ip sort:
```
sort -u -t . -k 1,1n -k 2,2n -k 3,3n -k 4,4n
```
```
vi /root/ban
---------------------------------------------------
cat /srv/ban.list |
while read IP
do
    ufw insert 1 deny from $IP
done
---------------------------------------------------
chmod a+x /root/ban
```
```
vi /root/fw
---------------------------------------------------
# delete all rules

ufw -f reset
rm /etc/ufw/*2018*
sudo ufw -f enable

# cross connect

REMOTE=$(dig uk.example.com +short)
ufw allow from $REMOTE to any port 9802 proto tcp
ufw allow from $REMOTE to any port 22 proto tcp

# allow

ufw allow 25/tcp
ufw allow 53
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 465/tcp
ufw allow 993/tcp

# delete ipv6

ufw status numbered | grep '(v6)' | cut -d'[' -f2 | cut -d']' -f1 | sort -rn |
while read RULE
do
    ufw -f delete $RULE
done

./ban
---------------------------------------------------

chmod a+x /root/fw
/root/fw
```
