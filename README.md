# GitHub ETL Analytics

> État du dépôt : initialisation, aucune implémentation versionnée.

Ce dépôt porte le nom d'un projet d'ETL et d'analyse de données GitHub, mais il
ne contient actuellement aucun pipeline, script, schéma, tableau de bord ou jeu
de données. Le seul autre fichier présent est un `.gitignore` générique pour
Python.

## Contenu actuel

```text
.
├── .gitignore
└── README.md
```

## Ce qui n'est pas encore disponible

- code d'extraction depuis GitHub ;
- transformation ou modèle de données ;
- destination de chargement ;
- configuration et variables d'environnement ;
- dépendances et commande d'installation ;
- exemples d'exécution ;
- tests automatisés et intégration continue ;
- captures ou résultats d'analyse ;
- licence.

## Avant de pouvoir utiliser le projet

Une première version fonctionnelle devra au minimum préciser :

1. la source des données et le mode d'authentification ;
2. les entités extraites, par exemple dépôts, commits, issues ou pull requests ;
3. les règles de transformation ;
4. le stockage cible et son schéma ;
5. une commande reproductible pour exécuter le pipeline ;
6. la gestion sécurisée des secrets au moyen de variables d'environnement ;
7. les tests et les limites de taux de l'API GitHub.

Aucune commande d'installation ou d'exécution n'est fournie ici, car elle ne
peut pas être confirmée à partir du contenu actuel du dépôt.
