# Installation et configuration de WireGuard sur pfSense

## 1. Installation de WireGuard
1. Accédez à **System** → **Packet Manager** → **Available Packages**.

2. Recherchez **WireGuard** et installez-le.  
→ Si vous rencontrez une erreur, rechargez la page.  
→ Cliquez sur "Confirm" et patientez jusqu'à ce que vous voyez cette page :
![image](https://github.com/user-attachments/assets/f274e5d7-8d30-4b8e-95bb-b6bb9eebe369)


## 2. Création du tunnel WireGuard
1. Allez dans **VPN** → **WireGuard** → **Tunnels** → **Add Tunnel**.

![image](https://github.com/user-attachments/assets/9f19b0cb-9e3a-4b79-8d2a-0543dc6cb72a)

2. Ajoutez une description.
3. Définissez le port à **51820** (par défaut).
4. Générez une interface key.

![image](https://github.com/user-attachments/assets/f70d2be0-890d-4691-9372-676e1c6b659f)

5. Copiez et conservez la clé publique générée.

![image](https://github.com/user-attachments/assets/458be24e-9bb8-4b15-8b5f-458d08060e02)

### Activation de WireGuard
1. Accédez à **VPN** → **WireGuard** → **Settings**.
2. Vérifiez que **Enable WireGuard** est coché.
3. Cliquez sur **Save**.

![image](https://github.com/user-attachments/assets/480fb6f3-880f-4154-a5b4-1b1f87ab7ec7)

## 3. Assignation d'une interface à WireGuard
1. Allez dans **Interfaces** → **Interface Assignment**.
2. Sélectionnez le tunnel créé.
3. Cliquez sur **Add**.

   ![Assignation de l'interface](https://github.com/user-attachments/assets/2a48b47d-1dbf-4838-bbb6-5141cb115d03)

4. Cliquez sur l'interface nouvellement ajoutée et renommez-la.
5. Cochez **Enable** pour activer l'interface.
6. Configurez **IPv4 Configuration Type** en **Static IPv4**.
7. Définissez l'adresse IP à **10.99.1.1/24**.

   ![Configuration de l'interface](https://github.com/user-attachments/assets/0c0b09fd-536a-432c-b41e-4842ff2ab9f9)

8. Sauvegardez la configuration.

## 4. Configuration des règles firewall
1. Ajoutez une règle pour l'interface WireGuard créée précédemment.

   ![Ajout d'une règle firewall](https://github.com/user-attachments/assets/3c347812-01ef-45d4-b739-218fe25f286f)

2. Appliquez la règle.
3. Ajoutez une règle similaire pour l'interface **WAN**.

   ![Ajout d'une règle WAN](https://github.com/user-attachments/assets/93e9b789-ee81-43e3-88e8-3eeeccf9a9da)

## 5. Installation et configuration de l'application WireGuard
1. Installez l'application WireGuard sur votre appareil.
2. Ajoutez un tunnel.

   ![Ajout d'un tunnel sur l'application](https://github.com/user-attachments/assets/fb661808-4c7f-4522-b5da-6d32444ac327)

3. Renommez le tunnel.
4. Copiez et conservez la clé publique générée.

   ![Copier la clé publique](https://github.com/user-attachments/assets/f7fac877-7e4a-469c-af60-8ab91cca0c1b)

## 6. Création d'un Peer
1. Accédez à **VPN** → **WireGuard** → **Peers**.
2. Cliquez sur **Add Peer**.

   ![Ajout d'un Peer](https://github.com/user-attachments/assets/43d420ef-5669-45cf-aee9-627c20c2a33e)

3. Sélectionnez le tunnel déjà créé.
4. Ajoutez une description.
5. Copiez la clé publique récupérée sur l'application WireGuard.
6. Générez une **Pre-Shared Key**.

   ![Générer une Pre-Shared Key](https://github.com/user-attachments/assets/c71b7383-48c0-48e5-8b60-47909becc3dd)

   ![Copier la Pre-Shared Key](https://github.com/user-attachments/assets/577a179b-e440-4a7b-9331-ff057e8533bf)

7. Définissez le range d'IP attribué au client (**10.99.1.0/24**).
   - Pour attribuer une adresse unique pour les tests, utilisez **/32**.

   ![Définition du range IP](https://github.com/user-attachments/assets/9a896bfd-1a93-48ec-9a1b-1efdc7207e4d)

8. Vérifiez que **Enable Peer** est coché et sauvegardez la configuration.

## 7. Configuration de l'application WireGuard
1. Configurez l'application en utilisant les informations générées.
2. Assurez-vous que les paramètres correspondent à ceux du pfSense.
3. Connectez-vous au tunnel et testez la connexion.

   ![Configuration de l'application WireGuard](https://github.com/user-attachments/assets/dbc5690b-94c0-45b5-a1d3-10a4eb1cf872)




    





  




   


   
  





