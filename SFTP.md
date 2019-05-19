### Allow user sftp access
```
addgroup sftponly
mkdir /srv/sftp
```
```
vi /etc/ssh/sshd_config

Append:
---------------------------------------------------
Match Group sftponly
    X11Forwarding no
    AllowTcpForwarding no
    PermitTTY no
    ForceCommand internal-sftp
    PasswordAuthentication yes
    ChrootDirectory /srv/sftp/%u
---------------------------------------------------
service sshd reload
```
```
mkdir -p /srv/sftp/penguin/Drive
chown penguin:penguin /srv/sftp/penguin/Drive
chmod 700 /srv/sftp/penguin/Drive
usermod -a -G sftponly penguin
```