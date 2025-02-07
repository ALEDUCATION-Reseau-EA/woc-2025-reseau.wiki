<details>
<summary> Jour 1 </summary> 
   
# Résumé de la première journée 
1️⃣ 8h30 - 9h : présentation du projet par Madame Vrooman 

2️⃣ 9h - 10h10 : définition des différents rôles et création de la charte de groupe

3️⃣ 10h35 - 12h : définition de la topologie réseau et définition du workflow

4️⃣ 12h-13h : pause de midi 

5️⃣ 13h15 - 13h30 : réunion de début d'aprem avec l'ensemble du groupe concernant la présentation du workflow 

6️⃣ 13h30 - 16h30 : travail sur les tâches personnelles 

7️⃣ 16h - 16h20 : réunion avec Monsieur Schalkwijk concernant la présentation de la topologie réseau

8️⃣ 16h30 - 16h45 : réunion de fin d'aprem avec l'ensemble du groupe concernant la présentation de la topologie réseau

9️⃣ 16h45 - 18h : travail sur les tâches personnelles 

# Détails des différentes tâches effectuées 

### 📌 1. Configuration et organisation du Workflow  
Nous avons mis en place une organisation de Workflow afin que tout le monde suive la même ligne directrice. Cette structure simple repose sur les éléments suivants :
Décrire précisément les user stories et les tâches techniques.
Utiliser les branches de manière uniforme par toute l'équipe.
Créer des Issues pour chaque ajout de code, amélioration ou problème rencontré.
Effectuer des Pull Requests pour intégrer les modifications, accompagnées de revues de code si nécessaire.  
  
### 📌 2. Répertorier les sécuritées à mettre en place  
Pour cette partie, un travail de recherche à été fait au préalable avant de commencer à le mettre en application. Cela comprend les différentes technologies à mettre en place sur par exemple le Firewall, l’authentification et la gestion des accès (LDAP/AD), sécurisation du service web et du proxy, mise en place d’un VPN sécurisé, un outil de surveillance et de logging.  

### 📌 3. Technologie IaC  
Nous avons réfléchis à la mise en place de l'infrastructure en tant que code (IaC) en utilisant plusieurs outils :  
  
**Outils et Technologies :**   
* Git pour la gestion du code.  
* Proxmox API pour interagir avec l’hyperviseur.  
* Terraform pour la création et la gestion des VMs.  
* Ansible pour la configuration automatique des VMs.  
* Packer pour créer des images préconfigurées. 
   
**Organisation du Workflow Git :**  
  
* Structure du dépôt avec des dossiers dédiés pour Terraform, Ansible, Packer et les workflows GitHub Actions pour l'automatisation CI/CD. 
   
**Déploiement Automatisé :**  
  
* Utilisation de Terraform pour créer les VMs sur Proxmox.
* Provisionnement des VMs avec Ansible (ex. installation de Nginx).
* Automatisation complète du processus via GitHub Actions.
* Création d’images optimisées avec Packer pour accélérer les déploiements futurs.  

### 📌 4. Installation de proxmox  
Nous avons réussis à installer proxmox sur un serveur, sur trois autres serveurs nous avons eus des problèmes techniques. Sur un des trois il y a eu un problèmes  de Frequency out of range   

