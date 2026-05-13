# 📌 1. Présentation du Workflow
Notre Workflow se présente sous la forme d'un tableau Kaban. Voici les différentes colonnes du tableau ainsi que leurs définitions : 
- Backlog : US ou TT brut
- Ready : US ou TT en attente d'assignation
- In Progress : US ou TT assignées à une personne 
- In review : US ou TT en attente d'une review
- Done : US ou TT qui a été vérifiée et finie

<img width="1917" height="857" alt="image" src="https://github.com/user-attachments/assets/1ebf5586-4604-499c-be07-aaeb2a94f722" />  

# 📌 2. Description des Users Story et Tâches Techniques
### 🔨 Création d'une US ou d'une TT : 
- Titre de la US ou TT
- Description rapide et efficace
- Label d'information

<img width="1264" alt="Capture d’écran 2025-02-03 à 13 56 07" src="https://github.com/user-attachments/assets/42a21259-5333-42e9-b6e8-f4fdf0cfc9dc" />

### Une fois que l'US ou la TT est finie : 
- Review en duo rapide

# 📌 3. Gestion des branches 
La structure de nos branches se présente comme ceci : 
- Branche main > Branche dev > Branches individuelles  

<img width="432" height="627" alt="image" src="https://github.com/user-attachments/assets/554dc2a0-2339-4283-95f2-3ed616c569c1" />


### 🔴 Règles de bases : 
- Pas de modification de la branche main.
- Pas de modification de la branche develop. Il faut donc faire une pull request et ne pas oublier la correction des conflits. 
- Les branches individuelles ou en groupes doivent partir de la branche develop via une pull request. Il ne faut donc pas merge ou push directement pour éviter les conflits de versions et permettre la vérification par quelqu'un d'autre. 

