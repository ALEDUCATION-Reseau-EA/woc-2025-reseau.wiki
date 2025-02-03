# Présentation du Workflow
Notre Workflow se présente sous la forme d'un tableau Kaban. Voici les différentes colonnes du tableau ainsi que leurs définitions : 
- Backlog : 
- Ready : US ou TT en attente d'assignation
- In Progress : US ou TT assignées à une personne 
- In review : US ou TT en attente d'une review
- Done : US ou TT qui a été vérifiée et finie

# Description des Users Story et Tâches Techniques
- Titre de la US ou TT
- Description : En tant que ..., je veux ..., afin de ...
- Collaborateurs impliqués 
- Assignation de reviewers

# Gestion des branches 
Règles de bases : 
- Pas de modification de la branche main.
- Pas de modification de la branche develop. Il faut donc faire une pull request et ne pas oublier la correction des conflits. 
- Les branches individuelles ou en groupes doivent partir de la branche develop via une pull request. Il ne faut donc pas merge ou push directement pour éviter les conflits de versions et permettre la vérification par quelqu'un d'autre. 

# Ajout des Tâches ne nécessitant pas de code 
- L'ajout se fait directement depuis le backlog 
- Edit des différentes propriétés en restant cohérent

# Organisation des Issues liées à du code
Pour la création des Issues : 
- Description de l'issue via le template déjà prédéfini 
- Bien faire attention de correctement assigner les différents paramètres (label, type, project, assignation, éventuellement milestone) en restant cohérent. 
- Une fois l'issue créée, bien faire attention de la mettre dans la colonne correspondante avec une priorité cohérente et l'organisation correspondante. 


# Utilisation des Pull Requests 
- Titre clair permettant d'identifier simplement la fonctionnalité ou le bug 
- Description complète avec référence à l'issue correspondante
- Assignation d'un Reviewer pour la validation