![Capture d'écran 2025-02-03 172759](https://github.com/user-attachments/assets/c3050924-a0c3-4d25-9eb2-34422eab0035)  


Et deux des autres serveurs ne fonctionne pas correctement. L'insallation fonctionne mais au moment de boot, cela ne fonctionne plus.  

### 📌 5. Création de la DB  
Création du script postgre de la création


### 📌 6. Maquette Web  
![image](https://github.com/user-attachments/assets/c3dfaf11-8d5f-4d27-ae19-6caf42701bf2)  

### 📌 7. Site web  
Initialisation du squelette frontend et création du repository web  


### 📌 8. Documentation LDAP/AD  
Travail de recherche et documentation sur les futures technologies utilisées.  

### 📌 9. Topologie réseau  
La topologie réseau a été vérifiée par Monsieur Schalkwijk qui nous a demandé d'effectuer de petits changements qui ont été fait.  
https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Topologie-R%C3%A9seau


</details>


<details>
<summary>Jour 2</summary>  

# Résumé de la deuxième journée 

1️⃣ 8h30 - 10h : Réunion avec Monsieur Schalkwijk pour régler les différents problèmes concernant les serveurs, Travail individuel, vérification du backlog et de l'assignation des tâches

2️⃣ 10h - 10h10 : Réunion du matin avec l'ensemble du groupe 

3️⃣ 10h10 - 11h40 : Travail sur les différentes tâches individuelles 

4️⃣ 11h45 - 12h10 : Présentation du cybersecurity challenge

5️⃣ 12h10 - 13h10 : Pause de midi 

6️⃣ 13h10 - 15H : Travail sur les différentes tâches individuelles 

7️⃣ 15h - 15h45 : Réunion avec Madame Vrooman concernant les stages, portfolios et TFE

8️⃣ 15h50 - 16h45 : Travail sur les différentes tâches individuelles

9️⃣ 16h45 - 17h15 : Réunion de fin de journée avec l'ensemble du groupe

1️⃣0️⃣ 17h15 - 18h : Travail sur les différentes tâches individuelles

# Détails des différentes tâches effectuées
  
### 📌 1. Documentation choix du système de log  
Choix entre les différents système de logs qu'on peut mettre en place qui prend en charge la possibilité de faire des recherches précise à travers nos logs.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/RSyslog-Zabbix)  

### 📌 2. Documentation script et automatisation  
Documentation sur la création de scripts pour l'automatisation de processus avec ansible.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Scripts-et-automatisation)  

### 📌 3. Feature/iac basics  
Setup dans la branche principale de l'IaC et des différents outils, le but est de mettre en place le code avant même que les serveurs soient opérationnels et de tester localement afin d'avoir une idée et de gagner du temps.  

### 📌 4. Terraform Documentation et Test VM Proxmox  
Test de Terraform dans un environnement local et rédaction d'une documentation.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-Terraform)  

### 📌 5. Documentation Packer  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-Packer)  

### 📌 6. Installation de Proxmox  
L'installation de proxmox est terminé sur tous les serveurs et les serveurs communiquent entre eux.  

### 📌 7. Répertorier les sécurités a mettre en place  
Le document détaille les éléments clés à mettre en place en termes de sécurité.  
[DOC](https://docs.google.com/document/d/1LUWWmMQZRu7fI18SZiZVBjFFddDoobb7gBngOE11MW4/edit?usp=sharing)  

</details>  

<details>
<summary>Jour 3</summary>  

# Résumé de la troisième journée

1️⃣ 8h55 - 9h15 : Réunion du matin avec l'ensemble du groupe 

2️⃣ 9h15 - 12h : Travail individuel sur les tâches personnelles

3️⃣ 12h - 13h : Pause de midi

4️⃣ 13h - 16h30 : Travail individuel sur les tâches personnelles

5️⃣ 15h40 - 16h25 : Réunion intergroupe

6️⃣ 16h30 - 16h50 : Réunion avec l'ensemble du groupe pour parler de l'avancement et des problèmes de l'infrastructure

7️⃣ 16h50 - 18h : Travail individuel sur les tâches personnelles

### 📌 1. Documentation Ansible  
Documentation d'Ansible qui sert à la gestion de la configuration qui automatise le stockage, les serveurs et la mise en réseau.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-Ansible)  

### 📌 2. Choix du système de log  
Choix entre les différents système de logs qu'on peut mettre en place qui prend en charge la possibilité de faire des recherches précise à travers nos logs.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/RSyslog-Zabbix)  

### 📌 3. Configuration PfSense  
Configurer le PfSense sur serverTwo qui doit :

* Appliquer les règles de pare-feu  
* Permettre à tous les proxmox d'accèder au réseaux externe  

### 📌 4. Documentation proxy  
Squid est un serveur proxy open-source largement utilisé pour optimiser l’accès au web, améliorer la sécurité et contrôler le trafic réseau. Il agit comme un intermédiaire entre les clients et les serveurs web, permettant de mettre en cache les requêtes HTTP, de filtrer le contenu et de gérer les connexions internet de manière efficace.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-Serveur-Proxy-(Squid))
</details>  

<details>
<summary>Jour 4</summary>  

# Résumé de la journée
1️⃣ 9h - 9h30 : Réunion du matin avec l'ensemble du groupe concernant les problèmes qu'on a eu et les solutions proposées

2️⃣ 9h30 - 12h : Travail individuel sur les différentes tâches 

3️⃣ 12h - 13h : Pause de midi

4️⃣ 13h - 18h : Travail individuel sur les différentes tâches personnelles

### 📌 1. Configuration PfSense  
Configurer le PfSense sur serverTwo qui doit :

Appliquer les règles de pare-feu
Permettre à tous les proxmox d'accèder au réseaux externe  

### 📌 2. Configuration des switchs  
il faut configurer 2 switchs pyhsiques :
- Un switch qui servira à la communication entre les serveurs (il n'est pas sensé avoir de configuration **il sera peut être nécessaire
d'y définir les différents VLANS)
- Un switch définit dans le schémas topologie qui fera le lien entre la zone user et le firewall de la zone srv-prox-prod-01, on y
retrouvera un vlan ainsi que les mesures de sécurité appropriés.  

### 📌 3. Documentation roaming profile  
Recherche de la documentation pour l'implémentation de la synchronisation de profile par poste.
[Documentation Roaming Profile](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-Roaming-Profile)

Informations générale
* Utilité
* Explication de l'utilisation
* Démarche  

### 📌 4. Configuration RAID ServerOne  
Suite au troubleshooting du ServerOne, nous avons établi la cause du problème et c'était la configuration RAID.
Il faut donc la configurer.

La tâche sera fini quand :

Le disque raid sera créer
Le disque sera set en bootable
L'installation de proxmox sera booter et fonctionnel par le systeme.  

### 📌 5. Documentation TroubleShooting  
Création de la documentation pour les troubleshooting :  

Installation proxmox impossible serveur 1 (problème raid) ✅  
Installation proxmox impossible serveur 2 (problème raid + config raid down) ✅  
Installation Proxmox impossible serveur 3 (problème écran)✅  
Debug PfSense ✅  
Permissions Proxmox ✅    

### 📌 6. Documentation Raid  
Documentation pour setup de Raid sur les serveurs.

Documentation RAID permettant de reproduire la manoeuvre.  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-RAID)  

### 📌 7. Documentation DNS et Reverse Proxy  
[DOC](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Documentation-DNS-et-Reverse-Proxy)
</details>