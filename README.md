# Industrial Network Architecture — IT/OT

> Projet personnel de conception et de simulation d'une infrastructure réseau industrielle avec Cisco Packet Tracer.

## Présentation

Ce projet explore la conception d'un réseau d'usine associant informatique d'entreprise (IT) et technologies opérationnelles (OT). Il vise à mettre en pratique la segmentation, la disponibilité des infrastructures, le routage et la maîtrise des communications entre zones industrielles.

Le site simulé comprend dix bâtiments. L'architecture repose sur des cœurs de réseau IT et OT distincts, des réseaux d'accès et une DMZ industrielle dans l'architecture cible.

## Architecture cible

```mermaid
flowchart TD
  IT[Entreprise — réseau IT] --> FW1[Filtrage IT]
  FW1 --> DMZ[DMZ industrielle]
  DMZ --> FW2[Filtrage OT]
  FW2 --> OT[Supervision et réseau OT]
  OT --> PLC[Automates et HMI]
  PLC --> P[Capteurs et actionneurs]
```

## Technologies et compétences mobilisées

| Domaine | Technologies et principes |
|---|---|
| Commutation | VLAN, trunks 802.1Q, STP, EtherChannel / LACP |
| Disponibilité | HSRP, redondance des cœurs de réseau |
| Routage | Routage inter-VLAN, adressage IPv4 |
| Services | DHCP, DNS, NTP, Syslog, HTTP |
| Sécurité | ACL, séparation IT/OT, DMZ industrielle |
| Industrie | Modèle de Purdue, PLC, HMI, capteurs, actionneurs |
| Documentation | HLD, LLD, matrices de flux, tests |

## Documentation du projet

| Section | Contenu |
|---|---|
| [Architecture](architecture/) | Organisation physique et logique, modèle de Purdue |
| [Réseau IT](it-network/) | VLAN et cœur de réseau entreprise |
| [Réseau OT](ot-network/) | Adressage et infrastructure industrielle |
| [Processus industriels](industrial-process/) | Chaîne de contrôle et supervision |
| [Cybersécurité](cybersecurity/) | Zones, conduits et politique de filtrage |
| [Haute disponibilité](high-availability/) | LACP, STP, HSRP |
| [Services réseau](network-services/) | Services d'infrastructure |
| [Validation](validation/) | Protocole de recette technique |

## Périmètre et limites

Cette réalisation est un laboratoire pédagogique, et non une infrastructure de production ni une démonstration de conformité IEC 62443. Packet Tracer ne reproduit pas toutes les contraintes de temps réel, de sûreté ou de protocoles industriels. Les fonctions décrites comme cibles doivent être distinguées des fonctions effectivement testées dans le simulateur.

## Auteur

[YGregCls](https://github.com/YGregCls) — Projet personnel orienté architecture réseau et cybersécurité industrielle.
