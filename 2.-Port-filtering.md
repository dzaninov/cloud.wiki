### Open management ports on demand
```
apt install knockd
```
```
cat <<EOT > /etc/default/knockd
START_KNOCKD=1
KNOCKD_OPTS="-i ens5"
EOT
```
```
echo 'ReadWritePaths=/etc/ufw/' >> /lib/systemd/system/knockd.service
systemctl daemon-reload
```
```
cat <<EOT > /etc/knockd.conf
[options]
    UseSyslog

[Open]
    sequence    = 2000,1000,3000
    seq_timeout = 5
    tcpflags    = syn
    command     = /root/toggle open %IP%
EOT
```
```
vi /root/toggle
---------------------------------------------------
#!/bin/bash

SOURCE=$2
DELETE=

if [[ "$1" != "open" ]]
then
    DELETE=delete
fi

for PORT in 22
do
    /usr/sbin/ufw $DELETE allow proto tcp from $SOURCE to any port $PORT
done
---------------------------------------------------
chmod a+x /root/toggle
```
```
vi /lib/systemd/system/knockd.service
Append
---------------------------------------------------
[Install]
WantedBy=multi-user.target
Alias=knockd.service
---------------------------------------------------
systemctl enable knockd.service
service knockd start
```
Open 1 port before and after the knocking port in the instance security group.

Open from outside:
```
knock us.example.com 2000
sleep 0.25
knock us.example.com 1000
sleep 0.25 
knock us.example.com 3000
```
Install Port Knocker app on the phone.

This can now be closed:
```
ufw delete allow 22/tcp
```
