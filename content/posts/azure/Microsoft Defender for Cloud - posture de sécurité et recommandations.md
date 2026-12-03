---
title: "Microsoft Defender for Cloud : posture de sécurité et recommandations"
date: 2026-12-03T08:00:00+01:00
draft: true
tags: ["Azure", "Defender for Cloud", "CSPM", "posture de sécurité", "cloud"]
categories: ["Cloud", "Azure"]
summary: "Microsoft Defender for Cloud évalue la posture de sécurité de vos ressources Azure, génère des recommandations priorisées et protège les charges de travail contre les menaces."
showToc: true
tocOpen: true
---

## Introduction

Déployer des ressources dans le cloud est simple ; savoir si elles sont correctement configurées l'est beaucoup moins. Un compte de stockage public, un port d'administration ouvert sur Internet ou une machine virtuelle sans correctifs sont autant de portes d'entrée pour un attaquant. **Microsoft Defender for Cloud** répond à ce besoin : c'est une plateforme de protection des applications cloud (CNAPP) qui combine deux grandes familles de fonctions :

- **CSPM** (Cloud Security Posture Management) : mesurer et améliorer la posture de sécurité ;
- **CWPP** (Cloud Workload Protection Platform) : détecter et bloquer les menaces sur les charges de travail, via les plans Defender.

Il couvre Azure, mais aussi AWS et Google Cloud ainsi que des environnements hybrides.

## Concepts clés

### Les recommandations

Defender for Cloud analyse en continu vos ressources et produit des **recommandations** : « activer le MFA », « restreindre l'accès réseau aux ports de gestion », « chiffrer les disques », etc. Chaque recommandation indique les ressources concernées, la gravité et les étapes de remédiation.

### Le Secure Score

Le **Secure Score** est un indicateur synthétique : plus il est élevé, mieux est votre posture. Il est calculé à partir des recommandations appliquées, pondérées par leur impact. Il permet de suivre les progrès dans le temps et de prioriser les actions les plus rentables.

### Les standards de conformité

Defender for Cloud s'appuie sur des **initiatives Azure Policy**. Le *Microsoft cloud security benchmark* est appliqué par défaut ; vous pouvez ajouter des référentiels réglementaires (par exemple ISO 27001, PCI DSS ou NIST) et consulter un tableau de bord de conformité.

### Les plans Defender

Les fonctions CWPP sont activées par **plan**, par type de ressource : serveurs, stockage, bases de données, conteneurs, Key Vault, App Service, etc. Chaque plan ajoute détection des menaces, alertes de sécurité et, selon le cas, analyse de vulnérabilités. Ces plans sont payants : vérifiez la tarification avant de les activer à grande échelle.

### Les fonctions CSPM avancées

Le plan **Defender CSPM** ajoute notamment l'analyse des chemins d'attaque (*attack path analysis*) et le *cloud security graph*, qui mettent en évidence les combinaisons de faiblesses qu'un attaquant pourrait enchaîner (ex. : VM exposée à Internet avec une identité très privilégiée).

## Mise en pratique

### Activer et configurer

Dans le portail Azure, ouvrez **Microsoft Defender for Cloud** puis :

1. **Environment settings** : choisissez l'abonnement (ou le groupe d'administration) ;
2. **Defender plans** : activez les plans souhaités (Servers, Storage, Containers…) ;
3. **Security policy** : vérifiez les initiatives actives, dont le Microsoft cloud security benchmark ;
4. **Recommendations** : triez par impact sur le Secure Score et commencez par les gravités élevées.

### Avec Azure CLI

La commande `az security` permet de consulter et configurer le service :

```bash
# Lister les plans Defender de l'abonnement courant
az security pricing list -o table

# Activer le plan Defender pour les serveurs
az security pricing create --name VirtualMachines --tier Standard

# Consulter le Secure Score
az security secure-scores list -o table

# Lister les alertes de sécurité
az security alert list -o table
```

