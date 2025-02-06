## 🚨 **Rapport de Troubleshooting**  
**📅 Date :** 05/02/2025  
**🖥️ Système concerné :** ServerTwo (VM pfSense)  

---

### 🔍 **1. Contexte et Description du Problème**  
- **📌 Résumé du problème :**  
  Le pfSense ne permettait pas à nos Proxmox et aux machines virtuelles d’accéder à Internet. De nombreuses corrections de configuration ont permis au pfSense d’accéder à Internet, mais pas aux VMs. Après avoir constaté des problèmes d’adressage, nous avons tenté de refaire la configuration réseau, mais sans succès.  
- **⏳ Date et heure d’apparition :**  
  05/02/2025 à 15h30  
- **⚠️ Impact :**  
  Les nœuds de notre cluster Proxmox n'ont pas accès à Internet.  
- **📡 Symptômes observés :**  
  Impossible de télécharger une nouvelle image à installer sur les machines et aucune connectivité pour les VMs.  

---

### 🛠️ **2. Analyse et Diagnostic**  
- **🔬 Étapes de diagnostic effectuées :**  
  Ping entre chaque machine pour vérifier la connectivité et utilisation des outils de diagnostic de pfSense.  
- **📌 Cause racine identifiée :**  
  La cause exacte n’a pas pu être identifiée. Cependant, l’un des problèmes empêchant la connectivité des VMs était l’activation d’un firewall sur le Linux Bridge. Une fois celui-ci désactivé, nous avons pu exécuter un ping vers Google depuis une VM.  

---

### ✅ **3. Actions Correctives et Résolution**  
- **📊 Résultats des tests post-correction :**  
  Le problème a été interrompu par un autre problème plus profond rencontré lors du troubleshooting suivant (la machine a été supprimée en raison de ce [troubleshooting](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/TroubleShooting-Permission-Proxmox)).  
- **⏱️ Temps de résolution :**  
  4 heures  

---

### 🏁 **4. Conclusion**  
- **📌 Résumé des causes et de la résolution :**  
  La cause probable était une configuration incomplète ou invalide.  
