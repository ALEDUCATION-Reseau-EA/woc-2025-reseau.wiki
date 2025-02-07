# **Rapport de Configuration VPN Site-to-Site OpenVPN via pfSense**

## **1. Introduction**
Ce document décrit la mise en place d'un tunnel VPN site-à-site entre **Entreprise A** (Client) et **Entreprise B** (Serveur) en utilisant OpenVPN sur pfSense. L'objectif est d'assurer une communication sécurisée entre les deux réseaux Active Directory (AD) des entreprises sans serveur OpenVPN dédié.

## **2. Architecture du Réseau**

### **2.1 Informations Générales**
- **Entreprise A (Client VPN)**
  - IP publique : **193.190.65.85**
  - Réseau privé AD : **10.1.4.0/24**
- **Entreprise B (Serveur VPN)**
  - IP publique : **193.190.65.86**
  - Réseau privé AD : **10.3.10.0/24**
- **Port OpenVPN utilisé** : **1198**
- **Protocole** : **UDP**
- **Tunnel VPN** : **192.168.100.0/30**


## **3. Configuration du Serveur VPN (pfSense - Entreprise B)**

### **3.1 Création de la Clé Partagée**
1. Accédez à l'interface Web de **pfSense (Entreprise B)**.
2. Allez dans **VPN > OpenVPN > Wizards**.
3. Sélectionnez **Peer to Peer (Shared Key)**.
4. Dans **Cryptographic Settings**, cliquez sur **Generate a Shared Key** et sauvegardez-la (elle sera utilisée par Entreprise A).

### **3.2 Configuration du Serveur OpenVPN**
1. Allez dans **VPN > OpenVPN > Servers**.
2. Cliquez sur **Add** et configurez les paramètres suivants :
   - **Mode** : Peer to Peer (Shared Key)
   - **Interface** : WAN
   - **Protocol** : UDP
   - **Port** : **1198**
   - **Tunnel Network** : 192.168.100.0/30
   - **Local Network** : 10.3.10.0/24
   - **Remote Network** : 10.1.4.0/24
   - **Shared Key** : Coller la clé générée
3. Sauvegardez et appliquez la configuration.

### **3.3 Configuration du Pare-feu sur pfSense (Entreprise B)**
1. Allez dans **Firewall > Rules > WAN**.
2. Ajoutez une règle permettant le trafic :
   - **Protocol** : UDP
   - **Source** : Any
   - **Destination** : WAN Address
   - **Port** : **1198**
3. Allez dans **Firewall > Rules > OpenVPN**.
4. Ajoutez une règle pour autoriser tout le trafic sur l'interface OpenVPN.

## **4. Configuration du Client VPN (pfSense - Entreprise A)**

### **4.1 Création du Client OpenVPN**
1. Accédez à l'interface Web de **pfSense (Entreprise A)**.
2. Allez dans **VPN > OpenVPN > Clients**.
3. Cliquez sur **Add** et configurez les paramètres suivants :
   - **Server Mode** : Peer to Peer (Shared Key)
   - **Interface** : WAN
   - **Server Host or Address** : **193.190.65.86** (IP publique d'Entreprise B)
   - **Port** : **1198**
   - **Protocol** : UDP
   - **Tunnel Network** : 192.168.100.0/30
   - **Remote Network** : 10.3.10.0/24
   - **Shared Key** : Coller la clé fournie par Entreprise B
4. Sauvegardez et appliquez la configuration.

### **4.2 Configuration du Pare-feu sur pfSense (Entreprise A)**
1. Allez dans **Firewall > Rules > WAN**.
2. Ajoutez une règle permettant le trafic :
   - **Protocol** : UDP
   - **Source** : Any
   - **Destination** : WAN Address
   - **Port** : **1198**
3. Allez dans **Firewall > Rules > OpenVPN**.
4. Ajoutez une règle pour autoriser tout le trafic sur l'interface OpenVPN.

## **6. Configuration Active Directory pour la Réplication**
Si les serveurs Active Directory doivent répliquer via VPN :
- Assurez-vous que les **ports LDAP, Kerberos et RPC sont ouverts** entre les sites.
- Dans **Active Directory Sites and Services**, configurez **les sites et sous-réseaux** pour la réplication via VPN.
- Ajoutez des **Routes Statique** si nécessaire pour assurer la connectivité entre les serveurs AD.

## **7. Conclusion**
Avec cette configuration, les deux entreprises peuvent échanger des données de manière sécurisée via OpenVPN. Ce tunnel VPN permet d’assurer la continuité des services Active Directory et la communication sécurisée entre les deux réseaux.

# Sources : 
* https://two-oes.medium.com/how-to-setup-site-2-to-site-vpn-with-openvpn-3f50822f4190
* https://openvpn.net/as-docs/tutorials/tutorial--site-to-site-network.html
* https://openvpn.net/as-docs/site-to-site-routing.html
* https://www.smallnetbuilder.com/security/security-howto/how-to-set-up-a-site-to-site-vpn-with-openvpn/
