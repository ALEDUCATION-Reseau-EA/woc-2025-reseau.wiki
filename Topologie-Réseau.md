![image](https://cdn.discordapp.com/attachments/483722014318788628/1337332749417189457/schemasPhysique.drawio.png?ex=67a70fad&is=67a5be2d&hm=1c196bc72cd1ed0e33e9cf853921e7a29726c002edf01cdc0a4bbd68a5d24c24&)
### Résumé de la topologie réseau :

1. **Utilisateurs** :
   - Un réseau utilisateur en **10.1.4.0/24** avec des postes configurés en **AD/DHCP**.
   - Connecté via un switch en **10.1.99.2**.
   - Le **premier firewall** gère les VLAN des **utilisateurs** et les deux **DMZ**.

2. **Infrastructure principale** :
   - Trois serveurs proxmox (**Server One**, **Server Two** et Server Three).
   - Un **premier firewall** pour la gestion des VLAN utilisateurs et DMZ.
   - Un **deuxième firewall** qui gère les réseaux **interne** et **bastion**.

3. **Zones réseau** :
   - **DMZ.1 (10.1.1.0/24)** : Contient un **reverse proxy**, un serveur **DNS**, et un serveur **WEB**.
   - **DMZ.2 (10.1.2.0/24)** : Héberge un **serveur proxy** supplémentaire.
   - **VPN (10.99.1.0/24 - VLAN 99)** : Les utilisateurs VPN se voient attribuer une IP dans cette plage, ce qui permet de leur appliquer des règles spécifiques via le firewall.
   - **Interne (10.1.3.0/24)** : Contient des services critiques comme **Active Directory (AD)**, un **serveur web interne**, **NTP**, et **DB**.
   - **Bastion (10.1.10.0/29)** : Machine de **management** en **10.1.10.5**.

4. **Gestion du trafic** :
   - Toute requête provenant d’**Internet** passe par le **proxy**, qui redirige vers la zone concernée ou bloque la requête selon les règles établies.
   - L'IP publique **193.190.65.85** est utilisée pour l’accès externe.
   - Utilisation de **LinuxBridge** pour la connectivité entre différentes zones internes.



