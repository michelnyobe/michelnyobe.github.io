---
title: "Le modèle d'administration en tiers (Tiering) dans Active Directory"
date: 2026-12-09T08:00:00+01:00
draft: true
tags: ["Active Directory", "tiering", "blue team", "hardening", "privilèges", "sécurité"]
categories: ["Active Directory"]
summary: "Comprendre le modèle d'administration en tiers : séparer les niveaux 0, 1 et 2 pour empêcher le vol d'identifiants privilégiés et limiter les déplacements latéraux vers le domaine."
showToc: true
tocOpen: true
---

## Introduction

Dans la majorité des compromissions Active Directory, l'attaquant ne casse pas Kerberos : il récupère simplement les identifiants d'un administrateur qui s'est connecté sur une machine insuffisamment protégée. Un poste utilisateur infecté, un administrateur du domaine qui s'y est connecté « pour dépanner », un dump de la mémoire de LSASS, et le domaine entier tombe.

Le **modèle d'administration en tiers** (Tiering, ou *Enterprise Access Model* dans sa version moderne) répond à ce problème : il organise les comptes et les systèmes en niveaux de confiance et interdit aux identifiants d'un niveau élevé d'être exposés sur un niveau inférieur. Cet article présente le modèle, comment le mettre en place avec les outils natifs de Windows, comment détecter les violations et quelles bonnes pratiques adopter.

## Concepts clés

### Les trois tiers

- **Tier 0** : tout ce qui contrôle directement l'identité de l'entreprise. Contrôleurs de domaine, comptes et groupes à privilèges (Domain Admins, Enterprise Admins, Schema Admins, Administrators), serveurs AD CS (PKI), AD FS, Entra Connect, et les systèmes de sécurité qui administrent ces éléments.
- **Tier 1** : les serveurs applicatifs et d'infrastructure (bases de données, serveurs de fichiers, serveurs d'applications métier) et leurs administrateurs.
- **Tier 2** : les postes de travail, les périphériques et les utilisateurs standards, ainsi que le support de niveau 1 qui les administre.

### La règle fondamentale : pas de descente d'identifiants

Un compte d'un tier donné ne doit **jamais** ouvrir de session sur un système d'un tier inférieur. Un Domain Admin qui se connecte sur un poste du Tier 2 laisse ses secrets (hachage NT, ticket Kerberos) en mémoire, là où un attaquant peut les extraire. C'est exactement ce que visent des attaques comme Pass-the-Hash ou Pass-the-Ticket.

À l'inverse, un compte de Tier 2 peut être contrôlé par un attaquant sans conséquence sur le Tier 0, tant que la séparation est respectée. Le contrôle, lui, ne doit pas non plus remonter : un compte du Tier 1 ne doit pas pouvoir modifier un objet du Tier 0 (par exemple via des ACL ou des GPO liées au mauvais endroit).

### Stations d'administration dédiées (PAW)

Les administrateurs travaillent depuis des **Privileged Access Workstations** : des postes durcis, sans navigation web ni messagerie, utilisés uniquement pour l'administration. Idéalement, on prévoit une PAW par tier.

## Mise en pratique

### 1. Structurer l'annuaire en unités d'organisation

Une structure d'UO simple facilite l'application des restrictions :

```
OU=Admin
 ├─ OU=Tier0
 │   ├─ OU=Accounts
 │   ├─ OU=Groups
 │   └─ OU=Devices
 ├─ OU=Tier1
 │   ├─ OU=Accounts
 │   ├─ OU=Groups
 │   └─ OU=Servers
 └─ OU=Tier2
     ├─ OU=Accounts
     ├─ OU=Groups
     └─ OU=Devices
```

Chaque administrateur dispose de comptes distincts par tier (par exemple `jdupont`, `jdupont-t1`, `jdupont-t0`), le compte quotidien n'ayant aucun privilège.

### 2. Interdire les ouvertures de session croisées par GPO

Sur les machines d'un tier, on refuse l'ouverture de session aux comptes des tiers supérieurs via les droits utilisateur (`Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment`) :

- *Deny log on locally*
- *Deny log on through Remote Desktop Services*
- *Deny access to this computer from the network*
- *Deny log on as a batch job*
- *Deny log on as a service*

Exemple : la GPO liée à l'UO des postes du Tier 2 refuse ces droits au groupe `T0-Admins` et au groupe `T1-Admins`. La GPO du Tier 1 les refuse à `T0-Admins`.

### 3. Protéger les comptes sensibles

Plusieurs mécanismes natifs complètent le tiering :

