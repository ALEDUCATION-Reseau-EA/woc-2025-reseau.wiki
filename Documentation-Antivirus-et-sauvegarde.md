# Antivirus  
## Antivirus pour les postes Utilisateurs  
### Objectif:  
Protéger les postes utilisateurs contre les malwares, ransomwares et attaques de phishing.  
  
### Solutions:  
Microsoft Defender for Endpoint (intégré avec Active Directory).  
  
### Actions:  
* Configurer l'Active Directory pour que tous les postes soient intégrés dedans.  
* Créer une GPO pour le déploiement de Mircosoft Defender.  
* Dans la GPO, activez la surveillance et les mises à jour automatiques.  
* Planifier des analyses en dehors des heures de travails.  

## Antivirus pour les serveurs dans la zone interne  
### Serveurs concernés:  
AD, Web interne, NTP, DB
### Solutions:  
ClamAV (openSource)  
### Actions:  
Pour installer ClamAV sur les machines : sudo apt install clamav  
Pour mettre à jour les signatures de virus : sudo freshclam  
Planifier des analyses régulières : clamscan -r / --bell -i  

## Antivirus pour les serveurs en DMZ  
### Serveurs concernés  
Reverse proxy, DNS, Web externe, proxy  
### Solutions:  
ClamAV (openSource)  
### Actions:  
Mêmes étapes que pour les serveurs internes.  
Utilisez clamd pour la surveillance des fichiers.  
Installez Fail2Ban pour bloquer les ips suspectes.  
## Protection machine management (Bastion)  
### Solutions:  
Microsoft Defender  
### Actions:  
Activez la journalisation des accès.  

# Implémentations des solutions de sauvegardes  
## Sauvegardes des serveurs critiques  



