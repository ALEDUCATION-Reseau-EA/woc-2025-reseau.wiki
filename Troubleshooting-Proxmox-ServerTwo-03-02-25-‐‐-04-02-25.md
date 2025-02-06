Voici la version avec moins d'emojis superflus :  

# **🛠️ Rapport de Troubleshooting**  
**📅 Date :** [03/02/2025] → [04/02/2025]  
**🖥️ Système concerné :** [ServerTwo]  

---  

## **1️⃣ Contexte et Description du Problème**  
- **Résumé du problème :**  
  Problème **identique** au [[Troubleshooting ServerOne](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Troubleshooting-Proxmox-ServerOne-03-02-25-%E2%80%90%E2%80%90--04-02-25)](https://github.com/ALEDUCATION-Reseau-EA/woc-2025-reseau/wiki/Troubleshooting-Proxmox-ServerOne-03-02-25-%E2%80%90%E2%80%90--04-02-25).  
  Cependant, lors de la **configuration RAID**, **impossible** de la modifier.  
  - **Impossible de créer un nouvel array**  
  - **Aucun array existant**  
  - **Les 5 disques sont bien détectés**, mais **impossible de les configurer**  

- **Date et heure d’apparition :**  
  **Le 03/02/2025 vers 17h**  

- **Impact :**  
  - **1 serveur sur 4 bloqué**  
  - **Nouveau retard sur les tâches de déploiement Proxmox**  

- **Symptômes observés :**  
  - **Absence des options de configuration** dans le menu de gestion RAID  

---  

## **2️⃣ Analyse et Diagnostic**  
- **Étapes de diagnostic effectuées :**  
  1️⃣ **Recherche de tutoriels et démonstrations sur YouTube**  
     - **Résultat :** Interface identique, mais sans les boutons permettant la configuration.  

  2️⃣ **Réinitialisation des paramètres par défaut**  
     - **Résultat :** Aucun changement, **les paramètres restent indisponibles**.  

  3️⃣ **Réinitialisation des disques du serveur**  
     - **Hypothèse :** Cela pourrait débloquer le problème.  
     - **Résultat :** **Le lendemain matin**, le processus était **toujours à 15-16%**.  
     - **Conclusion :** **Inutile, aucune amélioration**.  

  4️⃣ **Tentative de connexion à l’interface iLO** avec l’aide de **M. Schalkwijk**  
     - **Objectif :** Gérer les paramètres en CLI  
     - **Résultat :** **Échec total, machine inaccessible** sans raison apparente.  

- **Outils utilisés :**  
  - **CLI**  

- **Cause racine identifiée :**  
  - **Défaillance de la carte RAID**  
  - **Solution finale :** **Changement du serveur**, car la **carte RAID est HS**  
  - **Le serveur est destiné à être récupéré pour pièces**  

---  

## **3️⃣ Actions Correctives et Résolution**  
- **Correctifs appliqués :**  
  - **Remplacement du serveur**  

- **Résultats des tests post-correction :**  
  - **Installation automatique fonctionnelle**  
  - **Paramètres RAID disponibles immédiatement** avec **les mêmes disques installés**  

- **Temps de résolution :**  
  - **2 heures**  

---  

## **4️⃣ Prévention et Améliorations**  
- **Mesures préventives mises en place :**  
  - **Aucun test supplémentaire possible** pour identifier ce problème en amont.  

- **Recommandations :**  
  - **Vérifier tout le matériel indépendamment** avant l’utilisation d’une machine.  
  - **Faire des tests approfondis sur les cartes RAID** avant installation.  

---  

## **5️⃣ Conclusion**  
- **Résumé des causes et de la résolution :**  
  - **Problème de configuration RAID causé par une carte RAID défectueuse**  
  - **Remplacement du serveur → problème résolu**  

- **Apprentissage clé :**  
  - Une **carte RAID défectueuse** peut **renvoyer une configuration RAID** même si elle **ne fonctionne plus correctement**.