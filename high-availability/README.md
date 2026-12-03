# Haute disponibilité

[Retour à l'accueil](../README.md)

## Mécanismes

| Mécanisme | Rôle |
|---|---|
| LACP | Agrégation des liens physiques et tolérance à la perte d'un membre |
| STP | Prévention des boucles Ethernet |
| HSRP | Redondance de la passerelle IP |

Sur le cœur OT, la répartition cible des rôles actifs privilégie SW-CORE-OT-01 pour les VLAN 110, 120, 150 et 160, et SW-CORE-OT-02 pour les VLAN 130, 140 et 170. Cette répartition est déduite des priorités du premier cœur ; elle reste à confirmer par les sorties IOS finales.

## Commandes de contrôle

```text
show etherchannel summary
show interfaces trunk
show spanning-tree
show standby brief
```

La validation doit inclure la perte d'un lien agrégé, la perte d'un cœur et le rétablissement du service. La redondance logique ne garantit pas à elle seule une disponibilité de bout en bout.
