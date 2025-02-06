## **Rapport de Troubleshooting**  
**Date :** [03/02/2025] → [04/02/2025]  
**Système concerné :** [ServerThree]  

---

### **1. Contexte et Description du Problème**  
- **Résumé du problème :**  

Lundi matin, nous avons tenté d'installer Proxmox sur nos quatre serveurs mais l’installation ne s’est pas déroulée comme prévu et nous avons rencontré de nombreux problèmes. Nous avons réussi à installer Proxmox correctement sur seulement un des serveurs. Sur le serverThree, un message d'erreur indiquait que l’écran pourrait être à l’origine du problème.

- **Date et heure d’apparition :**  
  Nous avons rencontré ce problème vers 14 h, c'était de un des derniers serveurs à configurer.

- **Impact :**  
  Ce problème nous a fort impacté car on a au total perdu une journée entière à configurer des serveurs qui étais impossible à configurer. Nous avons bloqué tous le reste du travail qui devait être fais car sans un proxmox correctement configurer nous ne pouvions rien faire d'autre sur l'infrastructure.

Ce problème nous a fort impactés, nous avons perdu une journée entière à tenter de configurer des serveurs qui étaient impossible à configurer. Cela a bloqué l’ensemble du travail prévu, car sans un Proxmox fonctionnel, nous ne pouvions rien faire sur l’infrastructure.

- **Symptômes observés :**  
  Sur le serverThree on a réussi a faire toutes les étapes de l'installation du Proxmox mais dès que l'installation étais fini, Proxmox ne se lancait pas et un message d'erreur apparaissait sur l'écran : 

Sur le serverThree, on a réussi à faire toutes les étapes de l'installation de Proxmox sans rencontrer de problème. Cependant, une fois l’installation terminée, Proxmox ne se lançait pas et un message d’erreur s’affichait à l’écran :

![image](https://github.com/user-attachments/assets/690f7844-e2e9-4b93-8705-a347e77d9f05)
![image](https://github.com/user-attachments/assets/430b9632-0087-4587-816f-3c523dbb16e7)

Ce message indique que l’écran pourrait être la source du problème.

---

### **2. Analyse et Diagnostic**  
- **Étapes de diagnostic effectuées :**  
  Nous avons installé Proxmox sur le serverThree et nous avons branché le serverThree sur 4 écrans différent afin d'en trouvé un qui étais compatible. On a également tenté de réinstaller Proxmox sur le serveurThree plusieurs fois mais le même problème apparaissais sur tous les écran qu'on a testé. Nous avons étalement tenté de branché l'écran sur un port VGA différent du serveur.

- **Hypothèses testées :**  
  **Hypothèse 1 :** Nous avons d'abord pensé que l'écran utilisé était incompatible, ce qui nous a poussés à tester le serveur avec plusieurs autres écrans. Tous les écrans affichaient le même message d'erreur, nous avons donc écarté cette hypothèse.

**Hypothèse 2 :** Nous avons ensuite pensé que le problème pourrait venir du port VGA, nous avons donc utilisé un autre port VGA qui se trouve sur le serverThree. Le message d'erreur était toujours présent, nous avons donc écarté cette hypothèse.

Nous avons ensuite pensé que le problème pouvait venir du port VGA. Nous avons donc testé un autre port VGA du serveurThree, mais le message d'erreur s'affichait toujours à l'écran, ce qui nous a amenés à écarter cette hypothèse.


- **Cause racine identifiée :**  
  D'après monsieur Schalkwijk, le serveur étais cassé et on a donc reçu un nouveaux serveur pour le remplacer.

D'après Monsieur Schalkwijk, le serveur était cassé, nous avons donc reçu un nouveau serveur pour le remplacer.

---

### **3. Conclusion**  
- **Résumé des causes et de la résolution :**  

Le problème était dû à un serveur défectueux et irréparable. La seule solution a été de le remplacer par un autre serveur.


