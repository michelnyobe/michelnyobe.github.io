---
title: "Microsoft entra Cloud sync"
date: 2026-03-06T10:00:00+02:00
draft: false
tags: ["Azure", "Entra ID", "cloud"]
categories: ["Cloud", "Azure"]
summary: "Microsoft Entra Cloud Sync est une nouvelle offre Microsoft conçue pour répondre à vos besoins en matière d'identité hybride et synchroniser vos utilisateurs…"
showToc: true
tocOpen: true
---

Microsoft Entra Cloud Sync est une nouvelle offre Microsoft conçue pour répondre à vos besoins en matière d'identité hybride et synchroniser vos utilisateurs, groupes et contacts avec Microsoft Entra ID. Pour ce faire, elle utilise l'agent de provisionnement cloud Microsoft Entra au lieu de l'application Microsoft Entra Connect. Elle peut toutefois être utilisée conjointement avec Microsoft Entra Connect Sync et offre les avantages suivants :

- Prise en charge de la synchronisation avec un locataire Microsoft Entra à partir d'un environnement de forêt Active Directory déconnecté multi-forêts : les scénarios courants incluent la fusion et l'acquisition (où les forêts AD de la société acquise sont isolées des forêts AD de la société mère) et les sociétés qui ont historiquement eu plusieurs forêts AD.
- Installation simplifiée avec des agents de provisionnement légers : les agents agissent comme un pont entre AD et Microsoft Entra ID, avec toute la configuration de synchronisation gérée dans le cloud.
- Plusieurs agents de provisionnement peuvent être utilisés pour simplifier les déploiements à haute disponibilité, particulièrement critiques pour les organisations qui s'appuient sur la synchronisation du hachage de mot de passe d'AD vers Microsoft Entra ID.
- Prise en charge des grands groupes jusqu'à 50 000 membres. Il est recommandé d'utiliser uniquement le filtre de portée de l'unité organisationnelle (UO) lors de la synchronisation de grands groupes.