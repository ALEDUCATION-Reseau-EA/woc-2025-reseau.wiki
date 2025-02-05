# Documentation : Choix de la solution de monitoring et gestion des logs

## Nos besoins

Dans notre infrastructure, nous avons besoin d'un système de suivi actif pour la **supervision des serveurs** et un **système de gestion des logs** efficace afin de garantir la disponibilité des services, détecter les incidents, et analyser les logs en temps réel.

### Objectifs :
1. **Surveiller l’état des services** (AD, DB, Proxy, DNS, Web, NTP) et des équipements réseau (firewalls, switchs) pour garantir leur disponibilité.
2. **Recevoir des alertes** en cas de panne, d'erreur ou d'anomalie.
3. **Centraliser et analyser les logs** pour une meilleure gestion de la sécurité et des performances.

---

## Les propositions

### 1. **Zabbix + Rsyslog**

**Avantages :**
- **Supervision complète** des serveurs (AD, DB, Proxy, DNS, Web, NTP) et des équipements réseau (firewall, switchs) via SNMP ou agents Zabbix.
- **Alertes avancées** sur la disponibilité des services, les ressources systèmes (CPU, RAM, etc.), et les événements critiques.
- **Centralisation des logs** avec Rsyslog pour une analyse facile et un stockage sécurisé.

**Inconvénients :**
- **Installation complexe** par rapport à d’autres solutions, surtout pour l'intégration des équipements via SNMP ou agents.
- Peut être **plus lourd** à gérer et à maintenir sur des environnements très larges ou complexes.

### 2. **Grafana + Loki**

**Avantages :**
- **Visualisation dynamique et interactive** des logs via Grafana, permettant une analyse rapide et efficace.
- **Intégration native avec Loki** pour la collecte et la gestion des logs de manière centralisée et évolutive.
- **Solution légère et scalable**, idéale pour des environnements modernes comme Kubernetes.

**Inconvénients :**
- **Pas de supervision des services** (pas d’alertes ou de suivi actif des services comme les serveurs AD ou les équipements réseau).
- Requiert des **outils supplémentaires** comme Prometheus pour un monitoring complet, ce qui ajoute de la complexité à la solution.

---

## Notre choix : Zabbix + Rsyslog

Nous avons choisi **Zabbix + Rsyslog** car cette solution répond parfaitement à nos besoins de **monitoring complet et centralisation des logs**. En utilisant **Zabbix**, nous pouvons **monitorer activement nos serveurs (AD, DB, Proxy, DNS, Web, NTP)** ainsi que nos équipements réseau comme **firewalls** et **switches** grâce aux agents Zabbix ou au protocole **SNMP**.  

### Pourquoi ce choix ?
- **Zabbix** permet de surveiller non seulement nos **serveurs critiques**, mais aussi nos **équipements réseau** comme les **firewalls** et **switches** grâce à SNMP, garantissant une couverture complète de l’infrastructure.
- **Rsyslog** nous permet de **collecter et centraliser les logs**, ce qui facilite l’audit, la détection des incidents et l’analyse des performances.

Ce choix garantit une solution complète pour surveiller en temps réel tous nos services et équipements, tout en ayant une gestion centralisée des logs.

---

# installation et configuration de rsyslog et zabbix 

# Configuration de la collecte des logs avec Rsyslog et Zabbix

## 1️⃣ Configuration de l'envoi des logs depuis les équipements

### 🔹 Serveurs (AD, Web, NTP, DB)
Sur chaque serveur Linux (Web, NTP, DB), éditez `/etc/rsyslog.conf` :

```bash
sudo nano /etc/rsyslog.conf
```

Ajoutez à la fin :

```plaintext
*.* @10.1.3.50:514  # Envoi des logs au serveur Rsyslog
```

Redémarrez Rsyslog :

```bash
sudo systemctl restart rsyslog
```

### 🔹 Switchs
Les switchs supportant Syslog peuvent être configurés avec la commande :

```shell
logging host 10.1.3.50 transport udp port 514
logging trap informational
```

### 🔹 Firewall PFSense
1. Accédez à `Status` → `System Logs` → `Settings`.
2. Activez **Remote Logging** et configurez :
   - **Remote Syslog Servers** : `10.1.3.50`
   - **Protocol** : `UDP (ou TCP)`
   - **Log Level** : `Informational`
3. Appliquez les changements.

---

## 2️⃣ Configuration de Rsyslog sur le serveur 10.1.3.50

Éditez `/etc/rsyslog.conf` :

```bash
sudo nano /etc/rsyslog.conf
```

Ajoutez ces lignes pour recevoir et stocker les logs de chaque équipement :

```bash
# Activer la réception des logs
$ModLoad imudp
$UDPServerRun 514

$ModLoad imtcp
$InputTCPServerRun 514

# Stockage des logs par équipement
$template RemoteLogs,"/var/log/rsyslog/%HOSTNAME%/%PROGRAMNAME%.log"

*.* ?RemoteLogs
& stop
```

