### Create and install your own CA authority
```
openssl req -new -x509 -extensions v3_ca -keyout ssl-cert-example.key -out ssl-cert-example.pem -days 3650

chown root:ssl-cert ssl-cert-example.key
chmod 0640 ssl-cert-example.key
chmod 0644 ssl-cert-example.pem

mv ssl-cert-example.key /etc/ssl/private
mv ssl-cert-example.pem /etc/ssl/certs

cd /etc/ssl/certs
HASH=$(openssl x509 -noout -hash -in ssl-cert-example.pem)
ln -s ssl-cert-example.pem $HASH.0
```

### Sign the self-signed snakeoil key with our CA

#### Initialize signing database:
```
sudo su -
mkdir -p demoCA/certs demoCA/crl demoCA/newcerts demoCA/private
touch demoCA/index.txt demoCA/index.txt.attr
ln -s /etc/ssl/certs/ssl-cert-example.pem demoCA/cacert.pem
ln -s /etc/ssl/private/ssl-cert-example.key demoCA/private/cakey.pem
echo 01 > demoCA/serial
```

#### Request signing and sign:
request should have *.example.com as Common Name
```
openssl req -new -key /etc/ssl/private/ssl-cert-snakeoil.key -out sign_request.csr
openssl ca -in sign_request.csr -config /etc/ssl/openssl.cnf -days 3650
rm sign_request.csr
ls -l demoCA/newcerts
cp demoCA/newcerts/01.pem /etc/ssl/certs/ssl-cert-snakeoil-signed.pem
```

#### Uninstall the old key
```
cd /etc/ssl/certs
HASH=$(openssl x509 -noout -hash -in ssl-cert-snakeoil.pem)
rm $HASH.0
mv ssl-cert-snakeoil.pem ssl-cert-snakeoil-unsigned.pem
```

#### Install the signed key
```
mv ssl-cert-snakeoil-signed.pem ssl-cert-snakeoil.pem
HASH=$(openssl x509 -noout -hash -in ssl-cert-snakeoil.pem)
ln -s ssl-cert-snakeoil.pem $HASH.0
```
This certificate will work only for clients that have our CA installed
Good for mail replication as it can be used for us and uk host names.
Replication will not work without signing certificate with some CA

Private key: /etc/ssl/private/ssl-cert-snakeoil.key
Public key:  /etc/ssl/certs/ssl-cert-snakeoil.pem

### Use free Let's encrypt SSL certificate

Permanently set CAA DNS record to "letsencrypt.org"
```
apt install certbot python-certbot-nginx
certbot --nginx -d example.com
```
Certificate is valid for 3 months.
Cron will renew the certificate automatically every 2 months.
```
ln -s /etc/letsencrypt/live/example.com/privkey.pem /etc/ssl/private/ssl-cert-example-com.key
ln -s /etc/letsencrypt/live/example.com/fullchain.pem /etc/ssl/certs/ssl-cert-example-com.pem
```

Setup renewal deploy hook:
```
cat <<EOT > /etc/letsencrypt/renewal-hooks/deploy/permissions
chmod -R g+rx /etc/letsencrypt/live
chmod -R g+rx /etc/letsencrypt/archive

chgrp -R ssl-cert /etc/letsencrypt/live
chgrp -R ssl-cert /etc/letsencrypt/archive
EOT
chmod a+x /etc/letsencrypt/renewal-hooks/deploy/permissions
```

Setup post renewal hook:
```
cat <<EOT > /etc/letsencrypt/renewal-hooks/post/reload
service postfix reload
service dovecot reload
service nginx reload
service prosody reload
EOT
chmod a+x /etc/letsencrypt/renewal-hooks/post/reload
```

### Buy the SSL certificate

Second option is to buy a dummy $1 domain on NameCheap and get SSL for $2
Dummy domain can be listed for sale.

Temporary set CAA DNS record to "comodoca.com"

#### Reusing ssl-cert-snakeoil.key as our private key:
```
openssl req -new -key /etc/ssl/private/ssl-cert-snakeoil.key -out sign_request.csr
```

#### Send the content of sign_request.csr to NameCheap and get example_com.zip back.
```
unzip example_com.zip
```

#### certificate file needs to have full chain of certificates verifying the one preceeding it
```
cat example_com.crt example_com.ca-bundle > /etc/ssl/certs/ssl-cert-example-com.pem

cd ../private
ln -s ssl-cert-snakeoil.key ssl-cert-example-com.key
```

### Use the snakeoil certificate

Third option is to use snakeoil certificate that we signed using our CA
```
cd /etc/ssl/private
ln -s ssl-cert-snakeoil.key ssl-cert-example-com.key

cd ../certs
ln -s ssl-cert-snakeoil.pem ssl-cert-example-com.pem
```
Install our CA /etc/ssl/certs/ssl-cert-example.pem on clients
or accept and store the host certificate on security exception


### Verify the certificate
```
https://www.ssllabs.com/ssltest
```
Let's encrypt certificate should get "A"
Namecheap certificate should get "A+"

### Additional helpful commands

#### show certificate info
```
openssl x509 -in ssl-cert-example.pem -text
```

#### list certificates in /etc/ssl/certs/ca-certificates.crt
```
/etc/ssl/certs/ca-certificates.crt | awk -v cmd='openssl x509 -noout -subject' '/BEGIN/{close(cmd)};{print | cmd}'
```

#### other way to install certificate on Linux client
```
cp ssl-cert-example.pem /usr/share/ca-certificates/ssl-cert-example.crt
sudo dpkg-reconfigure ca-certificates
```

#### delete and update all certificates:
```
update-ca-certificates -f
```