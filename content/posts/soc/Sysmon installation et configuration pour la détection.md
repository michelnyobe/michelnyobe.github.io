---
title: "Sysmon : installation et configuration pour la détection"
date: 2026-12-01T08:00:00+01:00
draft: true
tags: ["Sysmon", "SOC", "Windows", "Détection", "Sysinternals", "Blue Team"]
categories: ["SOC"]
summary: "Installer Sysmon, écrire une configuration utile et exploiter ses événements pour détecter les comportements malveillants sur les postes Windows."
showToc: true
tocOpen: true
---

# Introduction

Les journaux natifs de Windows sont précieux, mais ils manquent de détails : pas de hachage des binaires, peu d'informations sur les connexions réseau par processus, une création de processus peu exploitable sans audit supplémentaire. **Sysmon** (*System Monitor*), un outil de la suite Sysinternals de Microsoft, comble ces lacunes. Il s'installe comme service et pilote, puis enregistre des événements détaillés dans le journal Windows, que l'on peut ensuite collecter dans un SIEM.

Cet article présente l'installation de Sysmon, la logique d'une configuration, les événements clés, et les bonnes pratiques de détection et de défense.

# Concepts clés

## Ce que Sysmon enregistre

Sysmon écrit dans le canal `Microsoft-Windows-Sysmon/Operational`. Les Event ID les plus utiles :

| Event ID | Description | Intérêt |
|---|---|---|
| 1 | Création de processus | Ligne de commande, processus parent, hachages |
| 3 | Connexion réseau | Quel processus contacte quelle IP/port |
| 7 | Chargement d'image (DLL) | DLL side-loading, injection |
| 8 | CreateRemoteThread | Injection de code |
| 10 | Accès à un processus | Accès à LSASS (vol d'identifiants) |
| 11 | Création de fichier | Dépôt de charges, persistance |
| 12 / 13 / 14 | Événements de registre | Clés de persistance (Run, services) |
| 22 | Requête DNS | Domaines contactés par un processus |
| 25 | Altération de processus | Process hollowing, herpaderping |

## Le rôle du fichier de configuration

Sans configuration, Sysmon journalise peu de choses et produit déjà beaucoup de bruit. Le fichier XML définit ce qu'il faut **inclure** (`include`) ou **exclure** (`exclude`) pour chaque type d'événement. Une bonne configuration est un compromis entre visibilité et volume de logs.

Deux configurations communautaires très utilisées servent de point de départ :

- **SwiftOnSecurity/sysmon-config** : une base commentée, orientée réduction du bruit.
- **Olaf Hartong/sysmon-modular** : une approche modulaire, avec correspondance aux techniques MITRE ATT&CK.

# Mise en pratique

## Installation

Téléchargez Sysmon depuis la page Sysinternals de Microsoft, puis, dans un terminal administrateur :

```powershell
# Installation avec un fichier de configuration
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Pour vérifier que le service tourne :

```powershell
Get-Service Sysmon64
```

## Mettre à jour ou consulter la configuration

```powershell
# Appliquer une nouvelle configuration sans réinstaller
.\Sysmon64.exe -c sysmonconfig.xml

# Afficher la configuration en cours
.\Sysmon64.exe -c

# Désinstaller
.\Sysmon64.exe -u
```

## Exemple de configuration minimale

```xml
<Sysmon schemaversion="4.90">
  <HashAlgorithms>sha256</HashAlgorithms>
  <EventFiltering>

    <!-- Journalise toute création de processus sauf le bruit connu -->
    <RuleGroup name="" groupRelation="or">
      <ProcessCreate onmatch="exclude">
        <Image condition="is">C:\Windows\System32\conhost.exe</Image>
      </ProcessCreate>
    </RuleGroup>

    <!-- Accès à LSASS -->
    <RuleGroup name="" groupRelation="or">
      <ProcessAccess onmatch="include">
        <TargetImage condition="is">C:\Windows\System32\lsass.exe</TargetImage>
      </ProcessAccess>
    </RuleGroup>

    <!-- Persistance via la clé Run -->
    <RuleGroup name="" groupRelation="or">
      <RegistryEvent onmatch="include">
        <TargetObject condition="contains">\CurrentVersion\Run</TargetObject>
      </RegistryEvent>
    </RuleGroup>

  </EventFiltering>
</Sysmon>
```

Adaptez la valeur de `schemaversion` à la version de Sysmon installée (la commande `Sysmon64.exe -s` affiche le schéma supporté).

## Consulter les événements

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 20 |
  Where-Object Id -eq 1 |
  Select-Object TimeCreated, Message
```

# Détection

Quelques cas d'usage concrets à partir des événements Sysmon :

- **Exécution suspecte** (ID 1) : `winword.exe` ou `excel.exe` qui lance `powershell.exe` ou `cmd.exe` est un indicateur classique de macro malveillante.
- **Vol d'identifiants** (ID 10) : un processus inattendu qui ouvre `lsass.exe` avec des droits de lecture mémoire.
- **Persistance** (ID 12/13, ID 11) : création de clés `Run` ou de fichiers dans les dossiers de démarrage.
- **Communications sortantes** (ID 3, ID 22) : un binaire système qui contacte Internet de façon inhabituelle, ou des requêtes DNS vers des domaines rares.
- **Injection** (ID 8) : `CreateRemoteThread` depuis un processus non légitime.

Les hachages (ID 1, ID 7, ID 11) permettent de rechercher un binaire connu sur des plateformes de réputation, ou de pivoter sur l'ensemble du parc pour retrouver le même fichier.

Ces événements gagnent à être transmis à un SIEM (Splunk, Elastic, Microsoft Sentinel) via un agent ou le Windows Event Forwarding, puis corrélés avec les règles de détection (par exemple au format Sigma).

# Défense et bonnes pratiques

- **Versionner la configuration** : stockez le XML dans un dépôt Git, relisez chaque modification et déployez-la de façon centralisée (GPO, outil de gestion de parc).
- **Partir d'une base éprouvée** puis l'adapter à votre environnement ; testez sur un groupe pilote avant la généralisation.
- **Maîtriser le volume** : surveillez la taille du journal Sysmon, augmentez-la si nécessaire et excluez le bruit légitime de façon ciblée, sans exclure par chemin large qu'un attaquant pourrait exploiter.
- **Protéger Sysmon** : restreignez les droits d'administration locaux, surveillez l'arrêt du service et les changements de configuration (événement ID 16, changement de configuration) ainsi que l'ID 4 (démarrage/arrêt de Sysmon).
- **Combiner avec les journaux natifs** : activez l'audit de la création de processus avec ligne de commande et le Script Block Logging PowerShell pour une couverture complémentaire.
- **Centraliser et conserver** les logs hors de la machine, pour qu'ils survivent à une compromission.
- **Mesurer la couverture** en la rapprochant des techniques MITRE ATT&CK pertinentes pour votre contexte.

# Références

- Documentation Microsoft Learn : page « Sysmon » de la suite Sysinternals.
- Page de téléchargement Sysinternals : Sysmon.
- Dépôt GitHub `SwiftOnSecurity/sysmon-config`.
- Dépôt GitHub `olafhartong/sysmon-modular`.
- MITRE ATT&CK : https://attack.mitre.org/

# Conclusion

Sysmon transforme un poste Windows en source de télémétrie riche pour le SOC. Son efficacité dépend moins de son installation, simple, que de la qualité de sa configuration et de la manière dont ses événements sont collectés, corrélés et surveillés dans la durée.
