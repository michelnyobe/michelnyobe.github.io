---
title: "Azure Policy : gouverner et auditer ses ressources"
date: 2026-12-02T08:00:00+01:00
draft: true
tags: ["Azure", "Azure Policy", "gouvernance", "conformité", "cloud"]
categories: ["Cloud", "Azure"]
summary: "Azure Policy permet de définir, d'appliquer et d'auditer des règles de conformité sur l'ensemble des ressources Azure d'une organisation."
showToc: true
tocOpen: true
---

## Introduction

Dans un environnement cloud, les ressources se créent en quelques secondes : machines virtuelles, comptes de stockage, bases de données. Sans garde-fous, chaque équipe peut déployer ce qu'elle veut, où elle veut, avec la configuration qu'elle veut. C'est là qu'intervient **Azure Policy** : un service de gouvernance qui évalue vos ressources par rapport à des règles que vous définissez, et qui peut empêcher ou corriger les écarts.

Exemples de règles courantes :

- n'autoriser que certaines régions Azure ;
- imposer la présence de tags (propriétaire, centre de coût) ;
- exiger le chiffrement ou interdire l'accès public aux comptes de stockage ;
- limiter les tailles de machines virtuelles autorisées.

## Azure Policy et Azure RBAC : deux rôles distincts

Il ne faut pas confondre les deux :

- **Azure RBAC** répond à la question « *qui* peut faire *quoi* ? » (voir l'article sur Azure RBAC) ;
- **Azure Policy** répond à « *quelles ressources* sont autorisées et *comment* doivent-elles être configurées ? ».

Un utilisateur peut avoir le rôle Contributeur et pourtant se voir refuser le déploiement d'une ressource non conforme à une politique. Les deux mécanismes sont complémentaires.

## Concepts clés

### Définition de politique

Une **définition de politique** (policy definition) décrit la condition à évaluer et l'effet à appliquer. Elle est écrite en JSON, avec un bloc `policyRule` composé d'un `if` (condition) et d'un `then` (effet).

```json
{
  "properties": {
    "displayName": "Autoriser uniquement certaines régions",
    "mode": "Indexed",
    "parameters": {
      "listOfAllowedLocations": {
        "type": "Array",
        "metadata": { "displayName": "Régions autorisées", "strongType": "location" }
      }
    },
    "policyRule": {
      "if": {
        "not": {
          "field": "location",
          "in": "[parameters('listOfAllowedLocations')]"
        }
      },
      "then": { "effect": "deny" }
    }
  }
}
```

### Initiative

Une **initiative** (policy set definition) regroupe plusieurs définitions pour répondre à un objectif commun, par exemple une exigence réglementaire ou un référentiel de sécurité. Azure fournit des initiatives intégrées, notamment celles liées au Microsoft cloud security benchmark.

### Affectation et étendue

Une définition n'a aucun effet tant qu'elle n'est pas **affectée** (assignment) à une **étendue** : groupe d'administration, abonnement, groupe de ressources, ou ressource individuelle. L'affectation est héritée par les étendues enfants, et il est possible de définir des **exclusions**.

### Effets

L'effet détermine ce qui se passe quand une ressource correspond à la condition. Les principaux :

| Effet | Comportement |
|---|---|
| `Audit` | Marque la ressource comme non conforme, sans bloquer |
| `Deny` | Refuse la création ou la modification |
| `Append` / `Modify` | Ajoute ou modifie des propriétés (par exemple des tags) |
| `DeployIfNotExists` | Déploie une ressource associée si elle est absente (par exemple des paramètres de diagnostic) |
| `AuditIfNotExists` | Audite l'absence d'une ressource associée |
| `Disabled` | Désactive la règle |

Une bonne pratique consiste à commencer en `Audit` pour mesurer l'impact, puis à passer en `Deny` une fois les écarts traités.

## Mise en pratique avec Azure CLI

Lister les définitions intégrées dont le nom d'affichage contient « location » :

```bash
az policy definition list \
  --query "[?contains(displayName, 'location')].{nom:displayName, type:policyType}" \
  -o table
```

Créer une définition personnalisée à partir d'un fichier JSON :

```bash
az policy definition create \
  --name "regions-autorisees" \
  --display-name "Autoriser uniquement certaines régions" \
  --rules regles.json \
  --params parametres.json \
  --mode Indexed
```

L'affecter à un groupe de ressources :

```bash
az policy assignment create \
  --name "regions-autorisees-rg" \
  --policy "regions-autorisees" \
  --scope "/subscriptions/<id-abonnement>/resourceGroups/<groupe>" \
  --params '{ "listOfAllowedLocations": { "value": ["francecentral", "westeurope"] } }'
```

Consulter l'état de conformité :

```bash
az policy state summarize
az policy state list --filter "complianceState eq 'NonCompliant'"
```

Le portail Azure propose la même vue dans **Policy > Conformité**, avec le pourcentage de ressources conformes par affectation.

## Remédiation

Pour les effets `DeployIfNotExists` et `Modify`, les ressources **déjà existantes** ne sont pas corrigées automatiquement : il faut créer une **tâche de correction** (remediation task). L'affectation nécessite pour cela une **identité managée** disposant des droits adéquats (par exemple un rôle Contributeur sur l'étendue), faute de quoi la remédiation échoue.

