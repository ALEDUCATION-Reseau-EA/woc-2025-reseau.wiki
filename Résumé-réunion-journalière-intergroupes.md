# Résumé réunion journalière intergroupes
## Question 

-Quels services devons nous prioriser dans notre infrastructure ?

-Comment allons nous répartir la charge entre les différents serveurs ?

-Est ce que vous avez déjà réfléchie sur comment organiser les VLAN pour séparer les différents services ?

-Quel rôle attribuer à chaque serveur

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

Les difficultés rencontrées:

- Nos serveurs n'étaient pas fonctionnels
--------------------------------------------------------------------------------------------
Définition des besoins pour connecter les 2 infra:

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

