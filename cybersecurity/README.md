# Cybersécurité IT/OT

[Retour à l'accueil](../README.md)

## Politique cible

La conception s'appuie sur la séparation des zones de confiance, une DMZ industrielle et une politique de moindre privilège. Les échanges entre IT et OT doivent être justifiés, filtrés et documentés. Les concepts de zones et conduits sont inspirés de l'IEC 62443, sans revendication de conformité.

| Source | Destination | Politique cible |
|---|---|---|
| Invités | Réseaux internes | Refus |
| IT utilisateurs | Automates OT | Refus par défaut |
| IT autorisé | Services DMZ | Autorisation selon besoin |
| DMZ | Services OT | Flux explicitement approuvés |
| Administration autorisée | Équipements réseau | Gestion restreinte |

Cette matrice exprime une intention de conception et non un export de règles actives. Les ports, adresses et exceptions doivent être documentés à partir des configurations réelles.
