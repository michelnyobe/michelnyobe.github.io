---
title: "Détecter le Kerberoasting avec les journaux Windows"
date: 2026-12-10T08:00:00+01:00
draft: true
tags: ["Active Directory", "Kerberos", "détection", "blue team", "journaux Windows", "SOC"]
categories: ["Active Directory"]
summary: "Comment repérer une attaque Kerberoasting à partir des événements 4769 des contrôleurs de domaine : audit, indicateurs, requêtes de chasse et mesures de défense."
showToc: true
tocOpen: true
---

## Introduction

Le Kerberoasting consiste, pour un utilisateur authentifié du domaine, à demander des tickets de service (TGS) pour des comptes associés à un SPN, puis à tenter de casser hors ligne le mot de passe du compte de service. L'attaque est silencieuse côté réseau : elle n'utilise que des requêtes Kerberos parfaitement légitimes. La détection repose donc entièrement sur les journaux du contrôleur de domaine (DC).

Cet article se place du côté défenseur : quels événements activer, quels indicateurs rechercher, comment réduire les faux positifs et comment rendre l'attaque inutile. Si vous voulez comprendre la technique elle-même, reportez-vous à l'article sur le Kerberoasting dans ce même dossier.

## Concepts clés

- **Le KDC journalise sur le DC** : chaque demande de ticket de service génère l'événement **4769** sur le contrôleur de domaine qui a traité la requête. Il faut donc collecter les journaux **Security de tous les DC**.
- **Événement 4768** : demande de TGT (authentification initiale). Utile pour corréler l'activité d'un compte avant les demandes de TGS.
- **Type de chiffrement du ticket** (`Ticket Encryption Type`) : `0x17` correspond à RC4-HMAC, `0x11` et `0x12` à AES128 et AES256. Les outils d'attaque demandent très souvent du RC4, plus rapide à casser.
- **Service Name** : le compte ou SPN ciblé. Les demandes légitimes concernent surtout des services connus, et le service `krbtgt` ou les comptes machine (se terminant par `$`) sont du bruit normal.
- **Comportement anormal** : un même compte qui demande en quelques secondes des tickets pour de nombreux services distincts est le signal le plus fiable.

## Mise en pratique

### 1. Activer l'audit Kerberos

Sur les DC, la sous-catégorie « Kerberos Service Ticket Operations » doit être auditée en succès (et idéalement en échec). Vérification et activation en ligne de commande :

```powershell
auditpol /get /subcategory:"Kerberos Service Ticket Operations"
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
```

En production, déployez ce réglage par GPO sur l'unité d'organisation *Domain Controllers* (Configuration avancée de la stratégie d'audit, section *Ouverture de session de compte*), plutôt que machine par machine.

### 2. Lire les événements 4769

Pour inspecter localement les événements récents sur un DC :

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769} -MaxEvents 50 |
  ForEach-Object {
    $x = [xml]$_.ToXml()
    $d = @{}
    $x.Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    [pscustomobject]@{
      Heure   = $_.TimeCreated
      Compte  = $d['TargetUserName']
      Service = $d['ServiceName']
      Chiffre = $d['TicketEncryptionType']
      Client  = $d['IpAddress']
      Statut  = $d['Status']
    }
  }
```

Les champs à retenir : `TargetUserName` (qui demande), `ServiceName` (quel service), `TicketEncryptionType`, `IpAddress` (d'où) et `Status` (`0x0` = succès).

### 3. Filtrer les demandes suspectes

Une première règle simple : tickets RC4 réussis, pour un service qui n'est ni `krbtgt` ni un compte machine.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769} |
  ForEach-Object {
    $x = [xml]$_.ToXml(); $d = @{}
    $x.Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    if ($d['TicketEncryptionType'] -eq '0x17' -and
        $d['ServiceName'] -ne 'krbtgt' -and
        $d['ServiceName'] -notlike '*$' -and
        $d['Status'] -eq '0x0') {
      [pscustomobject]@{Heure=$_.TimeCreated; Compte=$d['TargetUserName']; Service=$d['ServiceName']; Client=$d['IpAddress']}
    }
  }
```

