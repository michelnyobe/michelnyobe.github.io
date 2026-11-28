---
title: "Pfsense"
date: 2026-03-06T10:00:00+02:00
draft: false
tags: ["SOC", "Blue Team"]
categories: ["SOC"]
summary: "Le projet pfSense est une distribution gratuite de pare-feu réseau, basée sur le système d'exploitation FreeBSD avec un noyau personnalisé et intégrant des…"
showToc: true
tocOpen: true
---

Le projet pfSense est une distribution gratuite de pare-feu réseau, basée sur le système d'exploitation FreeBSD avec un noyau personnalisé et intégrant des logiciels libres tiers pour des fonctionnalités supplémentaires.
Le logiciel pfSense intègre une interface web permettant de configurer tous ses composants. Aucune connaissance UNIX n'est requise, ni l'utilisation de la ligne de commande, ni la modification manuelle des règles. Les utilisateurs habitués aux pare-feu commerciaux s'approprient rapidement l'interface web, même si une période d'apprentissage peut être nécessaire pour ceux qui ne connaissent pas ce type de pare-feu.


default credential 
login : admin
password : pfsense 

![[Pasted image 20251218135359.png]]


configuration du ssh
  pfSsh.php  playback enableallowallwan