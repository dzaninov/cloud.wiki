Encrypt all incoming emails.

[Mail filter](./Mail-Filtering) is required for this to work.

### Add external program support to Sieve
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
```
```
service dovecot restart
```

### Mail encryption script

Install script requirements:
```
apt install libmail-gnupg-perl
```
Download and install encryption scripts:
```
REMOTE=https://raw.githubusercontent.com/dzaninov/guide4cloud/master

curl $REMOTE/mcrypt > /usr/lib/dovecot/sieve-filter/mcrypt
chmod a+x /usr/lib/dovecot/sieve-filter/mcrypt

curl $REMOTE/mcrypt.pl > /srv/mcrypt.pl
chmod a+x /srv/mcrypt.pl
```
Import public key to be used for encryption:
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

### Create a Sieve script

Use Thunderbird or Claws Mail to create Sieve script:
```
require "vnd.dovecot.filter";
filter "mcrypt" "penguin@example.com";
```
