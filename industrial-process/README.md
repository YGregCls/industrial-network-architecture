# Processus industriels

[Retour à l'accueil](../README.md)

## Chaîne fonctionnelle cible

```mermaid
flowchart LR
  S[Capteur] --> C[Automate PLC]
  C --> A[Actionneur]
  C <--> H[HMI]
  C <--> V[Supervision]
  A --> P[Processus physique]
  P --> S
```

Les capteurs remontent des mesures ; l'automate exécute la logique de contrôle et commande les actionneurs. Les HMI offrent une interface d'exploitation. La supervision centralise les informations nécessaires au suivi du processus.

## Limites de simulation

La représentation est fonctionnelle. Elle ne démontre ni les performances déterministes d'un réseau réel, ni la sûreté d'une machine. Les équipements et protocoles effectivement utilisés doivent être recensés dans le fichier de simulation avant publication.
