# Infrastructure réseau OT

[Retour à l'accueil](../README.md)

Le réseau industriel possède deux cœurs distincts : SW-CORE-OT-01 et SW-CORE-OT-02. Le plan logique sépare sept sous-réseaux OT.

| VLAN | Sous-réseau | VIP HSRP |
|---:|---|---|
| 110 | 10.60.10.0/24 | 10.60.10.1 |
| 120 | 10.60.20.0/24 | 10.60.20.1 |
| 130 | 10.60.30.0/24 | 10.60.30.1 |
| 140 | 10.60.40.0/24 | 10.60.40.1 |
| 150 | 10.60.50.0/24 | 10.60.50.1 |
| 160 | 10.60.60.0/24 | 10.60.60.1 |
| 170 | 10.60.70.0/24 | 10.60.70.1 |

## Organisation

Les réseaux d'accès raccordent les équipements industriels selon leur fonction et leur zone. Les affectations métier exactes des VLAN doivent être reprises du fichier Packet Tracer. La séparation en VLAN ne remplace pas un contrôle des flux.

La continuité locale de l'OT en cas de perte du réseau IT constitue un objectif de conception à vérifier par des essais.
