
# Configuration d'OpenVPN sur pfSense

Voici une version simplifiée et condensée des étapes de configuration d'OpenVPN sur pfSense, divisée en trois grandes parties.

---

## Création des certificats

Pour commencer, une autorité de certification (CA) doit être créée afin de signer les certificats nécessaires. Accédez à **System > Certificates** dans pfSense. Dans la section des autorités de certification, ajoutez une nouvelle CA en sélectionnant l’option **Create an internal Certificate Authority**. Remplissez les champs nécessaires, comme le nom, le "Common Name" (ex. : VPN-CA), et le code du pays, puis sauvegardez.

Ensuite, créez un certificat serveur. Dans la même section, ajoutez un certificat en sélectionnant l’autorité de certification que vous avez créée. Définissez un nom pour le certificat (ex. : VPN-Server) et un "Common Name" (généralement le nom DNS ou FQDN). Configurez le certificat comme **Server Certificate**, ajoutez le nom DNS pour le VPN, et sauvegardez. Ces certificats sont maintenant prêts à être utilisés pour OpenVPN.

### Étapes à suivre pour la configuration
<details>
  <summary>Cliquer pour afficher la documentation</summary>

![image](https://github.com/user-attachments/assets/69375457-68d7-4c77-8d29-33d044ad8704)  

![image](https://github.com/user-attachments/assets/5a49fc20-4ce5-4f22-aea7-7c9f0e233706)  

![image](https://github.com/user-attachments/assets/427d5b7d-e88d-4f07-af6f-cb6c94601407)  

![image](https://github.com/user-attachments/assets/a8f22cc3-66eb-457f-a19d-69d7bae4f84b)  

![image](https://github.com/user-attachments/assets/54b2b7df-faf8-4957-8db5-37128cba9a82)  

</details>



---

## Création d’un utilisateur

La gestion des utilisateurs se fait via **System > User Manager**. Créez un nouvel utilisateur en ajoutant son identifiant, son mot de passe et son nom complet. Si vous souhaitez activer l’authentification par certificat en plus du mot de passe, cochez l’option pour créer un certificat utilisateur. Choisissez l’autorité de certification appropriée et donnez un nom au certificat utilisateur. Enfin, sauvegardez les paramètres. 

L’utilisateur ainsi créé pourra se connecter au VPN avec ses identifiants ou, si configuré, avec un certificat personnel.

### Étapes à suivre pour la configuration
<details>
  <summary>Cliquer pour afficher la documentation</summary>

![image](https://github.com/user-attachments/assets/4cda84e0-e6b8-4380-8dca-ff1d7c430c9a)  

![image](https://github.com/user-attachments/assets/6e7eb9f3-c5e1-43bb-9d45-98d62af6c6ca)  

![image](https://github.com/user-attachments/assets/41b82e0b-f732-417e-8449-49ce2541d356)  


</details>

---

## Certificats et utilisateurs prêts

À ce stade, l’autorité de certification, le certificat serveur, et les utilisateurs sont configurés. Ces éléments constituent la base pour activer et configurer le service OpenVPN sur pfSense.

## Lien utilisé 

consulté le 05/02/2025, https://rdr-it.com/pfsense-configuration-dun-vpn-client-a-site-avec-openvpn/




