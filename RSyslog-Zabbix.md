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

