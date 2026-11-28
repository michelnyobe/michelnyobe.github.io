---
title: "Attaque par force brute"
date: 2026-08-13T10:00:00+02:00
draft: false
tags: ["CPTS", "Pentester"]
categories: ["CPTS"]
summary: "Atttaque par force brute"
showToc: true
tocOpen: true
---

[[Hydra]]
[[Medusa]]


## Listes de mots personnalisées

### Username Anarchy

our générer une liste de noms d'utilisateur potentiels. 

### CUPP

L'aspect du nom d'utilisateur étant traité, le prochain obstacle redoutable dans une attaque par force brute est le mot de passe. C'est là qu'intervient CUPP (Common User Passwords Profiler), un outil conçu pour créer des listes de mots de passe hautement personnalisées qui exploitent les renseignements collectés sur votre cible.

Lancez CUPP en mode interactif. 

```
cupp -i
```