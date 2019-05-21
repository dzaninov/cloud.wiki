### Initial configuration
Enable firewall:
```
sudo bash
ufw allow 22/tcp
ufw enable
ufw logging off     # use logging only for debugging
```
Update packages:
```
apt update
apt dist-upgrade    # keep local
```
Configure the timezone:
```
dpkg-reconfigure tzdata
```
Hostname setup:
```
echo us > /etc/hostname

cat <<EOT > /etc/hosts
127.0.0.1       localhost
10.100.100.100  us.example.com us
EOT
```
Restart instance:
```
reboot
```

### Add swap

512 MB of RAM is not enough so add 1 GB of swap
```
dd if=/dev/zero of=/swap bs=1M count=1024
mkswap /swap
chmod 600 /swap
swapon /swap
```
Edit /etc/fstab
```
/swap  swap  swap  defaults  0 0
```

### Reduce journald memory usage

Edit /etc/systemd/journald.conf
```
Storage=none
```
Restart journald:
```
service systemd-journald restart
```

### Remove amazon-ssm-agent and snapd
This is not needed so remove it to save memory and disk space.
```
snap remove amazon-ssm-agent
apt remove snapd
find /etc/systemd -name '*snapd*' -exec rm {} \;
rm -rf /var/lib/snapd
reboot
```

### Remove and disable other unneeded services
```
apt remove popularity-contest
systemctl disable lvm2-monitor.service
systemctl disable lvm2-lvmetad.socket
systemctl disable lvm2-lvmpolld.socket
systemctl disable iscsid.socket
```
