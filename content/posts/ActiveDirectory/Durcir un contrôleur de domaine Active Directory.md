---
title: "Durcir un contrôleur de domaine Active Directory"
date: 2026-12-08T08:00:00+01:00
draft: true
tags: ["Active Directory", "hardening", "blue team", "Windows Server", "sécurité"]
categories: ["Active Directory"]
summary: "Les bonnes pratiques pour réduire la surface d'attaque d'un contrôleur de domaine : installation minimale, protocoles, comptes, journalisation et surveillance."
showToc: true
tocOpen: true
---

## Introduction

Un contrôleur de domaine (DC) détient la base `NTDS.dit`, c'est-à-dire les secrets de tous les comptes du domaine, dont `krbtgt`. Compromettre un DC, c'est compromettre toute la forêt. C'est pourquoi un DC doit être traité comme un actif de niveau 0 : le moins de logiciels possible, le moins d'accès possible, et une surveillance renforcée.

Dans cet article, nous verrons comment réduire la surface d'attaque d'un DC, quelles attaques classiques ce durcissement contrecarre, comment détecter les abus et quelles bonnes pratiques adopter.

## Concepts clés

- **Surface d'attaque minimale** : un DC ne fait que de l'AD DS, du DNS et éventuellement du DHCP. Pas de navigation web, pas de messagerie, pas de serveur d'impression, pas d'outils tiers inutiles.
- **Protocoles hérités** : NTLMv1, LM, SMBv1 et la signature LDAP désactivée facilitent le relais (NTLM relay) et le craquage de hachages.
- **Administration segmentée** : les comptes à privilèges ne se connectent que sur les DC, depuis des stations dédiées (PAW).
- **Journalisation et supervision** : sans traces, on ne détecte ni DCSync, ni Kerberoasting, ni Golden Ticket.
- **Sauvegarde et restauration** : un DC compromis doit pouvoir être reconstruit rapidement.

## Mise en pratique

### 1. Installation minimale

Privilégiez Windows Server en mode Server Core : moins de composants, donc moins de correctifs et moins de vulnérabilités. Installez uniquement les rôles nécessaires et appliquez les mises à jour de sécurité régulièrement.

Pour vérifier les rôles installés :

```powershell
Get-WindowsFeature | Where-Object Installed
```

### 2. Désactiver SMBv1

```powershell
Get-SmbServerConfiguration | Select EnableSMB1Protocol
Set-SmbServerConfiguration -EnableSMB1Protocol $false
```

### 3. Exiger la signature SMB et LDAP

Ces paramètres se déploient par GPO (`Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options`) :

- `Microsoft network server: Digitally sign communications (always)` : activé
- `Domain controller: LDAP server signing requirements` : `Require signing`
- `Domain controller: LDAP server channel binding token requirements` : à activer après validation en mode audit

Ces mesures empêchent une grande partie des attaques de relais NTLM vers SMB et LDAP.

### 4. Restreindre NTLM

Commencez par l'audit avant de bloquer, afin de ne pas casser des applications. Dans les mêmes options de sécurité :

- `Network security: LAN Manager authentication level` : `Send NTLMv2 response only. Refuse LM & NTLM`
- `Network security: Restrict NTLM: Audit Incoming NTLM Traffic` puis, une fois les usages identifiés, des restrictions plus strictes.

### 5. Protéger les comptes à privilèges

- Placez les administrateurs dans le groupe **Protected Users** : pas de NTLM, pas de délégation, pas de chiffrement RC4/DES pour Kerberos, durée de vie des TGT réduite.
- Cochez « Le compte est sensible et ne peut pas être délégué » pour les comptes d'administration.
- Utilisez des comptes d'administration distincts des comptes de travail quotidiens.

```powershell
Add-ADGroupMember -Identity "Protected Users" -Members "adm.dupont"
```

### 6. Limiter les ouvertures de session

Via GPO, appliquez les droits utilisateur `Deny log on locally` et `Deny access to this computer from the network` pour les comptes de niveaux inférieurs sur les DC. Seuls les administrateurs de niveau 0 doivent s'y connecter.

### 7. Pare-feu et exposition réseau

