Assurez-vous d’avoir :

✔ Un serveur Windows Server 2022

# Schéma de L'AD

![image](https://github.com/user-attachments/assets/5c2412bd-7d55-443f-80dd-a15d9fe72176)

# Groupes
* IT
  * Group scope : Globale
  * Group type : Security
  * Home directory
* Administration
  * Group scope : Globale
  * Group type : Security
  * Home directory
* Formateur
  * Group scope : Globale
  * Group type : Security
  * Home directory
* Direction
  * Group scope : Globale
  * Group type : Security
  * Home directory
* Secrétariat
  * Group scope : Globale
  * Group type : Security
  * Home directory
* Equipe web
  * Group scope : Globale
  * Group type : Security
  * Home directory
* Invitée
  * Group scope : Globale / Universal
  * Group type : Distribution

## Pourquoi sécurité pour tous mais distribution pour “Invitée” ?

Le groupe “Invitée” contrairement aux autres groupes, est utilisé principalement pour des raisons de communications, ce qui vise la diffusion de message et mail électronique. Ce type de groupe n’a donc pas spécifiquement besoin d’avoir accès à des ressources particulières ou sensibles.

## Pourquoi globale?

Ces groupes ne sont utilisables que dans le contexte des domaines et sous-domaines de l’entreprise, les autres domaines de la forêt n’y ont donc pas accès.

Nous pourrions dans un certain aspect mettre le groupe “Invitée” en universal pour qu’il puisse être accessible par les deux entreprises, néanmoins, il devra être prédéfinis dans le catalogue globale regroupant des éléments de l’ensemble de la forêt.

# Démarche

[Wiki sur le setup de l'AD sur un windows server 2022](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Troisi%C3%A8me-tp#cr%C3%A9ation-des-diff%C3%A9rentes-parties-de-active-directory)

Nous allons maintenant nous occuper de créer les différents intervenants de notre Active Directory. Tout d'abord nous aurons les utilisateurs qui sont souvent associés aux employés. Ensuite, nous aurons les groupes qui vont nous permettre de regrouper nos utilisateurs. Pour finir, nous aurons les ordinateurs qui vont représenter les différentes machines de notre système.  
                   
Nous aurons donc comme OUs :                                                                           
🔹 Utilisateur (User) : Représente un compte utilisateur avec un login/mot de passe.                                                                   
🔹 Groupe (Group) : Contient plusieurs utilisateurs pour gérer les permissions.                                                                            
🔹 Ordinateur (Computer) : Correspond aux postes clients et serveurs du réseau.  
                                                                       

```
aleducation.be 
├── Utilisateurs
│   ├── IT
│   ├── Administration
│   ├── Direction
│   ├── Secrétariat
│   ├── Formateur
│   ├── Équipe Web
│   ├── Invitée
├── Ordinateurs
│   ├── PC Bureau
│   ├── Serveurs
```

Création des départements dans l’OU groupes (IT, Administration, Direction, Secrétariat, Formateur, Équipe Web, Invitée).

## Création des home directory.

Vidéo explicative : https://www.youtube.com/watch?v=Ry2--wJ9Tfc                                                   
Les dossiers de chaque utilisateur sont conservés dans un serveurs (à voir si il sera directement sur le serveur AD où sur un serveur de fichiers).

**Il est très peu recommandé de placer un dossier partagé sur l’AD elle-même en production pour cause de sécurité.**    
                                  
Le mieux est de créer un dossier global regroupant tous les dossiers d’utilisateurs qui seront partagés avec ces derniers. L'interaction de ce fichier global ne devrait être possible que par l’administration chargée de les gérer.

Une première chose à faire avant de concevoir les home directory est de retirer les permissions in hérité du dossier parent. Pour cela, rendez vous avec un clique droit dans l’onglet sécurité du dossier globale, puis “advanced ⇒ disabled inheritance”, convertissez les permissions héritées en permissions explicites.

Une fois cela fait, vous pouvez vous rendre dans l’onglet sécurité pour éditer les permissions des groupes où utilisateurs concernés, ne donnez l’accès qu’au instance ayant la permissions de modifier ces ressources dans l'entreprise.                                                      
Vous pouvez maintenant partager le dossier en vous rendant dans sharing/partagé ⇒ avancée, donnez un nom correspondant à vos demandes sous la forme **folder_name**$.

N’oubliez pas d’attribuer les permissions donner à ceux pouvant accéder aux dossier global de sharing (utilisateurs, IT, etc.).                         
La dernière démarche est de vous rendre dans le ADUC du serveur AD et sélectionnez l’utilisateur correspondant dans l’onglet profil. Dans la section “Home folder”, cochez le bulle connect, choisissez une lettre de partitionnement et enfin introduisez la path du dossier que vous voulez créer dans le dossier partagé globale, par exemple “_\\server_name\folder_name$\%username%_”.
* server_name ⇒ le nom du serveur sur lequel se trouve le dossier de partage global
* folder_name$ ⇒ le nom du dossier (ou path si nécessaires), du dossier à partager (le dollar est utilisé pour garder le fichier cachée!)
* %username% ⇒ on utilise le nom de l’utilisateur comme nom de fichier

## File sharing pour chaque départements

[Wiki montrant un partage de folders pour un département](https://github.com/jclaerhout/Admin-des-reseaux/wiki/1.-File-sharing)

**_La direction doit avoir accès à tous les dossiers partagés._**

(pour le sharing de dossiers pour chaque utilisateurs peu importe le départements, il faut : 
* donner le contrôle totale du home directory de son user
* le user crée un dossier qu'il souhaite partager
* il donne autorisation aux users qu'il souhaite partager
)

## Implémentation des stratégies de groupe (GPO)

Les Group Policy Objects (GPO) permettent d’imposer des règles de sécurité et configurations réseau aux utilisateurs et machines.

🔹 Exemple de GPO : Imposer un mot de passe fort                             
1️⃣ Ouvrir Group Policy Management                                                
2️⃣ Aller dans Default Domain Policy                                              
3️⃣ Modifier les paramètres sous Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy                                         
4️⃣ Activer les paramètres suivants :                                                 

Minimum password length : 12 caractères                                                 
Password complexity : Activé                                                             
Account lockout threshold : 5 tentatives                 

## Justification des droits accordés aux membres du staff informatique

Le staff informatique doit avoir un niveau d'accès suffisant pour effectuer son travail, tout en évitant de compromettre la sécurité globale du système. C’est pourquoi nous avons défini des droits spécifiques pour chaque rôle.

**Administrateurs système** : Ils ont un accès total aux serveurs, aux logs, aux comptes utilisateurs, à la gestion du réseau et aux Group Policy Objects (GPO).

**Support technique** : Ils ont la possibilité de réinitialiser les mots de passe des utilisateurs, de gérer les imprimantes et les postes de travail, ainsi qu’un accès en lecture à l’Active Directory (AD). L’accès en lecture uniquement empêche toute mauvaise manipulation de l’AD.

**Développeurs** : Ils ont uniquement accès aux serveurs de développement/test et aux bases de données liées aux projets. En revanche, ils n'ont pas accès aux comptes utilisateurs ni aux GPO, car leur rôle est de tester et de déployer leurs applications. Leur accès aux bases de données est limité à celles nécessaires à leurs projets.

**administrateurs réseau** : ils ont  accès aux équipements réseaux routeurs, switchs , firewalls et une gestion des VLANs et VPS . 

[Delegate control in AD step by step](https://activedirectorypro.com/delegate-control-in-active-directory/)

## Gestion des Accès par Rôle

<details>
  <summary><strong>📌 1. IT</strong></summary>
  
  - Accès complet aux serveurs et aux équipements réseau
  - Gestion des comptes utilisateurs et des groupes dans Active Directory
  - Accès en lecture/écriture aux partages réseau et dossiers d’administration
  - Accès aux stratégies de groupe (GPO) et gestion des permissions
  - Accès distant aux machines pour le support technique
  
</details>

<details>
  <summary><strong>📌 2. Administration</strong></summary>
  
  - Accès en lecture aux fichiers et dossiers partagés de leur département
  - Accès aux applications internes de gestion
  - Accès restreint aux imprimantes et ressources réseau
  - Aucun accès aux configurations système ou réseau
  
</details>

<details>
  <summary><strong>📌 3. Direction</strong></summary>
  
  - Accès en lecture/écriture aux fichiers de l’entreprise
  - Accès sécurisé aux documents confidentiels et financiers
  - Accès en lecture aux rapports générés par les équipes IT
  - Aucun accès aux configurations système ou administratives
  
</details>

<details>
  <summary><strong>📌 4. Secrétariat</strong></summary>
  
  - Accès aux documents administratifs et aux fichiers de correspondance
  - Accès en lecture aux dossiers des départements pour la gestion des communications
  - Accès aux imprimantes et aux ressources bureautiques
  - Accès limité aux partages réseau
  
</details>

<details>
  <summary><strong>📌 5. Formateur</strong></summary>
  
  - Accès aux bases de données nécessaires pour les formateurs
  - Accès en lecture aux fichiers de documentation
  - Aucun accès aux ressources réseau ou aux partages de fichiers
  
</details>

<details>
  <summary><strong>📌 6. Équipe Web</strong></summary>
  
  - Accès aux serveurs de développement et de production web
  - Accès aux bases de données nécessaires aux projets web
  - Accès en lecture aux fichiers de documentation technique
  - Aucun accès aux données sensibles des autres départements
  
</details>

<details>
  <summary><strong>📌 7. Invités</strong></summary>
  
  - Accès à un réseau Wi-Fi isolé (VLAN dédié)
  - Accès limité aux outils de communication internes (emails, messagerie)
  - Aucun accès aux ressources réseau ou aux partages de fichiers
  
</details>


# NTP

[Wiki avec le setup du NTP](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Troisi%C3%A8me-tp#impl%C3%A9mentation-du-ntp-network-time-protocol)

# Serveur de mise à jour

_Windows server update services (WSUS) ⇒ Permet de faire des mise à jour automatique sur des appareils windows d’un parc informatique._

_Installation par microsoft:_ https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/1-install-the-wsus-server-role

**_Pourquoi?_**

Il a des services de mise à jour local géré par Windows. Par défaut, les services de mise à jour Windows update sollicitent **les serveurs Microsoft Update**. Néanmoins, cela provoque des comportements aléatoires sur _quand et comment_ les mise à jour d’un système est fait. En prenant en compte que chaque machine est autonome, on peut se retrouver avec des machines faisant des mise à jour de façon arbitraire, **quelque chose que l’on veut éviter**.

Mettre en place ce genre d’infrastructure nous apporte:
* synchroniser les mise à jour
* gérer les mise à jour
* suivre les mise à jour en cours
* contrôler les mise à jour et comportements sur les machines
* refuser et accepter des mise à jour
* télécharger qu’une seul fois une mise à jour
* …

**En termes de sécurité, les mises à jour permettent d’ajouter des fonctionnalités utiles, de fixer ou corriger des bugs fonctionnels ou bugs de sécurité.**

**_On réduit les potentielles vulnérabilités connues et les chances d’être touchées par des cyberattaques dangereuses._**  

# Autres solutions pour la gestion des mises à jour  

Il existe également d'autres options pour effectuer des mises à jour, que vous pouvez envisager si vous recherchez une solution plus complète ou si vous souhaitez plus de flexibilité. Par exemple, la mise en place de Microsoft Endpoint Configuration Manager (anciennement SCCM) ou de Windows Autopilot. Vous trouverez ci-dessous plus de précisions concernant ces deux options.

## Microsoft Endpoint Configuration Manager  

Il fait partie de la famille de produits Microsoft Intune qui est une solution intégrée pour la gestion de tous vos appareils. Microsoft réunit Gestionnaire de configuration et Intune, sans migration complexe, tout en tirant parti de la puissance du cloud Microsoft à votre rythme.

### Mesures pour déployer ?  

Pour déployer MECM (SCCM), vous avez besoin de serveurs dédiés, dont un serveur principal et éventuellement des serveurs secondaires, ainsi qu'un serveur SQL pour la gestion des bases de données. Une bande passante suffisante est nécessaire pour la communication et la distribution des mises à jour et applications. MECM s'intègre mieux avec Active Directory pour gérer les groupes d’utilisateurs et d’appareils. Vous devez également prévoir des licences et coûts de maintenance. En termes de logiciels, vos serveurs et clients doivent être compatibles avec MECM, et un serveur SQL récent est recommandé. Enfin, des administrateurs systèmes qualifiés sont nécessaires pour gérer MECM, Windows Server, SQL Server et les mises à jour.

### Procédure  
[youtube](https://youtu.be/g64ev6dYP2k?si=JgR3EQm2u5ocQxMn)

### Avantages  
- **Gestion complète du cycle de vie des appareils** : Déploiement des systèmes d'exploitation, gestion des applications et configurations.
- **Mises à jour et patching avancés** : Contrôle total des mises à jour avec une gestion flexible et granulaire.
- **Rapports et monitoring avancés** : Inventaire détaillé et rapports sur les mises à jour et la conformité.
- **Gestion des appareils mobiles et autres plateformes** : Prise en charge des appareils mobiles (iOS, Android) et autres systèmes (Linux, macOS).
- **Automatisation et réduction de la charge administrative** : Automatisation des tâches répétitives pour améliorer l'efficacité.

### Inconvénients  
- **Coût élevé** : Licences, maintenance, support et mises à jour régulières peuvent représenter un investissement important.
- **Complexité de mise en œuvre et de gestion** : Nécessite des ressources spécialisées et peut entraîner des coûts de formation.
- **Dépendance à l'infrastructure Active Directory** : Fonctionne de manière optimale avec Active Directory, rendant l'intégration plus difficile sans cette infrastructure.
- **Besoins en ressources matérielles et réseau** : Nécessite une infrastructure réseau et des serveurs puissants, particulièrement pour de grandes entreprises.
- **Maintenance continue** : Demande une gestion continue des mises à jour, des déploiements et des fonctionnalités pour éviter des ralentissements ou des inefficacités.

## Windows Autopilot  

C’est un ensemble de technologies qui automatisent la configuration de nouveaux appareils, afin de faciliter leur déploiement et d'améliorer la productivité. Il est également utilisé pour réinitialiser, réutiliser et récupérer des appareils. 

### Mesures pour déployer ?  

Pour déployer Windows Autopilot sur un environnement Windows Server 2022, il faut d’abord s’assurer que le serveur est bien configuré pour supporter l’intégration avec Azure Active Directory (Azure AD). Vous devrez aussi configurer un profil Autopilot, qui définira les paramètres de déploiement et de configuration des appareils. De plus, vérifiez que le réseau du serveur dispose de la bande passante nécessaire pour gérer les déploiements et les mises à jour. N'oubliez pas de tester d’abord sur quelques machines pour éviter tout problème lors du déploiement à grande échelle. Assurez-vous également que votre équipe IT est formée pour gérer et résoudre les problèmes éventuels.

### Procédure  
[lien](https://learn.microsoft.com/fr-fr/autopilot/tutorial/self-deploying/self-deploying-deploy-device)

### Avantages  
- **Automatisation des mises à jour initiales** : Les appareils déployés via Autopilot reçoivent automatiquement les dernières mises à jour dès leur premier démarrage, sans besoin d'images pré-configurées.
- **Simplicité et réduction des coûts** : Autopilot réduit l'intervention humaine et les coûts liés à la gestion des mises à jour, en automatisant leur application au moment du déploiement.
- **Gestion des appareils à distance** : Autopilot permet de configurer et mettre à jour les appareils à distance via le cloud, sans nécessiter de serveur local ou de connexion spécifique.
- **Flexibilité dans la gestion des mises à jour** : Avec Windows Update for Business, Autopilot permet aux administrateurs de gérer les fenêtres et canaux de mise à jour, offrant un contrôle optimal.
- **Simplification de la configuration des mises à jour** : Les appareils sont automatiquement configurés pour recevoir les mises à jour sans tâches manuelles, simplifiant la gestion par rapport à des outils comme WSUS.

### Inconvénients  
- **Dépendance aux services cloud** : Windows Autopilot nécessite une infrastructure cloud (Azure AD, Intune), ce qui peut entraîner des coûts supplémentaires et des interruptions si les services cloud rencontrent des problèmes.
- **Gestion moins granulaire des mises à jour** : Autopilot offre moins de contrôle sur les mises à jour des applications tierces et ne gère pas aussi précisément les mises à jour non-Windows, contrairement à des solutions comme MECM.
- **Limitations dans les scénarios complexes** : Pour des configurations spécifiques ou des personnalisations poussées, Autopilot peut être insuffisant, nécessitant des outils comme MECM ou des images personnalisées.
- **Problèmes de compatibilité avec les appareils existants** : Les appareils non enregistrés dans Azure AD ou Intune nécessitent des étapes supplémentaires pour être gérés via Autopilot, compliquant son adoption dans les organisations avec un parc d’appareils déjà en place.


