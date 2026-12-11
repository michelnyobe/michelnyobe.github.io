---
title: "OWASP Top 10 : vue d'ensemble pour débutants"
date: 2026-12-11T08:00:00+01:00
draft: true
tags: ["owasp", "web", "appsec", "pentest", "vulnérabilités"]
categories: ["Web"]
summary: "Présentation du OWASP Top 10 : les dix catégories de risques les plus critiques des applications web, comment les tester, les détecter et s'en protéger."
showToc: true
tocOpen: true
---

## Introduction

L'**OWASP** (Open Worldwide Application Security Project) est une fondation à but non lucratif qui publie gratuitement des guides, des outils et des standards de sécurité applicative. Son document le plus célèbre, le **OWASP Top 10**, recense les dix catégories de risques les plus critiques pour les applications web. Il est mis à jour périodiquement à partir de données réelles de vulnérabilités et d'avis de la communauté.

Ce n'est pas une liste exhaustive ni une norme de conformité : c'est un **document de sensibilisation**. Il sert de langage commun entre développeurs, pentesteurs et équipes sécurité. Cet article présente la version 2021 (A01 à A10) ; vérifiez sur le site officiel si une édition plus récente est disponible, car les catégories évoluent d'une version à l'autre.

## Les dix catégories (édition 2021)

### A01 – Broken Access Control
Un utilisateur peut accéder à des données ou actions qui ne lui sont pas destinées : modifier un identifiant dans l'URL (IDOR), accéder à une page d'administration, contourner un contrôle côté client. C'est la catégorie la plus fréquente.

### A02 – Cryptographic Failures
Données sensibles non chiffrées, algorithmes obsolètes, mauvaise gestion des clés, mots de passe stockés sans hachage robuste, absence de HTTPS.

### A03 – Injection
Des données non fiables sont interprétées comme du code : injection SQL, de commandes système, LDAP, et aussi le XSS (cross-site scripting) qui a été rattaché à cette catégorie.

### A04 – Insecure Design
Failles issues d'une conception défaillante (absence de modélisation des menaces, logique métier non protégée), qu'un code parfaitement écrit ne corrigerait pas.

### A05 – Security Misconfiguration
Comptes par défaut, messages d'erreur trop bavards, services inutiles activés, permissions cloud trop larges, en-têtes de sécurité absents.

### A06 – Vulnerable and Outdated Components
Utilisation de bibliothèques, frameworks ou serveurs avec des vulnérabilités connues et non corrigées.

### A07 – Identification and Authentication Failures
Mots de passe faibles autorisés, absence de MFA, gestion de session défaillante, absence de protection contre le bourrage d'identifiants (credential stuffing).

### A08 – Software and Data Integrity Failures
Mises à jour ou pipelines CI/CD non vérifiés, désérialisation non sécurisée, dépendances provenant de sources non fiables.

### A09 – Security Logging and Monitoring Failures
Événements critiques non journalisés ou non surveillés : une attaque peut durer des mois sans être détectée.

### A10 – Server-Side Request Forgery (SSRF)
Le serveur est amené à effectuer des requêtes vers des destinations choisies par l'attaquant, par exemple des services internes ou des métadonnées cloud.

## Mise en pratique

Le meilleur moyen de comprendre ces risques est de les reproduire dans un environnement **légal et isolé**. L'OWASP propose lui-même une application volontairement vulnérable, **OWASP Juice Shop**, qui couvre l'ensemble du Top 10. Avec Docker :

```bash
docker run -d -p 3000:3000 bkimminich/juice-shop
```

L'application est ensuite accessible sur `http://localhost:3000`. Un proxy d'interception comme **Burp Suite** ou **OWASP ZAP** permet d'observer et modifier les requêtes.

Exemples d'exercices simples :

- **A01** : connectez-vous avec un compte, repérez une requête contenant un identifiant (`/api/orders/12`) et testez l'identifiant voisin.
- **A03** : testez un caractère `'` dans un champ de recherche et observez la réaction de l'application.
- **A05** : consultez les en-têtes de réponse et les pages d'erreur à la recherche d'informations superflues (versions, chemins).
- **A06** : listez les composants utilisés et comparez leurs versions aux avis de sécurité publiés.

Pour une analyse automatisée basique, ZAP peut être lancé en mode ligne de commande via son image Docker (consultez sa documentation pour les options exactes). Ces outils ne remplacent pas un test manuel, surtout pour les failles de logique et de contrôle d'accès.

> N'attaquez jamais une application sans autorisation écrite du propriétaire.

## Détection

- **Revues de code et SAST** : analyse statique pour repérer les injections, les secrets codés en dur ou les usages dangereux.
- **DAST** : analyse dynamique de l'application en fonctionnement (ZAP, Burp).
- **SCA** (Software Composition Analysis) : inventaire et vérification des dépendances, par exemple avec OWASP Dependency-Check.
- **Journalisation centralisée** : alertes sur les échecs d'authentification répétés, les erreurs 403/500 anormales, les requêtes contenant des motifs d'injection.
- **Tests d'intrusion réguliers**, notamment avant les mises en production majeures.

## Défense et bonnes pratiques

1. **Contrôle d'accès** : appliquer le principe du moindre privilège, refuser par défaut, vérifier les droits **côté serveur** à chaque requête.
2. **Cryptographie** : HTTPS partout, algorithmes modernes, hachage des mots de passe avec un algorithme dédié (Argon2, bcrypt, scrypt), gestion rigoureuse des clés.
3. **Injections** : requêtes paramétrées, validation des entrées, encodage des sorties.
4. **Conception sécurisée** : modélisation des menaces dès la phase de design, tests des cas d'abus.
5. **Configuration** : durcissement reproductible, suppression des comptes et services inutiles, en-têtes de sécurité HTTP.
6. **Dépendances** : inventaire, mises à jour régulières, surveillance des vulnérabilités connues.
7. **Authentification** : MFA, politique de mots de passe raisonnable, limitation des tentatives, expiration correcte des sessions.
8. **Intégrité** : signature et vérification des artefacts, pipeline CI/CD protégé, sources de dépendances de confiance.
9. **Journalisation** : consigner les événements de sécurité, protéger les journaux, définir un processus de réponse aux incidents.
10. **SSRF** : listes d'autorisation des destinations, segmentation réseau, blocage des accès aux adresses internes.

Intégrez enfin la sécurité au cycle de développement (DevSecOps) : plus une faille est corrigée tôt, moins elle coûte cher.

## Pour aller plus loin

- OWASP Top 10 : <https://owasp.org/www-project-top-ten/>
- OWASP Juice Shop : <https://owasp.org/www-project-juice-shop/>
- OWASP Cheat Sheet Series : <https://cheatsheetseries.owasp.org/>
- OWASP ZAP : <https://www.zaproxy.org/>
- OWASP Web Security Testing Guide (WSTG) : <https://owasp.org/www-project-web-security-testing-guide/>

## Conclusion

Le OWASP Top 10 est un excellent point de départ : il structure l'apprentissage de la sécurité web et oriente les priorités de correction. Commencez par comprendre chaque catégorie, pratiquez sur Juice Shop, puis approfondissez avec le WSTG et les Cheat Sheets.
