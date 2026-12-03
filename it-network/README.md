# Infrastructure réseau IT

[Retour à l'accueil](../README.md)

Le cœur IT repose sur SW-CORE-IT-01 et SW-CORE-IT-02. Leur interconnexion utilise EtherChannel (Po1) et LACP. Les passerelles virtuelles HSRP se terminent par .1.

| VLAN | Fonction |
|---:|---|
| 10 | IT-ADMIN |
| 20 | IT-SERVEURS |
| 30 | IT-VOIP |
| 40 | IT-WIFI |
| 50 | IT-INVITES |
| 60 | IT-MANAGEMENT |
| 999 | VLAN natif |

## Choix techniques

La séparation des usages réduit les domaines de diffusion. Les trunks transportent uniquement les VLAN nécessaires ; STP protège la topologie de niveau 2 contre les boucles. Une ACL limite les accès du réseau invité. Le routage inter-VLAN doit respecter les besoins métier.

## Vérification

Contrôler les VLAN, les trunks, les adjacences HSRP et les accès autorisés ou interdits avec les commandes IOS disponibles dans le simulateur.
