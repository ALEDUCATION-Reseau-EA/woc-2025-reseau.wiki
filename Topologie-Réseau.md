
![image](https://github.com/user-attachments/assets/aa9f3b38-a953-4cc4-9e6c-20f7ffa38cb7)

### Résumé de la topologie réseau :

1. **Utilisateurs** :
   - Un réseau utilisateur en **10.1.4.0/24** avec des postes configurés en **AD/DHCP**.
   - Connecté via un switch en **10.1.99.2**.
   - Le **premier firewall** gère les VLAN des **utilisateurs** et de la **DMZ**.

2. **Infrastructure principale** :
   - Deux serveurs proxmox (**srv-prox-prod-01** et **srv-prox-prod-02**).
   - Un **premier firewall** pour la gestion des VLAN utilisateurs et DMZ.
   - Un **deuxième firewall** qui gère les réseaux **interne** et **bastion**.

3. **Zones réseau** :
   - **DMZ (10.1.1.0/24)** : Contient un **reverse proxy**, un serveur **DNS**, et un serveur **WEB**.
   - **VPN (10.99.1.0/24 - VLAN 99)** : Les utilisateurs VPN se voient attribuer une IP dans cette plage, ce qui permet de leur appliquer des règles spécifiques via le firewall.
   - **DMZ.2 (10.1.2.0/24)** : Héberge un **serveur proxy** supplémentaire.
   - **Interne (10.1.3.0/24)** : Contient des services critiques comme **Active Directory (AD)**, un **serveur web interne**, **NTP**, et **DB**.
   - **Bastion (10.1.10.0/30)** : Machine de **management** en **10.1.10.2**.

4. **Gestion du trafic** :
   - Toute requête provenant d’**Internet** passe par le **proxy**, qui redirige vers la zone concernée ou bloque la requête selon les règles établies.
   - L'IP publique **193.190.65.85** est utilisée pour l’accès externe.
   - Utilisation de **vBridge** pour la connectivité entre différentes zones internes.



