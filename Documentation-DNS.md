1. Installer Bind9 sous Linux  
`sudo apt update && sudo apt install bind9 -y`  
  
2. Configurer la zone DNS  
* Dans etc/bind/named.conf.local ajouter une zone  
`zone "intra.ephec.local" {
    type master;
    file "/etc/bind/db.intra.ephec.local";
};
`  
3. Ajouter enregistrement  
* Dans /etc/bind/db.intra.ephec.local  
`$TTL 86400
@   IN  SOA  ns1.intra.ephec.local. admin.intra.ephec.local. (
        2024020601  ; Serial
        3600        ; Refresh
        1800        ; Retry
        604800      ; Expire
        86400 )     ; Minimum TTL

    IN  NS   ns1.intra.ephec.local.
ns1 IN  A    10.1.1.20
ad  IN  A    10.1.3.10
web IN  A    10.1.3.20
db  IN  A    10.1.3.40
`  
4. Zone inverse  
* Dans /etc/bind/named.conf.local  
`zone "1.1.10.in-addr.arpa" {
    type master;
    file "/etc/bind/db.10.1.1";
};
`  
* Et dans /etc/bind/db.10.1.1  
`$TTL 86400
@   IN  SOA  ns1.intra.ephec.local. admin.intra.ephec.local. (
        2024020601
        3600
        1800
        604800
        86400 )

    IN  NS  ns1.intra.ephec.local.
20  IN  PTR  ns1.intra.ephec.local.
10  IN  PTR  proxy.intra.ephec.local.
`  
* Rediriger résolutions internet  
Dans /etc/bind/named.conf.options  
`options {
    forwarders {
        8.8.8.8;
        1.1.1.1;
    };
};
`  

* Tester avec `sudo systemctl restart bind9`  
`dig web.intra.ephec.local @10.1.1.20  
nslookup web.intra.ephec.local 10.1.1.20`  
