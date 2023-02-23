# Amélioration du projet
Carine Vinagre - Février 2023 -

## 1 - Amélioration du projet

Des améliorations ont été apportées au projet initial.

### Une tâche doit être rattaché à un utilisateur :

Lors de la création d'une tâche, la tâche n’est rattachée à un utilisateur.

J’ai modifié l'entité Task pour introduire une nouvelle relation ManyToOne entre les
tâches et les utilisateurs. 


Pour réaliser cette relation, il a fallu modifier l'entité Task pour
introduire cette nouvelle relation. 

De cette manière, chaque tâche est reliée à un
utilisateur.

Les tâches déjà créés sont, elles, rattachées à un utilisateur anonyme qui existe en
base de données.



###  Ajouter et éditer un utilisateur : choix d'un rôle admin / user


Dans le projet initial, il n'y avait pas de gestion des rôles entre les utilisateurs sur le
projet.

Pour y remédier, nous avons implémenté deux rôles ROLE_ADMIN et ROLE_USER pour gérer les utilisateurs de l'application.

A la création d'un nouvel utilisateur, seuls les admins pourront choisir ou changer
entre le rôle administrateur et le rôle utilisateur.

Pour rappel, seulement les administrateurs peuvent avoir accès à l'administration
des utilisateurs.

Des vérifications sont appliquées dans le code pour lier l'utilisateur anonyme avec les
tâches qui n'ont pas d'utilisateur.

La modification d'une tâche, il n'est pas possible de changer l'utilisateur

# 2- Nouvelles fonctionnalités
Pour améliorer l'application existante, j’ai mis en place de nouvelles fonctionnalités.

### Gestion des autorisations par rapport aux rôles
J’ai restreint l'accès à la gestion des utilisateurs seulement aux utilisateurs ayant le
rôle administrateur.

J’ai aussi permis la suppression des tâches seulement par les utilisateurs qui les ont
créées.

Un utilisateur ne pourra supprimer une tâche qu'il n'a pas créée , il n’aura
pas de bouton supprimer. 

Les modifications ont été réalisées côté backend mais
aussi côté frontend avec la suppression du bouton supprimer sur les tâches non
concernées.

Enfin, j’ai mis en place le système de voter Symfony pour pouvoir me permettre de
gérer et de contrôler plus facilement les droits d'accès des utilisateurs à certaines
pages de l'application (suppression des tâches).

### Implémentation de tests automatisés

J’ai implémenté les tests automatisés (unitaires et fonctionnels) nous permettant
d'assurer que l'application fonctionne correctement.

J’ai utilisé PHPUnit pour effectuer les tests unitaires et fonctionnels.

Le rapport decouverture du code m’ indique que le taux de couverture est supérieur à 85%.
 
J’ai testé principalement les entités et les controllers, où sont situées en général toutes
les fonctionnalités critiques de l'application.

Enfin, j’ai mis en place des fixtures pour générer des données "neuves" pour
l'application avant de lancer les tests.


### Amélioration du code

En passant aux versions plus récentes de Symfony et de PHP, le code et la
performance s'est amélioré. 

Vous pouvez le constater sur les audits de performances
réalisés , surtout au niveau des résultats sur Codacy

Grâce à la montée de version, on a pu utiliser l'autowiring permis par Symfony et qui permet une injection des bundles simplifié et performante.

Enfin, dans l'optique d'améliorer un peu plus l'application, nous avons aussi rajouté une documentation au niveau du code en suivant les réglementations 

### Design

J’ai modifié légèrement le design de l'application pour améliorer l'expérience utilisateur.

### Formulaires

Dans le fichier twig.yaml, nous avons configuré un form_theme qui nous permet d'utiliser la librairie bootstrap pour générer le style des formulaires.

