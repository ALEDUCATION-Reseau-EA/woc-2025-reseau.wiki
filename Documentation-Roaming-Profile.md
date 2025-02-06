# Roaming Profile

## **Informations générales:**

Le roaming profile permet de stocker les profils des utilisateurs sur un serveur pour que les utilisateurs puissent se connecter à leur compte utilisateur personnel depuis n’importe quel poste du réseau et donc ils retrouvent leurs paramètres de session et avoir accès à leur fichier depuis n’importe quel poste. Les utilisateurs reçoivent les mêmes paramètres de système d'exploitation et d'application peut importe sur quel ordinateur du réseau il est connecté.
Donc quand un utilisateur se connecte ses données de session sont chargées depuis le serveur central et une fois que l’utilisateur a fini et fermé sa session, les modifications qu’il a effectuées dans sa session sont synchronisées avec les serveurs. (Exemple si un utilisateur créer un dossier sur son bureau et puis quitte sa session et va se  reconnecter a sa session depuis un autre ordinateur il retrouvera bien son dossier créer sur le bureau).

## Utilité:

 - Comme les différents comptes sont centralisés sur un serveur, le roaming profile permet d’offrir de l’itinérance à tous les utilisateurs du réseau qui peuvent se connecter depuis n’importe quelle machine du réseau de l’entreprise et retrouver leur bureau avec leur configuration et fichiers.
 - Aussi permet de gagner en ressources car chaque machine n’a pas besoin de stocker les données(fichiers) de tous les utilisateurs.
 
 - Comme les profils sont centralisés sur le windows serveur, il est possible pour l’administrateur de gérer les comptes itinérant via les groupes utilisateur de l'AD. 
## Mise en place

### Prérequis:

- Un **contrôleur de domaine** sous Windows Server.
- Les ordinateurs clients doivent être joints aux services de domaine Active Directory

### Manip:



- Je crée sur mon Windows Server un dossier "profils" où seront enregistrés tous les différents roaming profile

![Sans titre](https://github.com/user-attachments/assets/0f618eda-fef7-4d51-870a-000aca84d835)

![Sans titre 2](https://github.com/user-attachments/assets/cf7f0400-ccd3-4088-a8fd-d01ff3acd888)

- Je vais dans les propriétés du dossier pour partager le dossier.

![Sans titre 3](https://github.com/user-attachments/assets/3017bbe0-0c09-4aeb-aef7-662826accffb)

![Sans titre 4](https://github.com/user-attachments/assets/d65116c1-8c9f-4e99-9c4e-82088a92077e)

- J'ajoute les utilisateurs du domaine pour qu'ils aient accès au dossier ici "Users"

![Sans titre 5](https://github.com/user-attachments/assets/2a40165e-a595-4648-94eb-837cceac82b0)

![Sans titre 6](https://github.com/user-attachments/assets/21e4b409-c9b2-48ae-ac05-d7f309d84a9f)

- Je donne le full contrôle à mes utilisateurs du domaine et ensuite j'applique les modifications réalisées.

![Sans titre 7](https://github.com/user-attachments/assets/cf44c0c7-7c0c-48eb-ba10-fb400ff53bf0)

![Sans titre 8](https://github.com/user-attachments/assets/7a74f1e5-df24-4dc4-ac7b-b67301311730)

![Sans titre 9](https://github.com/user-attachments/assets/54124f5f-d3d0-467a-8f74-c46512583497)

- Maintenant je dois lier ce dossier avec mes utilisateurs pour cela je vais dans les propriétés de mon utilisateur.

![Sans titre 10](https://github.com/user-attachments/assets/7b36ffb8-1f13-4bb2-81ee-c32d2ff1ca20)

- Dans l'onglet "Profile", je rajoute le path de mon fichier qui est le nom de mon serveur (ou l'ip du serveur si pas de nom), suivi du nom du dossier et ensuite le login de l'utilisateur entre "%". Dans ce cas-ci "\\CLIENT\profils$\%Jerome%".

![Sans titre 11](https://github.com/user-attachments/assets/ffd5c1ba-78ff-4036-bcf7-01fa0aa79330)
