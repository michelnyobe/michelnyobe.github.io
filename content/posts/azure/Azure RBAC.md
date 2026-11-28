---
title: "Azure RBAC"
date: 2026-03-06T10:00:00+02:00
draft: false
tags: ["Azure", "Entra ID", "cloud"]
categories: ["Cloud", "Azure"]
summary: "Le contrôle RBAC Azure est un système d’autorisation basé sur Azure Resource Manager qui permet une gestion affinée de l’accès aux ressources Azure."
showToc: true
tocOpen: true
---

Le contrôle RBAC Azure est un système d’autorisation basé sur [Azure Resource Manager](https://learn.microsoft.com/fr-fr/azure/azure-resource-manager/management/overview) qui permet une gestion affinée de l’accès aux ressources Azure.

Le contrôle d'accès aux ressources avec Azure RBAC consiste à attribuer des rôles Azure. Il s'agit d'un concept essentiel à comprendre : c'est ainsi que les autorisations sont appliquées. L'attribution d'un rôle se compose de trois éléments : le principal de sécurité, la définition du rôle et l'étendue.

## ## Fonctionnement d’Azure RBAC

Une définition de rôle est un ensemble d'autorisations. On l'appelle généralement simplement un rôle. Une définition de rôle répertorie les actions pouvant être effectuées, telles que la lecture, l'écriture et la suppression. Les rôles peuvent être de haut niveau, comme celui de propriétaire, ou spécifiques, comme celui de lecteur de machine virtuelle.

###  Principal de sécurité

Un _principal de sécurité_ est un objet qui représente un utilisateur, un groupe, un principal de service ou une identité managée demandant l’accès à des ressources Azure. Vous pouvez attribuer un rôle à l’un de ces principaux de sécurité.

![[Pasted image 20260913171852.png]]

### Définition de rôle

Une _définition de rôle_ est une collection d’autorisations. Elle est généralement simplement appelée _rôle_. Une définition de rôle liste les actions qui peuvent être effectuées, comme lire, écrire et supprimer.

![[Pasted image 20260913171948.png]]

### Étendue

_Étendue_ représente l’ensemble des ressources auxquelles l’accès s’applique. Lorsque vous attribuez un rôle, vous pouvez restreindre les actions autorisées en définissant une étendue.

Dans Azure, vous pouvez spécifier une étendue à quatre niveaux : [groupe d’administration](https://learn.microsoft.com/fr-fr/azure/governance/management-groups/overview), abonnement, [groupe de ressources](https://learn.microsoft.com/fr-fr/azure/azure-resource-manager/management/overview#resource-groups) ou ressource.

### Affectations de rôles

Une _attribution de rôle_ est le processus d’attachement d’une définition de rôle à un utilisateur, un groupe, un principal de service ou une identité managée au niveau d’une étendue spécifique pour accorder des accès.


## Comment Azure RBAC détermine si un utilisateur a accès à une ressource

Voici les étapes générales utilisées par Azure RBAC pour déterminer si vous avez accès à une ressource. Ces étapes s'appliquent à Azure Resource Manager ou aux services de plan de données intégrés à Azure RBAC. Elles sont utiles pour résoudre un problème d'accès.

1. Un utilisateur (ou principal de service) acquiert un jeton pour Azure Resource Manager. Ce jeton inclut les appartenances aux groupes de l'utilisateur (y compris les appartenances aux groupes transitifs).
2. L’utilisateur effectue un appel d’API REST vers Azure Resource Manager avec le jeton attaché.
3. Azure Resource Manager récupère toutes les attributions de rôles et refuse les attributions qui s’appliquent à la ressource sur laquelle l’action est effectuée.
4. Si une affectation refusée s'applique, l'accès est bloqué. Sinon, l'évaluation se poursuit.
5. Azure Resource Manager restreint les attributions de rôles qui s’appliquent à cet utilisateur ou à son groupe et détermine les rôles dont dispose l’utilisateur pour cette ressource.
6. Azure Resource Manager détermine si l'action de l'appel d'API est incluse dans les rôles de l'utilisateur pour cette ressource. Si les rôles incluent `Actions`un caractère générique ( `*`), les autorisations effectives sont calculées en soustrayant le `NotActions`de la valeur autorisée `Actions`. De même, la même soustraction est effectuée pour toutes les actions de données.

- `Actions - NotActions = Effective management permissions`
- `DataActions - NotDataActions = Effective data permissions`

7. Si l'utilisateur ne dispose pas d'un rôle pour l'action correspondant à la portée demandée, l'accès n'est pas autorisé. Dans le cas contraire, toutes les conditions sont évaluées.
8. Si l'attribution de rôle comprend des conditions, celles-ci sont évaluées. Sinon, l'accès est autorisé.
9. Si les conditions sont remplies, l'accès est autorisé. Sinon, l'accès est refusé.

https://learn.microsoft.com/fr-fr/azure/role-based-access-control/overview
https://learn.microsoft.com/fr-fr/azure/azure-resource-manager/management/overview
https://learn.microsoft.com/fr-fr/azure/role-based-access-control/built-in-roles