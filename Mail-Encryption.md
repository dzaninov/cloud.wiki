Encrypt all incomming emails

### Configure sieve

Implement Mail filter before this
```
vi /etc/dovecot/conf.d/90-sieve.conf
---------------------------------------------------
plugin {
...
  sieve_extensions = +vnd.dovecot.filter
...
  sieve_plugins = sieve_extprograms
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/90-sieve-extprograms.conf
---------------------------------------------------
plugin {
...
  sieve_filter_bin_dir = /usr/lib/dovecot/sieve-filter
---------------------------------------------------
mkdir /usr/lib/dovecot/sieve-filter
service dovecot restart
```

### Mail encryption script
```
apt install libmail-gnupg-perl
```
```
vi /usr/lib/dovecot/sieve-filter/mcrypt
---------------------------------------------------
#!/bin/bash
LOG=$HOME/mcrypt.log
echo '------------------------------------' >> $LOG
date >> $LOG
/srv/mcrypt.pl "$1" 2>> $LOG
---------------------------------------------------
chmod a+x /usr/lib/dovecot/sieve-filter/mcrypt
```
```
curl https://raw.githubusercontent.com/dzaninov/guide4cloud/master/mcrypt.pl > /srv/mcrypt.pl
chmod a+x /srv/mcrypt.pl
```
```
su -s /bin/bash - penguin

gpg --import -
# paste a public key to be used for encryption

gpg --edit-key penguin@example.com
> trust
> 5
> y
> quit
```

### Sieve script

Use Thunderbird or Claws Mail to create Sieve script:
```
require "vnd.dovecot.filter";
filter "mcrypt" "penguin@example.com";
```

### Configure user logging location
```
mkdir /srv/sftp/penguin/Log
chown penguin:penguin /srv/sftp/penguin/Log
chmod 700 /srv/sftp/penguin/Log
ln /home/penguin/mcrypt.log /srv/sftp/penguin/Log
```