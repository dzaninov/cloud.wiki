### Setup
```
apt install bind9

mkdir /var/log/named
chown bind:adm /var/log/named
chmod 710 /var/log/named
```
```
vi /etc/bind/named.conf.options
---------------------------------------------------
options {
...
        allow-transfer { "none"; };
        querylog yes;
        version none;
---------------------------------------------------
```
```
vi /etc/bind/named.conf.local
---------------------------------------------------
logging {
    channel default_file {
        file "/var/log/named/default.log" versions 3 size 5m;
        severity info;
        print-time yes;
        print-severity yes;
        print-category yes;
    };
    channel security_file {
        file "/var/log/named/security.log" versions 3 size 5m;
        severity info;
        print-time yes;
        print-severity yes;
    };
    channel queries_file {
        file "/var/log/named/queries.log" versions 3 size 5m;
        severity info;
        print-time yes;
        print-severity yes;
    };
    category default { default_file; };
    category security { security_file; };
    category queries { queries_file; };
};
---------------------------------------------------
```

### On master server
```
vi /etc/bind/db.example.com
---------------------------------------------------
;
; BIND data file for example.com domain
;
$TTL    1m
;
@                       IN      SOA             uk hostmaster (
                                                2018120102      ; Serial
                                                20m             ; Refresh: Check if serial changed
                                                2m              ; Retry:   Wait before retrying failed refresh
                                                4w              ; Expire:  If not refreshed
                                                1m )            ; TTL:     Client negative response cache
;
                        IN      NS              ns1
                        IN      NS              ns2
;
                        IN      MX      10      us
                        IN      MX      20      uk
;
                        IN      TXT             "v=spf1 mx ~all"
20170119._domainkey     IN      TXT             "v=DKIM1; h=sha256; k=rsa; t=y; p=XXXXXXXXXXXXXXXXXXXXXXXXXXXXX+XXXXXXXXXXXXXXXXXXXXXXXXXXXXX+XXXXXXXXXXXXXXXXXXXXXXXXXXXXX+XXXXXXXXXXXXXXXXXXXXXXXXXXXXX/XXXXXXXXXXXXXXXXXXXXXXXXXXXXX/XXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
_dmarc                  IN      TXT             "v=DMARC1; p=none; ruf=mailto:dmarc@example.com"
;
@                       IN      CAA             0 issue ";"
;
us                      IN      A               10.100.100.100
uk                      IN      A               20.200.200.200
;
@                       IN      A               10.100.100.100
---------------------------------------------------
```
```
vi /etc/bind/named.conf.local
---------------------------------------------------
zone "example.com" {
    type master;
    allow-transfer { 10.100.100.100; };
    file "/etc/bind/db.example.com";
};
---------------------------------------------------
systemctl restart bind9
ufw allow 53
```

### On slave server
```
vi /etc/bind/named.conf.local
---------------------------------------------------
zone "example.com" {
    type slave;
    notify no;
    masters { 20.200.200.200; };
    file "/var/lib/bind/db.example.com";
};
---------------------------------------------------
systemctl restart bind9
ufw allow 53
```
