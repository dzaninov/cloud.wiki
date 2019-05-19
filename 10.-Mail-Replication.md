### Copy identity of the original server

On the old machine:
```
tar cvfz /home/ubuntu/ssh_host.taz /etc/ssh/ssh_host_*
tar cvfz /home/ubuntu/demoCA.taz /root/demoCA
tar cvfz /home/ubuntu/letsencrypt.taz /etc/letsencrypt
tar cvfz /home/ubuntu/ssl-cert.taz /etc/ssl/*/ssl-cert-*
tar cvfz /home/ubuntu/dkimkeys.taz /etc/dkimkeys/20170119* 
```
On the local machine:
```
scp -i ssh.pem ubuntu@us.example.com:*.taz .
ssh -i ssh.pem ubuntu@us.example.com 'rm *.taz'
scp -i ssh.pem *.taz ubuntu@uk.example.com:.
scp -i ssh.pem ssh.pem ubuntu@us.example.com:ssh.pem
scp -i ssh.pem ssh.pem ubuntu@uk.example.com:ssh.pem
```

### Remove identity from the new machine
```
rm /etc/ssh/ssh_host*
rm -rf /root/demoCA
cd /etc/ssl/certs
ls -l | grep ssl-cert | awk '{print $9}' | xargs rm
```

### Install new identity on the new machine

```
cd /home/ubuntu
tar xvfz ssh_host.taz -C /
tar xvfz demoCA.taz -C /
tar xvfz letsencrypt.taz -C /
tar xvfz ssl-cert.taz -C /
tar xvfz dkimkeys.taz -C /
rm *.taz
chown root:root ssh.pem
mv ssh.pem /root

cd /etc/ssl/certs

HASH=$(openssl x509 -noout -hash -in ssl-cert-snakeoil.pem)
ln -s ssl-cert-snakeoil.pem $HASH.0

HASH=$(openssl x509 -noout -hash -in ssl-cert-example.pem)
ln -s ssl-cert-example.pem $HASH.0

reboot
```

### Mail replication

On both servers
```
vi /etc/dovecot/conf.d/10-mail.conf
---------------------------------------------------
mail_plugins = $mail_plugins notify replication
---------------------------------------------------
```
```
vi /etc/dovecot/conf.d/10-master.conf

Append
---------------------------------------------------
doveadm_password = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

service aggregator {
  fifo_listener replication-notify-fifo {
    user = dovecot
    mode = 0666
  }
  unix_listener replication-notify {
    user = dovecot
    mode = 0666
  }
}

service replicator {
  process_min_avail = 1

  unix_listener replicator-doveadm {
    mode = 0666
  }
}

plugin {
  mail_replica = tcps:uk.example.com:9802
}

service doveadm {
  inet_listener {
    port = 9802
    ssl = yes
  }
}
---------------------------------------------------
```
```
ufw allow proto tcp from $(dig uk.example.com +short) to any port 9802
ufw allow proto tcp from $(dig uk.example.com +short) to any port 22
```
In the above 3 uses examples uk is the remote node.
```
service dovecot restart
doveadm replicator remove ubuntu
doveadm replicator remove nobody
```

### Sync script

Copy config files from one server to the other
```
vi /root/mxcp
---------------------------------------------------
trap exit ERR
FULL_PATH=$(readlink -f $1)
rsync -a -e "ssh -i /root/ssh.pem" --rsync-path="sudo rsync" $FULL_PATH ubuntu@uk.example.com:$FULL_PATH
---------------------------------------------------
chmod a+x /root/mxcp
```
```
vi /root/mxrun
---------------------------------------------------
trap exit ERR
$1
ssh -i /root/ssh.pem ubuntu@uk.example.com "sudo $1"
---------------------------------------------------
chmod a+x /root/mxrun
```
```
cat <<EOT > /root/mxalias 
/root/mxcp /etc/aliases
/root/mxrun newaliases
EOT
chmod a+x /root/mxalias
```
```
cd /root
./mxcp mxcp
./mxcp mxrun
./mxcp mxalias
```
