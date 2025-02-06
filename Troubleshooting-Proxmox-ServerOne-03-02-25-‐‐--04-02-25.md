## **Rapport de Troubleshooting**  
**Date :** [03/02/2025] → [04/02/2025]  
**Système concerné :** [ServerOne]  

---

### **1. Contexte et Description du Problème**  
- **Résumé du problème :**  
De la matinée à la fin de la journée, nous avons essayé d'installer Proxmox de manière basique sur les machines. Nous avons créé des clés USB bootables et tenté de démarrer la machine dessus. Cependant, bien que nous ayons pu procéder à l'installation, il nous était impossible de démarrer sur notre nouveau disque fraîchement installé. La machine nous indiquait qu'aucun disque n'était disponible.  

- **Date et heure d’apparition :**  
En début d'après-midi, vers 13h30. ServerOne étant la deuxième installation de machine, il a fallu trouver et aller chercher du matériel supplémentaire, comme des clés USB, des adaptateurs Ethernet, des multiprises et des câbles Ethernet (facultatif).  

- **Impact :**  
L'impact a été assez important par la suite, entraînant un retard d'une journée. Au final, toutes les autres tâches intégrées à Proxmox ont pris du retard. Le problème a bloqué tout autre déploiement.  

- **Symptômes observés :**  
Le problème n'est apparu que sur **Site2**. L'installation a, pour eux, fonctionné, et ce, même si nous avions suivi la même approche.  
**Captures d'écran représentant les symptômes :**  
![TroubleShootingServerOne1](https://github.com/user-attachments/assets/8445e71a-0551-4623-98c1-bb9ffbbd1b7f)  
![TroubleShootingServerOne2](https://github.com/user-attachments/assets/fa89dc7d-d622-48e5-abe7-9b1261995b9b)  

---

### **2. Analyse et Diagnostic**  
- **Étapes de diagnostic effectuées :**  
  - **Étape 1 :** Récupération des logs au démarrage afin de déterminer le problème.  
    - **Résultat :** Problème de disque non détecté.  
  - **Étape 2 :** Test d'installation d'une VM sur une machine virtuelle pour vérifier le bon fonctionnement de l'USB bootable.  
    - **Résultat :** Fonctionnement parfait.  

- **Outils utilisés :**  
  - **Ventoy** : Pour la création de clés USB bootables.  
  - **VMWare** : Pour tester les clés USB bootables.  

- **Hypothèses testées :**  
  - **Hypothèse 1 :**  
    Nous avons pensé que l'installation de la clé USB bootable posait problème. Nous avons donc tenté une installation à trois reprises. Lors de la dernière tentative, nous avons effectué une installation sur une machine virtuelle avec VMware, et celle-ci a fonctionné. Cette hypothèse a donc été écartée.  

- **Cause racine identifiée :**  
  La cause racine a été identifiée lors de la réunion survenue à 16h avec **M. Schalkwijk**, dont l'objectif initial était de valider notre topologie réseau.  
  Lors de cette réunion, il a brièvement mentionné une **carte RAID**, une interface que nous ne connaissions qu'en théorie. Un membre du groupe a alors approfondi l'analyse et a découvert le problème : **la carte RAID n'était pas correctement configurée**, ce qui rendait impossible tout démarrage sur celle-ci.  

---

### **3. Actions Correctives et Résolution**  
- **Correctifs appliqués :**  
  - Création d'un disque logique RAID et configuration de celui-ci en tant que disque bootable.  

- **Résultats des tests post-correction :**  
  - L'installation de Proxmox a fonctionné comme souhaité.  
  - Après la fin de l'installation depuis la clé USB bootable, un simple redémarrage du serveur a suffi pour que **ServerOne** démarre sur l'interface en CLI de Proxmox.  

- **Temps de résolution :**  
  - **1h30**  

---

### **4. Prévention et Améliorations**  
- **Mesures préventives mises en place :**  
  - Analyse de la configuration de la carte RAID avant toute future installation.  

- **Recommandations :**  
  - Lire et analyser la documentation de tout matériel inconnu par le groupe afin d'anticiper les problèmes liés à une méconnaissance des nouvelles technologies.  

---

### **5. Conclusion**  
- **Résumé des causes et de la résolution :**  
  - **Cause :** Disque RAID non configuré.  
  - **Solution :** Configuration de la carte RAID et définition du disque logique en tant que disque bootable.  

- **Apprentissage clé :**  
  - Configuration de la carte RAID avant toute installation.  

---

### **Annexes** (si nécessaire)  
- **Captures d’écran de la configuration RAID :**  

- **Références aux tickets/incidents :**  
  - **Kanban :** [[GitHub Kanban ALEDUCATION](https://github.com/orgs/ALEDUCATION-Reseau-EA/projects/2/views/1?pane=issue&itemId=96776068)](https://github.com/orgs/ALEDUCATION-Reseau-EA/projects/2/views/1?pane=issue&itemId=96776068)  