Redémarrez Rsyslog :

```bash
sudo systemctl restart rsyslog
```
et faite

```bash
logger "coucou"
```

Vérifiez si les logs arrivent :

```bash
ls /var/log/rsyslog/hostname_de_la_machine/
```

---

## 📉 Installation et configuration de Zabbix sur le serveur Rsyslog (10.1.3.50)

### 1️⃣ Pré-requis
Avant d’installer Zabbix, assurez-vous que :
- Le serveur a un accès Internet pour télécharger les paquets.
- MariaDB ou MySQL est installé pour stocker les données.
- Apache ou Nginx + PHP sont installés pour l’interface Web.

### 2️⃣ Installation de MariaDB

```bash
sudo apt update && sudo apt install mariadb-server -y  # Debian/Ubuntu
sudo yum install mariadb-server -y                     # RHEL/CentOS
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```

Créez une base pour Zabbix :

```bash
mysql -u root -p
```

Puis exécutez :
Attention choisissez un bon password

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user zabbix@localhost identified by 'password';
grant all privileges on zabbix.* to zabbix@localhost;
set global log_bin_trust_function_creators = 1;
EXIT;
```

### 3️⃣ Installation de Zabbix Server et Agent

```bash
 wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu24.04_all.deb
 dpkg -i zabbix-release_latest_7.2+ubuntu24.04_all.deb
 apt update
 apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-age
```

### 4️⃣ Importer les schémas de la base de données

```bash
zcat /usr/share/doc/zabbix-server-mysql/create.sql.gz | mysql -u zabbix -p zabbix
```
```bash
mysql -uroot -p
set global log_bin_trust_function_creators = 0;
quit;
```

Modifiez la configuration de Zabbix Server :

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Si une des ligne n'existe pas encore ajoutez :

```ini
DBUser=zabbix
DBPassword=password
```
obligatoire remmettre le même mot de passe et si

```ini
mysql -uroot -p
SET PASSWORD FOR 'zabbix'@'localhost' = PASSWORD('même_mot_de_passe')
```
relancé le systèùe et voir si cela fonctionne bien
```ini
sudo systemctl restart zabbix-server
tail -f /var/log/zabbix/zabbix_server.log
```

### 5️⃣  Configurer Apache pour Zabbix

vérifié que apache2 fonctionne apache2 avec les bon module

```bash
php -v # pour voir la version de php
sudo a2enmod php7.4  # Remplacez 7.4 par votre version de PHP si différente
sudo a2enmod rewrite
sudo a2enmod headers
```

```bash
sudo apachectl configtest # pour vérifié si la conf est correcte
sudo systemctl restart apache2 # redémarré apache
sudo systemctl enable apache2
```

Redémarrez les services :

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

### 6️⃣ Configurer Zabbix Agent pour collecter les logs

```bash
sudo nano /etc/zabbix/zabbix_agentd.conf
```

Modifier ou Ajoutez :

```ini
LogFile=/var/log/zabbix/zabbix_agentd.log
Server=127.0.0.1,10.1.3.50
ServerActive=10.1.3.50
```

Redémarrez l’agent :

```bash
sudo systemctl restart zabbix-agent
```

### 7️⃣ Accéder à l’interface Web

Accédez à `http://10.1.3.50/zabbix` depuis un navigateur.

Connexion :
- **User** : Admin
- **Password** : zabbix

### 9️⃣ Rendre Zabbix accessible via le Bastion

```bash
ssh -L 8080:10.1.3.50:80 user@10.1.10.2
```

---

## ✅ Vérification et tests

Vérifiez que les services tournent :

```bash
systemctl status zabbix-server zabbix-agent nginx
```

Vérifiez si les logs sont collectés :

```bash
tail -f /var/log/zabbix/zabbix_server.log
```


---

### 🔶 Configuration de Zabbix pour récupérer les logs

### 🔹 Ajouter des éléments de surveillance dans Zabbix
1. Accédez à **Configuration** → **Hôtes** → **Rsyslog-Zabbix (10.1.3.50)**.
2. Ajoutez un nouvel élément :
   - **Nom** : Logs AD
   - **Type** : Agent Zabbix (active)
   - **Clé** : `log[/var/log/rsyslog/AD/*.log, error]`
   - **Type de données** : Texte
   - **Intervalle de mise à jour** : 10s
3. Répétez pour Web, NTP, DB, Switchs, Firewall en changeant le chemin du fichier.

---

## 1️⃣ Rendre Zabbix accessible via le Bastion

Sur le Bastion (`10.1.10.2`), configurez un tunnel SSH :

```bash
ssh -L 8080:10.1.3.50:80 user@10.1.10.2
```

Depuis un navigateur, accédez à `http://localhost:8080/zabbix`.

---



