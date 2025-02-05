# Serveur Proxy avec Squid
Squid est un serveur proxy open-source largement utilisé pour optimiser l’accès au web, améliorer la sécurité et contrôler le trafic réseau. Il agit comme un intermédiaire entre les clients et les serveurs web, permettant de mettre en cache les requêtes HTTP, de filtrer le contenu et de gérer les connexions internet de manière efficace.

Grâce à ses nombreuses fonctionnalités, Squid est couramment utilisé dans les entreprises, les établissements scolaires et les réseaux domestiques pour :

- Réduire la bande passante en stockant localement des copies des ressources fréquemment demandées.
- Appliquer des restrictions d’accès en fonction d’adresses IP, domaines.
- Améliorer la sécurité en filtrant les requêtes malveillantes et en anonymisant les connexions.
Cette documentation détaille le processus d’installation et de configuration d’un serveur proxy Squid

## 1. Installer une VM ubuntu

## 2. Configurer les deux interfaces réseaux (coté lan et coté internet)

Il faut configurer les 

```bash
vim /etc/network/interfaces
```

```bash
# Interface de loopback
auto lo
iface lo inet loopback
# Interface du Proxy - Coté internne(vers DMZ)
allow-hotplug eth0
iface eth0 inet static
address "ip coté interne (DMZ)"
netmask X.X.X.X
network X.X.X.X
broadcast X.X.X.X
dns-nameservers 8.8.8.8 # DNS Google

# Interface du Proxy - Coté Internet
allow-hotplug eth1
iface eth1 inet static
address "ip coté internet"
netmask X.X.X.X
gateway X.X.X.X
```

```bash
/etc/init.d/networking restart
```

## 3. Installer Squid pour le proxy:

```bash
apt-get install squid
```

créer une save du fichier de conf squid de base:

```bash
cd /etc/squid/squid.conf
mv squid.conf squid.conf.defaut
```

créer un nouveau fichier de conf:

```bash
vim squid.conf
```

Conf du fichier coté **/etc/squid/squid.conf:**

```bash
# Le nom de la machine
visible_hostname proxy

# port et interface sur le quel le proxy doit ecouter 
http_port "ip coté interne":3128

# Changer la taille du cache de squid, changer la valeur 100 par ce que vous voulez (valeur en Mo)
cache_dir ufs /var/spool/squid 100 16 256

#################################### ACL ####################################

acl all src all # ACL pour autoriser/refuser tous les réseaux (Source = All) – ACL obligatoire
acl lan src "réseau coté interne" # ACL pour autoriser/refuser le réseau interne
acl Safe_ports port 80 
acl Safe_ports port 443 
acl Safe_ports port 21 
############################################################################

# Désactiver tous les protocoles sauf les ports sures
http_access deny !Safe_ports

# Désactiver l'accès pour tous les réseaux sauf les clients de l'ACL Lan
# deny = refuser ; ! = sauf ; lan = nom de l’ACL à laquelle on fait référence.
http_access deny !lan

# Port utilisé par le Proxy :
# Le port indiqué ici, devra être celui qui est précisé dans votre navigateur.
http_port 3128
```

On enregistre le fichier et on restart squid:

```bash
service squid restart
```

/!\ les logs sont enregistrer dans le fichier “access.log” qui est dans **/var/log/squid/**

## 4. Bloquer des domaines (site):

Pour bloquer des domaines il faut rajouter les lignes suivante dans la config squid

```bash
# Fichier avec les nom de dommaien (a ajouter dans la partie ACL)
acl deny_domain url_regex -i "/etc/squid/denydomain.txt"

# Refuser les domaines du fichier deny_domain
http_access deny deny_domain
```

Les domaines doivent être écrit comme ceci dans le fichier “deny_domain”

```bash
youtube.com
facebook.com
```
