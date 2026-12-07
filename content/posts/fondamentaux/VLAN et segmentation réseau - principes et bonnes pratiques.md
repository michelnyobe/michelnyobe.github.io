---
title: "VLAN et segmentation réseau : principes et bonnes pratiques"
date: 2026-12-07T08:00:00+01:00
draft: true
tags: ["vlan", "segmentation", "réseaux", "switching", "défense"]
categories: ["Fondamentaux"]
summary: "Comprendre les VLAN, le trunking 802.1Q et la segmentation réseau, avec les attaques classiques et les bonnes pratiques de configuration."
showToc: true
tocOpen: true
---

## Introduction

Dans un réseau « plat », tous les équipements partagent le même domaine de diffusion (broadcast). Un poste compromis peut alors scanner et attaquer directement les serveurs, les imprimantes ou les caméras. La **segmentation réseau** consiste à découper l'infrastructure en zones isolées pour limiter la surface d'attaque et freiner les mouvements latéraux. Les **VLAN** (Virtual LAN) en sont la brique de base au niveau de la couche 2.

## Concepts clés

### Qu'est-ce qu'un VLAN ?

Un VLAN est un domaine de diffusion logique créé sur un ou plusieurs commutateurs. Deux machines de VLAN différents ne peuvent pas communiquer directement en couche 2, même si elles sont branchées sur le même switch. Pour qu'elles se parlent, le trafic doit passer par un équipement de couche 3 (routeur ou switch L3), où l'on peut appliquer des règles de filtrage.

Avantages :

- réduction de la taille des domaines de broadcast ;
- isolation des flux (utilisateurs, serveurs, invités, management) ;
- application de politiques de sécurité par zone ;
- flexibilité : le regroupement logique ne dépend pas de l'emplacement physique.

### Ports access et ports trunk

- **Port access** : appartient à un seul VLAN, le trafic circule sans étiquette (untagged). C'est le mode des postes de travail.
- **Port trunk** : transporte plusieurs VLAN entre deux commutateurs ou vers un routeur/pare-feu. Chaque trame est étiquetée selon la norme **IEEE 802.1Q**, qui ajoute un tag de 4 octets contenant l'identifiant du VLAN (VID, de 1 à 4094).
- **VLAN natif** : sur un trunk, VLAN dont les trames circulent sans tag. C'est une source classique de mauvaises configurations.

### Routage inter-VLAN

Deux approches courantes :

1. **Router-on-a-stick** : un routeur ou pare-feu avec des sous-interfaces, une par VLAN, sur un lien trunk.
2. **Switch de niveau 3** : des interfaces virtuelles (SVI) sur le commutateur assurent le routage.

C'est à ce point de passage qu'on place les ACL ou les règles du pare-feu.

### Exemple de découpage

| VLAN | Usage | Sous-réseau |
|------|-------|-------------|
| 10 | Utilisateurs | 10.10.10.0/24 |
| 20 | Serveurs | 10.10.20.0/24 |
| 30 | Invités (Wi-Fi) | 10.10.30.0/24 |
| 40 | IoT / caméras / imprimantes | 10.10.40.0/24 |
| 99 | Management des équipements | 10.10.99.0/24 |

## Mise en pratique

### Configuration sur un switch Cisco IOS

Création des VLAN :

```
Switch(config)# vlan 10
Switch(config-vlan)# name UTILISATEURS
Switch(config-vlan)# vlan 20
Switch(config-vlan)# name SERVEURS
```

Port access pour un poste :