### Avec PowerShell

```powershell
Get-AzSecurityPricing
Set-AzSecurityPricing -Name "VirtualMachines" -PricingTier "Standard"
```

### Remédiation

Pour de nombreuses recommandations, le bouton **Fix** applique une correction en un clic. Pour les cas plus délicats, la **gouvernance** permet d'assigner une recommandation à un responsable avec une échéance. Les recommandations peuvent aussi être imposées ou refusées préventivement grâce aux effets *Deny* d'Azure Policy.

### Automatisation

Les alertes et recommandations peuvent être exportées en continu vers un espace de travail Log Analytics ou un Event Hub (*continuous export*). Des **automatisations de workflow** déclenchent une Logic App lors d'une alerte ou d'un changement de conformité, par exemple pour créer un ticket ou notifier une équipe.

## Détection

Les plans Defender génèrent des **alertes de sécurité** associées à des tactiques MITRE ATT&CK. Quelques exemples de scénarios détectés :

- tentatives de force brute sur SSH ou RDP contre une machine virtuelle ;
- accès anormal à un compte de stockage (position géographique inhabituelle, énumération) ;
- activités suspectes sur Key Vault, comme un volume d'accès anormal aux secrets ;
- exécution de commandes ou de processus malveillants dans un conteneur.

Pour la chasse aux menaces, ces alertes alimentent Microsoft Sentinel ou tout SIEM compatible. Surveillez aussi les changements suspects de configuration : désactivation d'un plan Defender, modification de la politique de sécurité ou exclusion de ressources, visibles dans le journal d'activité Azure.

## Point de vue offensif

Pour un pentester ou un red teamer, les recommandations de Defender for Cloud constituent une liste de faiblesses probables : ports de gestion exposés, absence de MFA, stockage public, rôles trop larges. Un attaquant disposant d'un rôle de lecture sur la sécurité peut les consulter pour cartographier l'environnement. C'est une raison supplémentaire de limiter les rôles tels que *Security Reader* et d'auditer leur usage.

## Défense et bonnes pratiques

1. **Activer Defender for Cloud sur tous les abonnements**, y compris ceux de test, et les rattacher à des groupes d'administration pour une politique uniforme.
2. **Prioriser par impact** : traitez d'abord les recommandations qui font le plus progresser le Secure Score ou qui figurent dans un chemin d'attaque.
3. **Activer les plans Defender adaptés** aux ressources réellement utilisées, en maîtrisant les coûts.
4. **Configurer les contacts de sécurité** pour que les alertes de gravité élevée atteignent une personne ou une équipe réactive.
5. **Exporter en continu** vers Log Analytics ou Sentinel pour conserver l'historique et corréler les événements.
6. **Associer Azure Policy** pour empêcher les dérives plutôt que de les corriger après coup (voir l'article sur Azure Policy).
7. **Appliquer le moindre privilège** avec Azure RBAC et Privileged Identity Management sur les rôles liés à la sécurité.
8. **Revoir régulièrement** les exemptions et exclusions : une exemption oubliée devient un angle mort.
9. **Intégrer les autres clouds** (AWS, GCP) pour une vision unifiée si vous êtes en environnement multicloud.

## Conclusion

Microsoft Defender for Cloud donne une vue claire de la posture de sécurité et transforme des configurations dispersées en actions priorisées. Commencez par le CSPM gratuit de base, suivez votre Secure Score, puis ajoutez progressivement les plans Defender là où la protection des charges de travail est la plus critique.

## Références

- [Documentation Microsoft Defender for Cloud](https://learn.microsoft.com/fr-fr/azure/defender-for-cloud/)
- [Introduction à Defender for Cloud](https://learn.microsoft.com/fr-fr/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Secure Score](https://learn.microsoft.com/fr-fr/azure/defender-for-cloud/secure-score-security-controls)
- [Commandes az security](https://learn.microsoft.com/fr-fr/cli/azure/security)