Dans un SIEM, la logique est la même, mais ajoutez un **seuil par compte et par fenêtre de temps**. Exemple de raisonnement (pseudo-requête) :

```
événement = 4769
ET TicketEncryptionType = 0x17
ET ServiceName ne se termine pas par "$" et != "krbtgt"
GROUPER PAR TargetUserName, IpAddress sur 5 minutes
ALERTE SI nombre de ServiceName distincts >= 5
```

Le seuil dépend de votre environnement : mesurez d'abord la ligne de base pendant quelques semaines.

### 4. Corréler avec le contexte

Une alerte est bien plus exploitable quand on la recoupe :

- la machine source (`IpAddress`) est-elle un poste habituel de cet utilisateur ?
- le compte a-t-il récemment généré des événements 4768 depuis un endroit inhabituel ?
- des requêtes LDAP d'énumération de SPN (`servicePrincipalName=*`) ont-elles précédé ? Cela suppose l'audit détaillé des requêtes LDAP ou une sonde dédiée, par exemple Microsoft Defender for Identity.

### 5. Poser un compte piège (honeypot)

Technique à fort signal et faible bruit : créer un compte de service **factice**, avec un SPN attractif, un mot de passe long et aléatoire, aucun privilège réel, et qui n'est utilisé par aucun service. Toute demande de ticket 4769 visant ce SPN est suspecte par définition, puisque personne n'a de raison légitime de le solliciter.

## Détection : récapitulatif des indicateurs

| Indicateur | Pourquoi c'est suspect |
|---|---|
| Rafale de 4769 pour des services différents depuis un même compte | Énumération puis demande massive de TGS |
| `TicketEncryptionType` = `0x17` alors que le domaine utilise AES | Rétrogradation du chiffrement pour faciliter le craquage |
| Demande de ticket pour un SPN de honeypot | Aucun usage légitime |
| Demandes depuis une machine inhabituelle pour le compte | Compte compromis ou outil lancé hors contexte |

Attention aux faux positifs : des applications anciennes, ou des comptes de service configurés avec RC4 uniquement, génèrent légitimement des tickets RC4. Documentez ces exceptions plutôt que de désactiver la règle.

## Défense et bonnes pratiques

1. **Mots de passe robustes pour les comptes de service** : 25 caractères aléatoires ou plus rendent le craquage hors ligne impraticable en pratique.
2. **Utiliser des gMSA** (Group Managed Service Accounts) partout où l'application le permet : le mot de passe est généré et renouvelé automatiquement par AD.
3. **Imposer AES** : activez AES pour les comptes de service (attribut `msDS-SupportedEncryptionTypes`) et restreignez RC4 via la stratégie « Network security: Configure encryption types allowed for Kerberos ». Testez avant déploiement : certaines applications historiques dépendent de RC4.
4. **Réduire les privilèges** : un compte de service ne doit jamais être membre de *Domain Admins*. Auditez régulièrement les comptes avec SPN et leurs appartenances.
5. **Supprimer les SPN inutiles** sur les comptes utilisateur, et les comptes de service orphelins.
6. **Centraliser les journaux des DC** dans un SIEM, avec une rétention suffisante, et surveiller aussi la collecte (un DC qui n'envoie plus de logs est un signal en soi).
7. **Tester vos détections** : en laboratoire ou lors d'un exercice purple team autorisé, déclenchez l'attaque sur un compte de test et vérifiez que l'alerte remonte.

## Références

- Documentation Microsoft, événement 4769 (*A Kerberos service ticket was requested*) : [learn.microsoft.com](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769)
- Documentation Microsoft, Group Managed Service Accounts : [learn.microsoft.com](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview)
- MITRE ATT&CK, T1558.003 *Steal or Forge Kerberos Tickets: Kerberoasting* : [attack.mitre.org](https://attack.mitre.org/techniques/T1558/003/)