```
Switch(config)# interface GigabitEthernet0/5
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

Port trunk vers un autre switch, en limitant les VLAN autorisés :

```
Switch(config)# interface GigabitEthernet0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,99
```

Vérification :

```
Switch# show vlan brief
Switch# show interfaces trunk
```

### Configuration sous Linux

Avec `iproute2`, on crée une interface VLAN au-dessus d'une interface physique :

```bash
ip link add link eth0 name eth0.10 type vlan id 10
ip addr add 10.10.10.5/24 dev eth0.10
ip link set eth0.10 up
```

Pour contrôler l'étiquetage dans un lab, `tcpdump -e -i eth0 vlan` affiche les en-têtes de trames avec leur tag 802.1Q.

### Filtrer entre les VLAN

Créer des VLAN ne suffit pas : sans filtrage au niveau du routage, tout reste joignable. Appliquez une logique de **refus par défaut** : par exemple, le VLAN invités n'accède qu'à Internet, le VLAN utilisateurs n'accède qu'aux ports nécessaires des serveurs, et seul le VLAN d'administration peut joindre les interfaces de management.

## Attaques classiques sur les VLAN

- **Switch spoofing** : si le port accepte la négociation dynamique de trunk (DTP chez Cisco), un attaquant peut se faire passer pour un switch et obtenir un trunk donnant accès à tous les VLAN.
- **Double tagging** : l'attaquant envoie une trame avec deux tags 802.1Q. Si son VLAN correspond au VLAN natif du trunk, le premier tag est retiré par le premier switch et la trame est livrée dans un autre VLAN. L'attaque est unidirectionnelle mais efficace pour injecter du trafic.
- **Attaques de couche 2 dans le VLAN** : ARP spoofing, saturation de la table CAM (MAC flooding), serveur DHCP pirate. La segmentation ne protège pas contre ce qui se passe à l'intérieur d'un même VLAN.
- **Contournement via le routage** : règles inter-VLAN trop permissives (any-any) qui annulent l'intérêt du découpage.

## Détection

- Surveiller les journaux des commutateurs : changements d'état des ports, passage en mode trunk inattendu, violations de sécurité de port.
- Alerter sur les nouvelles adresses MAC apparaissant sur un port ou sur un nombre anormal de MAC (signe de MAC flooding).
- Journaliser les refus du pare-feu entre VLAN : un flux bloqué répété indique souvent un scan ou une tentative de mouvement latéral.
- Utiliser un IDS réseau (Suricata, Zeek) sur les points de passage entre zones.
- Auditer régulièrement la configuration : `show interfaces trunk`, ports en mode dynamique, VLAN inutilisés.

## Défense et bonnes pratiques

1. **Désactiver la négociation dynamique** : forcer `switchport mode access` sur les ports utilisateurs et `switchport nonegotiate` sur les trunks.
2. **Changer le VLAN natif** pour un VLAN inutilisé et dédié, et ne jamais y placer d'équipements. Éviter d'utiliser le VLAN 1 pour quoi que ce soit.
3. **Restreindre les VLAN autorisés** sur chaque trunk (`switchport trunk allowed vlan`).
4. **Éteindre les ports inutilisés** et les placer dans un VLAN « poubelle » sans routage.
5. **Port security** : limiter le nombre d'adresses MAC par port.
6. **DHCP snooping et Dynamic ARP Inspection** pour contrer les serveurs DHCP pirates et l'ARP spoofing.
7. **Isoler le management** dans un VLAN dédié, accessible uniquement depuis des postes d'administration, avec SSH plutôt que Telnet.
8. **Filtrer entre VLAN** avec un pare-feu ou des ACL en refus par défaut, et documenter chaque ouverture.
9. **Séparer les actifs à risque** : IoT, invités et serveurs exposés dans des zones distinctes (DMZ).
10. **Compléter par l'authentification 802.1X** pour affecter dynamiquement le VLAN selon l'identité de l'équipement ou de l'utilisateur.
11. **Documenter et auditer** : plan d'adressage, matrice de flux, revue périodique des règles.

Pour aller plus loin que les VLAN, la **microsegmentation** et les approches Zero Trust appliquent des règles par charge de travail plutôt que par zone réseau.

## Références

- IEEE 802.1Q, norme sur les réseaux locaux virtuels : https://www.ieee802.org/1/pages/802.1Q.html
- Documentation Cisco sur la configuration des VLAN (Catalyst) : https://www.cisco.com/c/en/us/support/index.html
- NIST SP 800-41 Rev. 1, *Guidelines on Firewalls and Firewall Policy* : https://csrc.nist.gov/pubs/sp/800/41/r1/final
- Page man `ip-link` (iproute2) : https://man7.org/linux/man-pages/man8/ip-link.8.html