- Autorisez uniquement les flux nécessaires (Kerberos 88, LDAP/LDAPS 389/636, DNS 53, SMB 445, RPC, etc.) depuis les segments concernés.
- Bloquez l'accès Internet sortant depuis les DC.
- Désactivez le service Spouleur d'impression sur les DC afin de limiter les attaques par coercition d'authentification :

```powershell
Stop-Service -Name Spooler
Set-Service -Name Spooler -StartupType Disabled
```

### 8. Mots de passe et comptes

- Réinitialisez deux fois le mot de passe du compte `krbtgt` (avec un délai entre les deux) après un incident ou périodiquement.
- Utilisez **LAPS** (Windows LAPS) pour les comptes administrateurs locaux des serveurs membres et stations.
- Remplacez les comptes de service par des **gMSA** lorsque c'est possible, ce qui limite l'efficacité du Kerberoasting.
- Appliquez une politique de mots de passe longue ; les mots de passe de comptes de service doivent être très longs et aléatoires.

### 9. Protection contre le vol d'identifiants

- Activez **Credential Guard** là où il est supporté.
- Activez la protection LSA (`RunAsPPL`) pour protéger le processus `lsass.exe`.
- Évitez d'installer des agents ou outils qui chargent du code dans LSASS sans nécessité.

## Détection

La stratégie d'audit avancée doit être déployée sur tous les DC. Quelques événements Windows à surveiller :

| Événement | Intérêt |
|---|---|
| 4624 / 4625 | Ouvertures de session réussies et échouées (type de session, source) |
| 4672 | Attribution de privilèges spéciaux à une session |
| 4768 / 4769 | Demandes de TGT et de ticket de service (Kerberoasting, chiffrement RC4 inhabituel) |
| 4662 | Accès à un objet AD : DCSync si les droits de réplication sont utilisés par un compte non DC |
| 4728 / 4732 / 4756 | Ajouts aux groupes privilégiés |
| 5136 | Modification d'un objet d'annuaire |
| 4740 | Verrouillage de compte |

Pour activer l'audit des services d'annuaire :

```cmd
auditpol /set /subcategory:"Directory Service Changes" /success:enable
auditpol /set /subcategory:"Directory Service Access" /success:enable
```

Centralisez les journaux dans un SIEM, en dehors des DC, pour qu'un attaquant ne puisse pas les effacer. Surveillez aussi :

- la création de comptes ou de groupes à privilèges ;
- les modifications de GPO appliquées aux DC ;
- les connexions RDP vers les DC depuis des machines non autorisées ;
- l'installation de nouveaux services ou tâches planifiées sur les DC.

Côté audit, des outils comme PingCastle ou BloodHound (pour les chemins d'attaque) permettent de repérer régulièrement les écarts de configuration.

## Défense et bonnes pratiques

1. **Modèle d'administration en tiers** : séparez les comptes et stations de niveau 0 (DC, PKI, comptes admin du domaine) des niveaux inférieurs.
2. **Stations d'administration dédiées (PAW)** pour toute action sur les DC.
3. **Correctifs rapides** : les vulnérabilités touchant les DC sont activement exploitées ; testez et déployez vite.
4. **Sécurité physique et virtualisation** : si les DC sont virtualisés, protégez l'hyperviseur et ses disques comme les DC eux-mêmes ; les administrateurs de la virtualisation sont de facto des administrateurs du domaine.
5. **Sauvegardes** : sauvegardez régulièrement l'état système, conservez des copies hors ligne et testez la restauration d'une forêt.
6. **Réduire les groupes privilégiés** : vérifiez périodiquement les membres de `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `Administrators`, `Backup Operators`, `Account Operators`.
7. **Auditer régulièrement** : ACL sur l'objet domaine, délégations, relations d'approbation, modèles de certificats AD CS.
8. **Plan de réponse à incident** : prévoyez la procédure de reconstruction de l'AD et de rotation de `krbtgt`.

## Références

- Microsoft, « Best Practices for Securing Active Directory » : https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory
- Microsoft, « Appendix B : Privileged Accounts and Groups in Active Directory » : https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/appendix-b--privileged-accounts-and-groups-in-active-directory
- Microsoft, « Protected Users security group » : https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/protected-users-security-group
- Microsoft, « Windows LAPS overview » : https://learn.microsoft.com/windows-server/identity/laps/laps-overview
- Microsoft, « Advanced security audit policy settings » : https://learn.microsoft.com/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings
