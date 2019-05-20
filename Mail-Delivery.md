## Improve Mail Delivery

Steps required to make the mail delivery more reliable.

### Setup reverse DNS record

For AWS request it here:

https://aws.amazon.com/forms/ec2-email-limit-rdns-request

Response is automatic and always the same.

They will not read the comment so don't bother explaining too much or asking questions.

### SPF

Done as part of [DNS setup](./DNS-Servers#on-master-server).
```
# dig any example.com | grep spf
example.com.      52  IN  TXT "v=spf1 mx ~all"
```

### DMARC

Done as part of [DNS setup](./DNS-Servers#on-master-server).
```
# dig any _dmarc.example.com | grep DMARC1
_dmarc.example.com.   60  IN  TXT "v=DMARC1; p=none; ruf=mailto:dmarc@example.com"
```

### DKIM
```
apt install opendkim opendkim-tools
```
```
vi /etc/opendkim.conf
Uncomment and change
---------------------------------------------------
Domain                  example.com
KeyFile                 /etc/dkimkeys/20170119.private
Selector                20170119
AlwaysAddARHeader       yes
...
Socket                  inet:8892@localhost
---------------------------------------------------
```
20170119 should be string that is not easy to guess
```
cd /etc/dkimkeys
opendkim-genkey -t -b 1024 -s 20170119 example.com
chown opendkim:opendkim *.private

service opendkim start
```

[Setup DNS](./DNS-Servers#on-master-server) by using content of 20170119.txt
```
# dig any 20170119._domainkey.example.com | grep DKIM1
20170119._domainkey.example.com. 60 IN TXT    "v=DKIM1; h=sha256; k=rsa; t=y; p=XXXXXXXXXXXXXXXXXXXXXXXXXXXXX+XXXXXXXXXXXXXXXXXXXXXXXXXXXXX+XXXXXXXXXXXXXXXXXXXXXXXXXXXXX+XXXXXXXXXXXXXXXXXXXXXXXXXXXXX/XXXXXXXXXXXXXXXXXXXXXXXXXXXXX/XXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
```
```
postconf -e 'milter_default_action = accept'
postconf -e 'milter_protocol = 2'
postconf -e 'smtpd_milters = inet:localhost:8892'
postconf -e 'non_smtpd_milters = inet:localhost:8892'

service postfix restart
```

### Check setup

Send email to Gmail and click on "Show original".

SPF, DKIM and DMARC should say PASS.

This should all pass:

https://mxtoolbox.com/SuperTool.aspx

Reputation check:

https://talosintelligence.com
