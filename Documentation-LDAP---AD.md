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

# Script pour automatiser les OUs, groupes et utilisateurs
## Génération des unités d'organisation
```powershell
$domainName = "votre_domaine.local"
New-ADOrganizationalUnit -Name "Utilisateurs" -Path "DC=$domainName"
New-ADOrganizationalUnit -Name "Groupes" -Path "DC=$domainName"
Write-Host "Les unités d'organisation 'Utilisateurs' et 'Groupes' ont été créées avec succès."
```

## Génération des groupes
```powershell
$domainName = "votre_domaine.local"
New-ADGroup -Name "IT" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
New-ADGroup -Name "Administration" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
New-ADGroup -Name "Formateur" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
New-ADGroup -Name "Direction" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
New-ADGroup -Name "Secrétariat" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
New-ADGroup -Name "Web" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
New-ADGroup -Name "Invitée" -GroupCategory Security -Path "OU=Groupes,DC=$domainName"
Write-Host "Les groupes ont été créés avec succès dans l'unité d'organisation 'Groupes'."
```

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

