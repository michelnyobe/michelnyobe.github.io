---
title: "AWS IAM : utilisateurs, rôles et politiques expliqués"
date: 2026-12-04T08:00:00+01:00
draft: true
tags: ["AWS", "IAM", "cloud", "sécurité", "moindre privilège"]
categories: ["AWS"]
summary: "IAM est le service qui décide qui peut faire quoi dans AWS : utilisateurs, groupes, rôles et politiques, avec les bonnes pratiques pour éviter les erreurs de configuration."
showToc: true
tocOpen: true
---

## Introduction

AWS Identity and Access Management (IAM) est le service qui contrôle **qui** (authentification) peut faire **quoi** (autorisation) sur **quelles ressources** dans un compte AWS. C'est la pierre angulaire de la sécurité sur AWS : une politique trop permissive est l'une des causes les plus fréquentes de compromission dans le cloud. Pour un pentester comme pour un défenseur, comprendre IAM est indispensable.

IAM est un service global, gratuit, et chaque appel d'API AWS y est évalué.

## Concepts clés

### Le compte root

Lors de la création du compte, une identité **root** existe avec tous les droits, sans restriction possible par les politiques IAM. Elle ne doit servir que pour quelques tâches spécifiques, être protégée par un MFA et ne jamais avoir de clés d'accès.

### Utilisateurs (users)

Un utilisateur IAM représente une personne ou une application avec des identifiants à long terme : mot de passe pour la console, clés d'accès (Access Key ID et Secret Access Key) pour l'API et la CLI. Ces identifiants durables sont risqués : ils peuvent fuir (dépôt Git, fichier de configuration, logs).

### Groupes

Un groupe est un ensemble d'utilisateurs auquel on attache des politiques. Il simplifie la gestion : on donne des droits à « Developpeurs » plutôt qu'à chaque personne. Un groupe ne peut pas contenir d'autres groupes et n'est pas une identité utilisable pour s'authentifier.

### Rôles

Un rôle est une identité **sans identifiants permanents**, qu'une entité de confiance peut **endosser** (assume) pour obtenir des identifiants temporaires via AWS STS. Il en existe plusieurs usages :

- une instance EC2 ou une fonction Lambda qui accède à S3 ;
- un accès entre comptes AWS ;
- une fédération d'identité (SSO, fournisseur OIDC ou SAML).

Un rôle possède deux types de politiques : la **politique de confiance** (trust policy), qui dit *qui peut endosser le rôle*, et les **politiques de permissions**, qui disent *ce que le rôle peut faire*.

### Politiques (policies)

Les politiques sont des documents JSON. Les principaux types :

- **basées sur l'identité** : attachées à un utilisateur, groupe ou rôle ;
- **basées sur les ressources** : attachées à une ressource (bucket S3, file SQS, clé KMS) ;
- **limites de permissions** (permissions boundaries) : plafond maximal de droits pour une identité ;
- **SCP** (Service Control Policies) d'AWS Organizations : plafond au niveau des comptes ;
- **politiques de session** : restreignent encore les droits lors d'un assume-role.

Exemple de politique autorisant la lecture d'un seul bucket :

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::mon-bucket",
        "arn:aws:s3:::mon-bucket/*"
      ]
    }
  ]
}
```

Chaque instruction contient un `Effect` (Allow/Deny), des `Action`, des `Resource` et, de manière optionnelle, des `Condition`.

### Logique d'évaluation

Quelques règles à retenir :

1. Par défaut, tout est **refusé** implicitement.
2. Un `Allow` explicite autorise l'action.
3. Un `Deny` explicite l'emporte **toujours**, quel que soit le reste.
4. Les SCP et limites de permissions ne donnent aucun droit : elles ne font que restreindre.

## Mise en pratique

Avec la CLI AWS, voici quelques commandes courantes :

```bash
# Savoir avec quelle identité on agit
aws sts get-caller-identity

# Créer un utilisateur et un groupe
aws iam create-user --user-name alice
aws iam create-group --group-name lecteurs-s3
aws iam add-user-to-group --user-name alice --group-name lecteurs-s3

# Attacher une politique gérée par AWS au groupe
aws iam attach-group-policy --group-name lecteurs-s3 \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

Créer un rôle avec une politique de confiance pour EC2 :

```bash
cat > trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
JSON

aws iam create-role --role-name role-app \
  --assume-role-policy-document file://trust.json
```

Endosser un rôle et obtenir des identifiants temporaires :

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/role-app \
  --role-session-name test
```

Pour auditer les droits, on peut lister ce qui est attaché à une identité :

```bash
aws iam list-attached-user-policies --user-name alice
aws iam list-groups-for-user --user-name alice
aws iam list-roles
```

## Erreurs fréquentes et vecteurs d'attaque

- **`Action: "*"` et `Resource: "*"`** : l'équivalent d'un administrateur complet.
- **Politique de confiance trop large** : un `Principal` de type `"AWS": "*"` permet à n'importe quel compte d'endosser le rôle.
- **Clés d'accès oubliées** ou exposées dans du code source.
- **Escalade de privilèges** : des permissions comme `iam:PassRole`, `iam:CreatePolicyVersion`, `iam:AttachUserPolicy` ou `iam:UpdateAssumeRolePolicy` permettent à une identité de s'octroyer plus de droits qu'elle n'en a.
- **Rôles d'instance** accessibles via le service de métadonnées : une faille SSRF peut mener au vol d'identifiants temporaires.

## Détection

- **AWS CloudTrail** enregistre les appels IAM et STS (`CreateUser`, `AttachUserPolicy`, `AssumeRole`…). Surveillez particulièrement les modifications de politiques et les usages du compte root.
- **Amazon GuardDuty** détecte des comportements anormaux, comme l'usage d'identifiants depuis des adresses inhabituelles.
- **IAM Access Analyzer** identifie les ressources partagées avec l'extérieur et aide à générer des politiques à partir de l'activité réelle.
- Le **rapport d'identifiants** (credential report) et les informations de « dernier accès » permettent de repérer les clés anciennes ou inutilisées.

## Défense et bonnes pratiques

1. **Moindre privilège** : partir de zéro et n'ajouter que le nécessaire.
2. **MFA** pour le root et pour tous les utilisateurs humains.
3. **Privilégier les rôles** et les identifiants temporaires plutôt que les clés d'accès durables.
4. **Centraliser l'accès humain** via IAM Identity Center (SSO) plutôt que de multiplier les utilisateurs IAM.
5. **Utiliser des groupes** pour l'attribution des droits.
6. **Restreindre avec des conditions** (adresse IP source, MFA exigé, région).
7. **Mettre en place des SCP** et des limites de permissions pour encadrer les comptes.
8. **Faire une revue régulière** des permissions et supprimer ce qui n'est plus utilisé.
9. **Ne jamais commiter de clés** dans un dépôt ; utiliser un analyseur de secrets.

## Références

- Documentation IAM : https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
- Bonnes pratiques de sécurité IAM : https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- Logique d'évaluation des politiques : https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- IAM Access Analyzer : https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
