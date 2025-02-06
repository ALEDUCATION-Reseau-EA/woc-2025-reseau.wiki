

## 🚨 **Rapport de Troubleshooting**  
**📅 Date :** 05/02/2025  
**🖥️ Système concerné :** ServerTwo  

---

### 🔍 **1. Contexte et Description du Problème**  
- **📌 Résumé du problème :**  
  Lors de la tentative de reconfiguration du réseau dans ce [troubleshooting](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Debug-PfSense), nous n’avons pas pu accéder aux fichiers. Lors d’un essai de modification des permissions (en étant root), la machine nous a renvoyé une erreur indiquant que nous n’avions pas les permissions nécessaires.  
  **Problème :** root est le seul utilisateur présent sur la machine.  
- **⏳ Date et heure d’apparition :**  
  05/02/2025 à 17h45  
- **⚠️ Impact :**  
  - Impossible de configurer pfSense.  
  - Impossible de modifier les paramètres réseau de Proxmox.  

---

### 🛠️ **2. Analyse et Diagnostic**  
- **🔬 Étapes de diagnostic effectuées :**  
  1️⃣ **Tentative de modification des permissions d’un fichier**  
  - ❌ Résultat : Non autorisé  
  2️⃣ **Tentative de redonner les droits root à l’utilisateur root**  
  - ❌ Résultat : Refusé  

- **📌 Cause racine identifiée :**  
  L’utilisateur root n’avait plus les permissions root, empêchant toute modification nécessitant des privilèges administratifs.  

---

### ✅ **3. Actions Correctives et Résolution**  
- **🔧 Correctifs appliqués :**  
  - Nous avons réinitialisé Proxmox, car nous n’avions plus d’accès root.  
- **📊 Résultats des tests post-correction :**  
  - 🔄 Les accès aux paramètres réseau ont été rétablis.  
- **⏱️ Temps de résolution :**  
  - ⏳ Environ 4 heures  

---

### 🏁 **4. Conclusion**  
- **📌 Résumé des causes et de la résolution :**  
  - Le compte root n’avait plus ses permissions administratives.  
  - La seule solution a été une réinstallation complète de Proxmox.  
- **📚 Apprentissage clé :**  
  - ⚠️ Un utilisateur root peut perdre ses droits root, ce qui peut bloquer complètement le système.  

