
# Configuration d'OpenVPN sur pfSense

Voici une version simplifiée et condensée des étapes de configuration d'OpenVPN sur pfSense, divisée en trois grandes parties.

---

## Création des certificats

Pour commencer, une autorité de certification (CA) doit être créée afin de signer les certificats nécessaires. Accédez à **System > Certificates** dans pfSense. Dans la section des autorités de certification, ajoutez une nouvelle CA en sélectionnant l’option **Create an internal Certificate Authority**. Remplissez les champs nécessaires, comme le nom, le "Common Name" (ex. : VPN-CA), et le code du pays, puis sauvegardez.

Ensuite, créez un certificat serveur. Dans la même section, ajoutez un certificat en sélectionnant l’autorité de certification que vous avez créée. Définissez un nom pour le certificat (ex. : VPN-Server) et un "Common Name" (généralement le nom DNS ou FQDN). Configurez le certificat comme **Server Certificate**, ajoutez le nom DNS pour le VPN, et sauvegardez. Ces certificats sont maintenant prêts à être utilisés pour OpenVPN.

---

## Création d’un utilisateur

La gestion des utilisateurs se fait via **System > User Manager**. Créez un nouvel utilisateur en ajoutant son identifiant, son mot de passe et son nom complet. Si vous souhaitez activer l’authentification par certificat en plus du mot de passe, cochez l’option pour créer un certificat utilisateur. Choisissez l’autorité de certification appropriée et donnez un nom au certificat utilisateur. Enfin, sauvegardez les paramètres. 

L’utilisateur ainsi créé pourra se connecter au VPN avec ses identifiants ou, si configuré, avec un certificat personnel.

---

## Certificats et utilisateurs prêts

À ce stade, l’autorité de certification, le certificat serveur, et les utilisateurs sont configurés. Ces éléments constituent la base pour activer et configurer le service OpenVPN sur pfSense.

## Lien utilisé 

consulté le 05/02/2025, https://rdr-it.com/pfsense-configuration-dun-vpn-client-a-site-avec-openvpn/




