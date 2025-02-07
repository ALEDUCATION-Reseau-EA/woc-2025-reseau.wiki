# Documentation pour la réunion intergroupe (04/02/2024)
## Questions 

-Quels services devons nous prioriser dans notre infrastructure ?

-Comment allons nous répartir la charge entre les différents serveurs ?

-Comment arranger la connectivité avec l'autre entreprise ? 

-Quel rôle attribuer à chaque serveur ?

-Devons nous utiliser un stockage partagé entre les deux serveurs ?

***

## Information sur notre topologie

Suite au conseil de monsieur Schalkwijk nous avons mis notre proxy (10.1.2.10) pour la gestion et le filtrage des accès externes dans une DMZ2

Il nous a aussi conseillé de mettre notre bastion directement connecté à notre switch de la zone interne car à la base nous l'avions à la base connecté directement au firewall

l'utilisation de 2 firewall (pour protéger la zone serveur) a été validée par le prof, on aurait pu aussi utiliser un seul firewall et spécifier des règles différentes pour chaque interface VLAN (mais cela manque de modularité)

Il nous a aussi conseillé d'utiliser une nomenclature comme ceci : a.b.c.d

* a) utiliser 10 comme premier digit  
* b) utiliser un numéro par rapport à quel entreprise on est
* c et d) utiliser différents numéro pour diviser les différentes zones de l'entreprise  

Conclusion:

✅ Un firewall interne pour protéger notre zone serveur.  
✅ Un proxy en DMZ2 pour filtrer le trafic sortant.  
✅ Un VPN pour les connexions distantes sécurisées.  
✅ Un bastion pour l’administration.  

***

## Ce que nous avons réussi à mettre en place

Etant donné les problèmes que nous avons eus avec nos différents serveurs, nous n'avons pas encore pu avancer sur notre infrastructure.

### Edit

Nous avons enfin accès à nos serveurs, donc nos 4 serveurs sont maintenant up et les proxy sont installés dessus.

***

## Les difficultés rencontrées

- Nos serveurs n'étaient pas fonctionnels

***

## Définition des besoins pour connecter les 2 infra:

- Accès aux ressources partagées
- Interconnexion sécurisée des réseaux 
- Gestion des accès et des permissions
- Résilience et haute disponibilité

Solution possible

- VPN inter-site

***

## Définition des besoins pour la connexion des 2 AD

### Solution possible

- Forêt Unique avec Plusieurs Domaines
- Forêts Séparées avec une Relation d’Approbation (Trust)

## Résumé de la réunion intergroupe 04.02
### L'infrastructure de l'autre groupe
Dans un premier temps, nous avons discuté afin de prendre connaissance de l'infrastructure et pouvoir voir ce que l'autre groupe avait fait de différents de ce que nous avions fait. 
- Plusieurs tunnels, 1 par équipe permettant que les équipes aient accès à ce dont ils ont besoins 
- 3 gros réseaux : DMZ, LAN, ...
- Attribution des IPs en 10.0.0.0 et le VPN en 172.16.0.0
- Serveur dédié au pfsense contrairement à nous qui avons un pfsense pour un proxmox 

### L'accès entre les infrastructures
Nous avons ensuite discuté de l'accès entre nos deux infrastructures. 
- Cet accès doit être minimal afin d'éviter qu'une personne puisse supprimer des choses importantes ou même l'entièreté de nos infrastructures par inadvertance
- Une idée proposée serait qu'une seule personne de chaque groupe ait accès à l'autre infrastructure pour limiter l'accès
- Une idée proposée serait de faire des tunnels entre équipes pour la communication entre groupe sans avoir accès à la totalité de l'infrastructure pour l'autre groupe

# Documentation pour la réunion intergroupe (05/02/2024)
## Questions 

- Comment arranger l'AD pour les deux groupes ?

- Quel est le nom complet de votre forêt/domaine ?

- Combien de contrôleurs de domaine (DC) avez-vous ? Et où sont-ils situés ?

- Quels types de ressources seront partagées entre les deux forêts ?

- Quels utilisateurs ou groupes de votre forêt doivent accéder à nos ressources ?

## Ce que nous avons réussi à mettre en place

- Installation des proxmoxs sur nos 3 serveurs.

- Implémentation du premier firewall (Pfsense) sur notre premier proxmox.

- Accès Internet sur 2 de nos proxmox.

## Les difficultés rencontrées

- Nous ne savions pas comment mettre à jour notre proxmox.

- L'un de nos serveur ne fonctionnait toujours pas.

- Problème avec la NAT dans Pfsense.
