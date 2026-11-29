---
title: "Microsoft Sentinel : premiers pas avec le SIEM cloud d'Azure"
date: 2026-11-29T08:00:00+01:00
draft: true
tags: ["Microsoft Sentinel", "SIEM", "Azure", "KQL", "SOC", "Blue Team"]
categories: ["SOC"]
summary: "Découvrez Microsoft Sentinel, le SIEM/SOAR cloud d'Azure : architecture, connecteurs, requêtes KQL, règles d'analyse et bonnes pratiques de déploiement."
showToc: true
tocOpen: true
---

## Introduction

Un SIEM (Security Information and Event Management) centralise les journaux de l'ensemble du système d'information, les corrèle et génère des alertes exploitables par les analystes d'un SOC. **Microsoft Sentinel** est la solution SIEM et SOAR native du cloud Azure : pas de serveur à installer, une capacité qui s'adapte au volume de données et une intégration naturelle avec Microsoft Entra ID, Microsoft 365 ou Microsoft Defender.

Dans cet article, nous voyons l'architecture de Sentinel, comment l'activer, y connecter des sources, écrire des requêtes KQL, créer des règles de détection et automatiser la réponse.

## Concepts clés

### Un service posé sur Log Analytics

Sentinel s'active **sur un espace de travail Log Analytics**. Les données y sont stockées dans des tables (par exemple `SecurityEvent`, `SigninLogs`, `AzureActivity`, `Syslog`) et interrogées avec le langage **KQL** (Kusto Query Language). Le coût dépend principalement du volume de données ingérées et de leur durée de rétention.

### Les composants principaux

- **Data connectors** : ingèrent les journaux (Microsoft Entra ID, Microsoft 365, Azure Activity, Windows Security Events, Syslog/CEF, etc.).
- **Analytics rules** : règles qui exécutent des requêtes planifiées ou s'appuient sur des alertes d'autres produits pour créer des alertes puis des **incidents**.
- **Incidents** : regroupement d'alertes et d'entités (comptes, hôtes, adresses IP) à investiguer.
- **Hunting** : requêtes proactives pour rechercher des menaces non détectées.
- **Workbooks** : tableaux de bord de visualisation.
- **Automation et playbooks** : règles d'automatisation et workflows basés sur Azure Logic Apps (SOAR).
- **Content hub** : catalogue de solutions prêtes à l'emploi (connecteurs, règles, workbooks).
- **Watchlists** : listes de référence (comptes VIP, plages IP internes) utilisables dans les requêtes.

## Mise en pratique

### 1. Prérequis

- Un abonnement Azure et un espace de travail Log Analytics (idéalement dédié à la sécurité).
- Des droits adaptés : le rôle **Microsoft Sentinel Contributor** pour travailler sur le contenu, **Microsoft Sentinel Responder** pour gérer les incidents, **Microsoft Sentinel Reader** pour la lecture seule.

### 2. Activer Sentinel

Dans le portail Azure, recherchez *Microsoft Sentinel*, cliquez sur **Créer**, puis sélectionnez l'espace de travail Log Analytics à utiliser.

### 3. Connecter les premières sources

Dans **Configuration > Data connectors** (ou via le Content hub), installez la solution correspondante puis ouvrez la page du connecteur. Un bon point de départ :

1. **Microsoft Entra ID** : journaux de connexion (`SigninLogs`) et d'audit (`AuditLogs`).
2. **Azure Activity** : opérations du plan de contrôle Azure (`AzureActivity`).
3. **Windows Security Events** via l'agent Azure Monitor : événements de sécurité des serveurs (`SecurityEvent`).

Vérifiez ensuite que les données arrivent dans l'espace de travail, dans **Logs** :

```kusto
SigninLogs
| where TimeGenerated > ago(1h)
| summarize count() by ResultType
```

### 4. Premières requêtes KQL

Échecs de connexion répétés par utilisateur et par adresse IP (piste de *password spraying* ou de force brute) :

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize Echecs = count(), Comptes = dcount(UserPrincipalName) by IPAddress
| where Echecs > 20
| order by Echecs desc
```

Échecs de connexion Windows (événement 4625) sur les serveurs :

```kusto
SecurityEvent
| where TimeGenerated > ago(1h)
| where EventID == 4625
| summarize Tentatives = count() by TargetAccount, IpAddress, Computer
| order by Tentatives desc
```

### 5. Créer une règle d'analyse planifiée

Dans **Configuration > Analytics > Create > Scheduled query rule** :

1. Donnez un nom et une sévérité à la règle, et associez-la à des tactiques MITRE ATT&CK (par exemple *Credential Access*).
2. Collez la requête KQL de détection.
3. Configurez le **mappage d'entités** (compte, hôte, IP) pour enrichir l'investigation.
4. Définissez la fréquence d'exécution et la période de recherche.
5. Définissez le seuil de déclenchement et le regroupement des alertes en incidents.

Exemple de requête pour une règle de force brute suivie d'un succès :

```kusto
let echecs = SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType != "0"
| summarize NbEchecs = count() by UserPrincipalName, IPAddress
| where NbEchecs > 10;
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == "0"
| join kind=inner echecs on UserPrincipalName, IPAddress
| project TimeGenerated, UserPrincipalName, IPAddress, NbEchecs
```

### 6. Automatiser la réponse

Les **règles d'automatisation** permettent d'attribuer un incident, de changer sa sévérité ou de lancer un **playbook**. Un playbook est un workflow Logic Apps : notification Teams ou e-mail, ouverture d'un ticket, blocage d'un compte, etc. Commencez par des actions de notification et d'enrichissement avant d'automatiser des actions de remédiation.

## Détection et investigation

- **Page Incidents** : triez par sévérité, examinez les alertes, les entités liées et la chronologie.
- **Investigation graph** : visualise les relations entre entités pour comprendre l'étendue d'une attaque.
- **Hunting** : lancez les requêtes proposées ou écrivez les vôtres, puis transformez les résultats pertinents en règles d'analyse.
- **UEBA** : l'analyse du comportement des utilisateurs et des entités aide à repérer les activités anormales.
- **Mapping MITRE ATT&CK** : mesurez votre couverture de détection et identifiez les tactiques sans règle.

## Défense et bonnes pratiques

- **Maîtrisez les coûts** : n'ingérez que les journaux utiles, surveillez le volume par table et adaptez la rétention.
- **Appliquez le moindre privilège** avec les rôles Sentinel et segmentez les accès à l'espace de travail.
- **Partez du contenu existant** (Content hub) puis ajustez les règles pour réduire les faux positifs.
- **Versionnez vos règles** : exportez-les en modèles ARM ou utilisez l'intégration avec un dépôt Git (Repositories) pour une approche *detection as code*.
- **Documentez les procédures de réponse** et reliez-les aux playbooks.
- **Testez vos détections** régulièrement en simulant des techniques d'attaque dans un environnement de test.
- **Surveillez la santé** des connecteurs et des règles pour éviter les angles morts.
- **Protégez les comptes d'administration** de Sentinel avec MFA et accès conditionnel.

## Références

- Documentation Microsoft Sentinel : <https://learn.microsoft.com/azure/sentinel/>
- Langage KQL : <https://learn.microsoft.com/azure/data-explorer/kusto/query/>
- Azure Logic Apps : <https://learn.microsoft.com/azure/logic-apps/>
- MITRE ATT&CK : <https://attack.mitre.org/>
