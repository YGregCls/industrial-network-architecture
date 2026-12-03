# Architecture globale

[Retour à l'accueil](../README.md)

## Principes de conception

Le site industriel simulé comporte dix bâtiments. Les infrastructures IT et OT sont organisées autour de cœurs distincts. La conception privilégie la séparation des domaines de confiance et la continuité des communications locales.

| Niveau Purdue (repère) | Fonction cible |
|---|---|
| 4–5 | SI d'entreprise, utilisateurs, ERP éventuel |
| 3.5 | DMZ industrielle et échanges intermédiaires |
| 3 | Exploitation et services OT |
| 2 | Supervision et contrôle de zone |
| 1 | Automates et contrôle de base |
| 0 | Processus physique |

Le modèle de Purdue sert de grille de lecture fonctionnelle ; il ne constitue pas à lui seul une politique de sécurité. Les niveaux ne correspondent pas nécessairement à un VLAN unique.

## Livrables associés

HLD, LLD, cartographies physique et logique, plan d'adressage, matrice des flux. Ajouter les schémas issus de la simulation après vérification.
