# 📌 1. Présentation du Workflow
Notre Workflow se présente sous la forme d'un tableau Kaban. Voici les différentes colonnes du tableau ainsi que leurs définitions : 
- Backlog : US ou TT brut
- Ready : US ou TT en attente d'assignation
- In Progress : US ou TT assignées à une personne 
- In review : US ou TT en attente d'une review
- Done : US ou TT qui a été vérifiée et finie

<img width="1426" alt="Capture d’écran 2025-02-03 à 13 43 11" src="https://github.com/user-attachments/assets/2d8a6be5-a08c-4f40-97e1-4167f1a90dbf" />

# 📌 2. Description des Users Story et Tâches Techniques
### 🔨 Création d'une US ou d'une TT : 
- Titre de la US ou TT
- Description : En tant que ..., je veux ..., afin de ...
- Collaborateurs impliqués 

<img width="1264" alt="Capture d’écran 2025-02-03 à 13 56 07" src="https://github.com/user-attachments/assets/42a21259-5333-42e9-b6e8-f4fdf0cfc9dc" />

### Une fois que l'US ou la TT est finie : 
- Assignation d'un ou plusieurs reviewers impliqués dans le même domaine 

# 📌 3. Gestion des branches 
La structure de nos branches se présente comme ceci : 
- Branche main > Branche develop > Branches individuelles
=> Mettre un screen pour que ça soit plus propre 

### 🔴 Règles de bases : 
- Pas de modification de la branche main.
- Pas de modification de la branche develop. Il faut donc faire une pull request et ne pas oublier la correction des conflits. 
- Les branches individuelles ou en groupes doivent partir de la branche develop via une pull request. Il ne faut donc pas merge ou push directement pour éviter les conflits de versions et permettre la vérification par quelqu'un d'autre. 

# 📌 4. Ajout des Tâches ne nécessitant pas de code 
- L'ajout se fait directement depuis le backlog 
- Edit des différentes propriétés en restant cohérent

# 📌 5. Organisation des Issues liées à du code
### 🔨 Pour la création des Issues : 
- Description de l'issue via le template déjà prédéfini 

<img width="789" alt="Capture d’écran 2025-02-03 à 14 06 10" src="https://github.com/user-attachments/assets/42f280a9-041d-43ca-82d3-ba3456301d89" />

- Bien faire attention de correctement assigner les différents paramètres (label, type, project, assignation, éventuellement milestone) en restant cohérent. 

<img width="792" alt="Capture d’écran 2025-02-03 à 14 07 16" src="https://github.com/user-attachments/assets/29034fe0-58bf-4012-b4dc-6390ae10862d" />

- Une fois l'issue créée, bien faire attention de la mettre dans la colonne correspondante avec une priorité cohérente et l'organisation correspondante.
 
<img width="1259" alt="Capture d’écran 2025-02-03 à 14 11 02" src="https://github.com/user-attachments/assets/08488663-a705-4104-ba6c-f047c0496024" />


# 📌 6. Utilisation des Pull Requests 
- Titre clair permettant d'identifier simplement la fonctionnalité ou le bug 
- Description complète avec référence à l'issue correspondante
- Assignation d'un Reviewer pour la validation