- Le groupe **Protected Users**, qui empêche notamment l'usage de NTLM, de la délégation et la mise en cache des identifiants pour ses membres.
- L'option **« Le compte est sensible et ne peut pas être délégué »** sur les comptes d'administration.
- Les **silos de stratégie d'authentification** (*Authentication Policy Silos*), qui restreignent les machines depuis lesquelles un compte peut obtenir un TGT.

Pour ajouter un compte à Protected Users :

```powershell
Add-ADGroupMember -Identity "Protected Users" -Members "jdupont-t0"
```

Pour créer une stratégie d'authentification limitant le TGT d'un compte à une durée courte :

```powershell
New-ADAuthenticationPolicy -Name "T0-Policy" -UserTGTLifetimeMins 240 -Enforce
```

### 4. Auditer les membres des groupes privilégiés

Une vérification régulière évite la dérive des privilèges :

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive |
  Select-Object Name, SamAccountName, objectClass
```

Il faut aussi repérer les comptes avec `AdminCount=1`, souvent des anciens administrateurs dont les droits n'ont pas été nettoyés :

```powershell
Get-ADUser -LDAPFilter "(adminCount=1)" -Properties adminCount, LastLogonDate |
  Select-Object SamAccountName, LastLogonDate
```

## Détection

Le tiering n'a de valeur que si les violations sont visibles. Quelques événements Windows à surveiller :

- **4624** (ouverture de session réussie) : corréler le compte et la machine. Une connexion d'un compte `T0` sur un serveur du Tier 1 ou un poste du Tier 2 est une violation du modèle, ou le signe d'un attaquant.
- **4625** : échecs de connexion, qui révèlent les tentatives bloquées par les GPO de refus de session.
- **4672** (privilèges spéciaux attribués à une nouvelle session) : permet de repérer les sessions à hauts privilèges là où elles ne devraient pas exister.
- **4728 / 4732 / 4756** : ajout d'un membre à un groupe de sécurité (global, local, universel), notamment pour les groupes du Tier 0.
- **4768 / 4769** : demandes de TGT et de tickets de service, utiles pour repérer des usages anormaux.

Ces journaux doivent être centralisés dans un SIEM, avec des règles dédiées : « compte du groupe Tier 0 authentifié hors des machines du Tier 0 ». Des outils d'audit comme BloodHound (côté équipe défensive aussi) permettent de cartographier les chemins d'attaque qui contournent le tiering : sessions d'administrateurs sur des machines de niveau inférieur, ACL dangereuses, délégations.

## Défense et bonnes pratiques

1. **Commencer par le Tier 0** : c'est là que le gain en sécurité est le plus grand. Inventoriez précisément ce qui en fait partie (y compris la PKI et les serveurs de synchronisation Entra), car un composant oublié devient la porte d'entrée.
2. **Un compte par rôle** : aucun compte privilégié ne doit servir à lire ses e-mails ou à naviguer sur Internet.
3. **Utiliser des PAW** et bloquer l'accès Internet depuis les systèmes du Tier 0.
4. **Gérer les mots de passe d'administration locale** avec Windows LAPS afin d'éviter qu'un même mot de passe administrateur local serve à rebondir de machine en machine.
5. **Utiliser des comptes de service gérés** (gMSA) plutôt que des comptes à mot de passe statique, et ne jamais exécuter un service du Tier 1 avec un compte du Tier 0.
6. **Surveiller les ACL et les GPO** appliquées au Tier 0 : un droit de modification accordé à un tier inférieur annule toute la séparation.
7. **Tester régulièrement** : un audit de type Purple Team ou une analyse BloodHound permet de vérifier que le modèle tient dans la pratique et pas seulement sur le papier.
8. **Évoluer vers l'Enterprise Access Model** : Microsoft recommande aujourd'hui une approche plus large qui couvre aussi le plan de contrôle cloud, l'accès privilégié et les accès applicatifs, le tiering classique en étant une brique.

Le tiering est contraignant à déployer : il faut accepter une certaine lourdeur d'administration (plusieurs comptes, plusieurs postes). Cette contrainte est précisément ce qui empêche un attaquant de transformer la compromission d'un simple poste en compromission du domaine.

## Références

- Microsoft Learn : Enterprise access model — https://learn.microsoft.com/security/privileged-access-workstations/privileged-access-access-model
- Microsoft Learn : Securing privileged access — https://learn.microsoft.com/security/privileged-access-workstations/overview
- Microsoft Learn : Protected Users Security Group — https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/protected-users-security-group
- Microsoft Learn : Authentication Policies and Authentication Policy Silos — https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/authentication-policies-and-authentication-policy-silos
- Microsoft Learn : Best Practices for Securing Active Directory — https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory
