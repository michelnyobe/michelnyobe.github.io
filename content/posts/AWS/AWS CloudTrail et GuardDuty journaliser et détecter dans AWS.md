---
title: "AWS CloudTrail et GuardDuty : journaliser et détecter dans AWS"
date: 2026-12-05T08:00:00+01:00
draft: true
tags: ["AWS", "CloudTrail", "GuardDuty", "détection", "blue team", "cloud"]
categories: ["AWS"]
summary: "CloudTrail enregistre les appels d'API de votre compte AWS et GuardDuty les analyse pour détecter les comportements suspects : voici comment les activer, les interroger et les exploiter."
showToc: true
tocOpen: true
---

## Introduction

Dans AWS, presque tout passe par des appels d'API : créer une instance, modifier une politique IAM, lire un objet S3. Pour enquêter après un incident, ou mieux, le détecter pendant qu'il se produit, il faut deux briques complémentaires :

- **AWS CloudTrail** : le journal d'audit. Il répond à la question « qui a fait quoi, quand et depuis où ? ».
- **Amazon GuardDuty** : le service de détection de menaces. Il analyse en continu les journaux (dont CloudTrail) et produit des *findings* lorsqu'un comportement paraît malveillant ou anormal.

Pour un pentester, ces services montrent ce que l'on laisse comme traces. Pour un défenseur, ils constituent le socle de la visibilité dans le cloud.

## Concepts clés

### CloudTrail

CloudTrail enregistre des **événements**, regroupés en plusieurs catégories :

- **Événements de gestion** (management events) : opérations sur le plan de contrôle (`CreateUser`, `RunInstances`, `PutBucketPolicy`, `ConsoleLogin`…).
- **Événements de données** (data events) : opérations sur les ressources, par exemple la lecture d'objets S3 ou l'invocation de fonctions Lambda. Ils sont volumineux et doivent être activés explicitement.
- **Événements Insights** : détection d'une activité d'API inhabituelle.

Deux notions à distinguer :

- **L'historique d'événements (Event history)** : activé par défaut, il conserve les événements de gestion des 90 derniers jours, par région. Il n'est pas modifiable et ne remplace pas un journal de longue durée.
- **Un *trail*** : une configuration qui livre les événements dans un bucket S3 (et éventuellement dans CloudWatch Logs) pour une conservation durable. Un trail peut couvrir **toutes les régions** et, avec AWS Organizations, **tous les comptes**.

Chaque événement est un enregistrement JSON contenant notamment `eventTime`, `eventSource`, `eventName`, `userIdentity`, `sourceIPAddress` et `userAgent`. Ces champs sont ceux que l'on utilise le plus en investigation.

### GuardDuty

GuardDuty est un service géré : il suffit de l'activer dans une région. Il exploite principalement :

- les événements CloudTrail (gestion et, selon la configuration, données S3) ;
- les journaux de flux VPC (VPC Flow Logs) ;
- les journaux DNS.

Il corrèle ces sources avec du renseignement sur les menaces et des modèles de détection d'anomalies. Le résultat est un **finding**, doté d'une gravité (faible, moyenne, haute) et d'un type structuré, par exemple :

- `Recon:IAMUser/...` : reconnaissance depuis une identité IAM ;
- `UnauthorizedAccess:IAMUser/...` : usage d'identifiants depuis un contexte inhabituel ;
- `Stealth:IAMUser/CloudTrailLoggingDisabled` : tentative d'aveugler la journalisation ;
- `Policy:IAMUser/RootCredentialUsage` : usage du compte root.

La liste complète et à jour des types de findings se trouve dans la documentation officielle.

## Mise en pratique

### Interroger l'historique CloudTrail

Avec la CLI AWS, on peut rechercher des événements récents par attribut :

```bash
# Connexions à la console
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin

# Toute l'activité d'un utilisateur donné
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=alice
```

Le résultat est du JSON ; on le filtre volontiers avec `jq` pour extraire l'IP source ou le nom de l'événement.

### Créer un trail durable

Il faut d'abord un bucket S3 avec une politique autorisant CloudTrail à y écrire (la console la génère automatiquement). Ensuite :

```bash
aws cloudtrail create-trail \
  --name trail-organisation \
  --s3-bucket-name mon-bucket-cloudtrail \
  --is-multi-region-trail \
  --enable-log-file-validation

aws cloudtrail start-logging --name trail-organisation
```

Les options importantes :

- `--is-multi-region-trail` : couvre toutes les régions, y compris celles que vous n'utilisez pas et où un attaquant pourrait lancer des ressources discrètement ;
- `--enable-log-file-validation` : produit des fichiers de condensats permettant de vérifier qu'un journal n'a pas été altéré.

On peut ensuite contrôler l'intégrité des fichiers avec `aws cloudtrail validate-logs`.

### Activer GuardDuty

```bash
aws guardduty create-detector --enable
aws guardduty list-detectors
```

Une fois le détecteur créé (l'activation se fait région par région), vous pouvez générer des findings d'exemple pour tester vos chaînes d'alerte sans attaque réelle :

```bash
aws guardduty create-sample-findings --detector-id <ID_DETECTEUR>
aws guardduty list-findings --detector-id <ID_DETECTEUR>
aws guardduty get-findings --detector-id <ID_DETECTEUR> --finding-ids <ID_FINDING>
```

Les findings d'exemple sont clairement identifiés comme tels ; ils servent à valider l'intégration avec vos outils.

## Détection

### Événements CloudTrail à surveiller

Quelques événements qui méritent une alerte, car typiques d'une compromission ou d'une phase de reconnaissance :

- `StopLogging`, `DeleteTrail`, `UpdateTrail` : tentative de désactiver ou d'altérer la journalisation ;
- `ConsoleLogin` sans MFA, ou depuis un pays inattendu ;
- activité du compte root ;
- `CreateAccessKey`, `CreateUser`, `AttachUserPolicy`, `PutUserPolicy` : persistance et élévation de privilèges ;
- `GetSecretValue` en rafale, ou énumération (`ListBuckets`, `ListUsers`, `GetCallerIdentity`) depuis une identité qui n'en a pas l'usage habituel ;
- erreurs `AccessDenied` nombreuses : signe d'un attaquant qui teste ses permissions.

Pour automatiser, envoyez les journaux vers CloudWatch Logs et créez des filtres de métriques avec alarmes, ou routez les événements via Amazon EventBridge.

### Exploiter les findings GuardDuty

Les findings sont publiés dans EventBridge. Une règle peut les rediriger vers un sujet SNS (notification), une fonction Lambda (remédiation) ou votre SIEM. Triez par gravité, et corrélez toujours avec CloudTrail : le finding indique l'identité et l'API concernées, CloudTrail fournit le détail de ce qui a été fait.

## Défense et bonnes pratiques

1. **Activer un trail multi-régions** dans chaque compte, ou un trail d'organisation géré depuis un compte d'administration.
2. **Centraliser les journaux** dans un compte dédié de sécurité, avec un accès en écriture limité à CloudTrail.
3. **Protéger le bucket de journaux** : blocage de l'accès public, chiffrement, versionnement, et suppression protégée (par exemple MFA Delete ou S3 Object Lock).
4. **Activer la validation d'intégrité** des fichiers de journaux.
5. **Chiffrer les journaux** avec une clé KMS dont la politique est maîtrisée.
6. **Activer GuardDuty dans toutes les régions** et, avec Organizations, désigner un compte administrateur délégué pour couvrir tous les comptes.
7. **Interdire par SCP** la désactivation de CloudTrail et de GuardDuty par les comptes membres.
8. **Automatiser la réponse** : par exemple, désactiver une clé d'accès compromise ou isoler une instance dès qu'un finding de gravité haute apparaît.
9. **Tester régulièrement** vos alertes avec les findings d'exemple et des exercices de type purple team.
10. **Définir une durée de rétention** adaptée aux obligations légales et au temps moyen de détection d'une intrusion.

Gardez à l'esprit les limites : CloudTrail ne journalise pas tout par défaut (les événements de données sont optionnels), et GuardDuty n'est pas un remplaçant de la gestion des vulnérabilités ni d'une politique IAM rigoureuse. Ce sont des outils de visibilité, pas de prévention.

## Références

- Documentation CloudTrail : https://docs.aws.amazon.com/awscloudtrail/
- Documentation GuardDuty : https://docs.aws.amazon.com/guardduty/
- Documentation de la CLI AWS : https://docs.aws.amazon.com/cli/
- AWS Security Reference Architecture (guide de prescriptions d'AWS) : https://docs.aws.amazon.com/prescriptive-guidance/
