---
title: "Les journaux d'événements Windows essentiels pour un SOC"
date: 2026-11-30T08:00:00+01:00
draft: true
tags: ["SOC", "Windows", "Event Log", "Blue Team", "Détection"]
categories: ["SOC"]
summary: "Panorama des journaux Windows (Security, System, PowerShell, Sysmon) et des Event ID à surveiller en priorité pour détecter les attaques."
showToc: true
tocOpen: true
---

# Introduction

Dans un SOC, la majorité des détections sur les postes et serveurs Windows reposent sur les **journaux d'événements**. Ils enregistrent les connexions, les créations de processus, les modifications de comptes ou encore l'exécution de scripts. Bien collectés et bien compris, ils permettent de reconstituer le déroulé d'une attaque. Mal configurés, ils laissent l'analyste aveugle.

Cet article présente les journaux les plus utiles, les Event ID à connaître, la manière de les consulter et de les durcir.

# Concepts clés

## Les principaux canaux

Windows organise les événements en canaux, visibles dans l'**Observateur d'événements** (`eventvwr.msc`) :

- **Security** : authentification, gestion des comptes, accès aux objets, changements de stratégie d'audit. C'est le journal le plus important pour un SOC.
- **System** : installation de services, démarrage/arrêt, pilotes.
- **Application** : événements applicatifs.
- **Microsoft-Windows-PowerShell/Operational** : exécution de scripts PowerShell (Script Block Logging).
- **Microsoft-Windows-Sysmon/Operational** : événements détaillés si Sysmon est installé (processus, réseau, fichiers).
- **Microsoft-Windows-TaskScheduler/Operational**, **Windows PowerShell**, **WinRM**, **TerminalServices** : utiles selon les scénarios.

## Les Event ID à surveiller

**Authentification (journal Security)**

| Event ID | Signification | Intérêt |
|---|---|---|
| 4624 | Ouverture de session réussie | Vérifier le *Logon Type* (2 interactif, 3 réseau, 10 RDP) |
| 4625 | Échec d'ouverture de session | Force brute, password spraying |
| 4634 / 4647 | Fermeture de session | Durée de session |
| 4648 | Connexion avec identifiants explicites | Mouvement latéral, `runas` |
| 4672 | Privilèges spéciaux attribués | Connexion d'un compte administrateur |
| 4768 / 4769 | Demande de TGT / ticket de service Kerberos | Kerberoasting, AS-REP roasting |
| 4776 | Validation d'identifiants NTLM | Authentification NTLM suspecte |

**Gestion des comptes et groupes**

| Event ID | Signification |
|---|---|
| 4720 | Création d'un compte utilisateur |
| 4722 / 4725 | Activation / désactivation d'un compte |
| 4728 / 4732 / 4756 | Ajout à un groupe global / local / universel |
| 4738 | Modification d'un compte |
| 4740 | Verrouillage d'un compte |

**Persistance et exécution**

| Event ID | Signification |
|---|---|
| 4688 | Création de processus (avec ligne de commande si activée) |
| 4697 / 7045 | Installation d'un service (Security / System) |
| 4698 | Création d'une tâche planifiée |
| 4104 | Script Block Logging PowerShell |
| 1102 | Journal Security effacé |
| 104 | Journal System effacé |

L'Event ID **1102** est un signal fort : un attaquant qui efface les journaux cherche à masquer ses traces.

# Mise en pratique

## Activer l'audit utile

Par défaut, de nombreux événements ne sont pas générés. L'audit se configure via GPO : *Configuration de l'ordinateur > Paramètres Windows > Paramètres de sécurité > Configuration avancée de la stratégie d'audit*. On peut aussi inspecter l'état actuel avec `auditpol` :

```cmd
auditpol /get /category:*
```

Activer l'audit de la création de processus :

```cmd
auditpol /set /subcategory:"Process Creation" /success:enable
```

Pour inclure la ligne de commande dans l'événement 4688, activer la stratégie *Inclure la ligne de commande dans les événements de création de processus* (valeur de registre `ProcessCreationIncludeCmdLine_Enabled` sous `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit`).

## Activer la journalisation PowerShell

Via GPO (*Modèles d'administration > Composants Windows > Windows PowerShell*), activer **Activer la journalisation des blocs de script PowerShell**. Les événements 4104 apparaissent ensuite dans le canal PowerShell/Operational.

## Interroger les journaux en ligne de commande

Avec PowerShell, `Get-WinEvent` permet de filtrer efficacement :

```powershell
# 20 derniers échecs de connexion
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20

# Événements 4624 des dernières 24 heures
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddDays(-1)}
```

Avec l'utilitaire `wevtutil` :

```cmd
wevtutil qe Security /q:"*[System[(EventID=4720)]]" /c:5 /f:text
```

# Détection

Quelques cas d'usage classiques à transformer en règles SIEM :

- **Force brute / password spraying** : nombreux 4625 depuis une même source, ou un même mot de passe testé sur de nombreux comptes, suivi éventuellement d'un 4624.
- **Mouvement latéral** : 4624 de type 3 ou 10 depuis des postes inhabituels, combinés à 4648 et 4672.
- **Création de compte ou élévation** : 4720 suivi de 4732 (ajout au groupe Administrateurs).
- **Persistance** : 7045 ou 4697 (nouveau service), 4698 (tâche planifiée) avec un binaire situé dans un répertoire inhabituel.
- **Kerberoasting** : volume anormal de 4769 pour des comptes de service, avec un chiffrement faible (RC4).
- **Anti-forensique** : 1102 ou 104.
- **Exécution suspecte** : 4688 ou 4104 contenant des commandes encodées ou des outils de reconnaissance.

Ces journaux se complètent avec **Sysmon**, qui apporte des détails absents des journaux natifs (hachage des binaires, connexions réseau par processus).

# Défense et bonnes pratiques

1. **Centraliser** les journaux dans un SIEM (Windows Event Forwarding, agent Elastic/Splunk/Sentinel) pour qu'un attaquant ne puisse pas les supprimer localement.
2. **Augmenter la taille** des journaux : la taille par défaut du journal Security est faible et se renouvelle vite sur un contrôleur de domaine.
3. **Activer les sous-catégories d'audit pertinentes** plutôt que tout activer, pour limiter le bruit et le volume.
4. **Journaliser la ligne de commande** des processus et les blocs de script PowerShell.
5. **Superviser l'effacement des journaux** (1102, 104) avec une alerte immédiate.
6. **Synchroniser l'heure** (NTP) pour pouvoir corréler les événements entre machines.
7. **Prioriser les contrôleurs de domaine** et les serveurs sensibles dans la collecte.
8. **Tester régulièrement** les règles de détection en simulant des techniques, par exemple en les alignant sur le référentiel MITRE ATT&CK.

# Références

- Documentation Microsoft, Audit Policy Recommendations : https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations
- Documentation Microsoft, Advanced security auditing : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-auditing
- Documentation Microsoft, `Get-WinEvent` : https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent
- Documentation Microsoft, `wevtutil` : https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil
- MITRE ATT&CK : https://attack.mitre.org/