```bash
az policy remediation create \
  --name "remediation-diagnostics" \
  --policy-assignment "<nom-ou-id-affectation>"
```

## Détection et audit

Azure Policy est aussi une source d'information précieuse pour la sécurité :

- les **événements d'affectation, de modification et de suppression** de politiques apparaissent dans le **journal d'activité** Azure ; toute suppression ou exclusion inattendue d'une affectation doit être investiguée ;
- les ressources non conformes peuvent être suivies via les rapports de conformité et exportées vers Log Analytics ;
- Microsoft Defender for Cloud s'appuie sur Azure Policy pour évaluer la posture de sécurité et générer ses recommandations.

Côté attaquant, un compte disposant du droit d'écrire sur les affectations de politiques (par exemple via le rôle *Resource Policy Contributor*) peut désactiver un garde-fou, créer une exclusion ou passer un effet en `Disabled` avant de déployer des ressources non conformes. C'est pourquoi ces permissions doivent être strictement limitées.

## Défense et bonnes pratiques

1. **Affecter au plus haut niveau pertinent** : groupes d'administration pour les règles d'entreprise, abonnements pour les règles spécifiques.
2. **Utiliser des initiatives** plutôt que des dizaines d'affectations individuelles, pour simplifier la gestion.
3. **Déployer progressivement** : `Audit` d'abord, puis `Deny` ; tester sur un environnement de développement.
4. **Paramétrer les définitions** afin de les réutiliser (régions, SKU, tags).
5. **Gérer les politiques comme du code** : stocker les définitions JSON dans un dépôt Git, les relire et les déployer via un pipeline CI/CD (Bicep, Terraform ou Azure CLI).
6. **Limiter les droits d'écriture** sur les affectations et protéger l'étendue avec le principe du moindre privilège ; auditer les exclusions.
7. **Surveiller la conformité** régulièrement et traiter les écarts, en s'appuyant sur Defender for Cloud pour la vue consolidée.
8. **Documenter les exclusions** : chaque exception doit avoir un motif et une date de révision.

## Conclusion

Azure Policy transforme les exigences de gouvernance en règles vérifiables et automatisables. Associé à Azure RBAC, aux verrous de ressources et à Defender for Cloud, il constitue un pilier de la sécurité et de la conformité d'un environnement Azure. Commencez petit — régions, tags, accès public au stockage — puis étendez progressivement votre couverture.

## Références

- [Présentation d'Azure Policy](https://learn.microsoft.com/fr-fr/azure/governance/policy/overview)
- [Structure de définition Azure Policy](https://learn.microsoft.com/fr-fr/azure/governance/policy/concepts/definition-structure-basics)
- [Comprendre les effets d'Azure Policy](https://learn.microsoft.com/fr-fr/azure/governance/policy/concepts/effect-basics)
- [Corriger les ressources non conformes](https://learn.microsoft.com/fr-fr/azure/governance/policy/how-to/remediate-resources)
