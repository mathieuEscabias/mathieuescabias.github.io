---
title: connexion API
image: "@assets/docs/projets/postman.png"
imageAlt: "Photo de Silverstone"
date: 2026-01-14
author: [mathieu-escabias, vincent-hogg]
---

### Connexion API — Garder les stocks et les prix de Silverstone à jour

Quand on vend plus de 15 000 articles, on ne peut pas mettre à jour les prix et les stocks à la main. Une grande partie du travail consiste à brancher le site directement sur les données des fournisseurs.

---

### Le principe

Pour que le site affiche des **stocks et des prix à jour**, certains fournisseurs mettent à disposition une **API** : un point d'accès qui permet de lire leurs données et de les synchroniser avec la boutique.

Avec **Vincent Hogg**, on a mis en place un système de **scripts PHP** qui lisent ces données et les synchronisent avec le site PrestaShop. Les différents **hooks (accroches) de PrestaShop** nous permettent de brancher ces scripts proprement, sans bricoler le cœur de la boutique.

---

### Six fournisseurs connectés

À l'heure actuelle, **6 fournisseurs** sont implémentés sur le site. Et il n'y a pas de recette unique : chaque fournisseur a sa propre méthode, et il faut s'y adapter à chaque fois.

- **Des fichiers CSV** que l'on récupère et que l'on compare régulièrement à l'état du catalogue
- **Des API complètes**, avec beaucoup de données différentes à lire, trier et faire correspondre aux produits du site

Il y a autant de méthodes que de fournisseurs. Le travail consiste à comprendre la logique de chacun, puis à écrire le script qui s'y adapte.

---

### Postman pour tester les requêtes

Avant d'intégrer une API au site, on vérifie son comportement avec **Postman**. Cet outil permet d'envoyer des requêtes et de voir précisément ce que le fournisseur renvoie : on contrôle que les requêtes sont bonnes, que les données sont celles attendues, et que le format est exploitable. On évite ainsi de découvrir les problèmes une fois le script en production.

---

### Le cas le plus sensible : un fournisseur aux prix instables

La plus grosse connexion concerne un fournisseur qui a tendance à **changer ses prix sans prévenir**. C'est gênant pour une boutique : un prix qui bouge à l'insu du marchand peut vouloir dire une marge qui disparaît ou un tarif incohérent en ligne. De plus, ce fournisseur fait régulièrement des **erreurs** dans ses données.

On ne pouvait donc pas se contenter de tout synchroniser aveuglément. On a mis en place un garde-fou :

- Une **tâche CRON quotidienne** compare les prix du fournisseur à ceux du site
- Si elle détecte un **écart de prix trop important**, un **mail est envoyé au client**
- Le mail **détaille chaque écart** repéré
- Le client peut alors **valider ou refuser** le prix en question

Les changements raisonnables passent, les écarts suspects sont soumis à son jugement. Il garde la maîtrise de ses prix, sans avoir à surveiller le fournisseur lui-même.

---

### Mise en place technique

- Scripts **PHP** pour lire et synchroniser les données fournisseurs
- Intégration via les **hooks de PrestaShop**
- Sources de natures variées : **API** complètes et **fichiers CSV**
- Tests des requêtes avec **Postman**
- **Tâches CRON** quotidiennes
- **Alertes par mail** détaillant les écarts de prix importants
- Travail en binôme avec **Vincent Hogg**

---

### Retour personnel

Ce chantier m'a appris qu'une intégration API ne se résume pas à « récupérer des données ». Il faut comprendre la logique du fournisseur, anticiper ses erreurs, et prévoir des garde-fous pour que l'automatisation serve le client sans lui faire prendre de risque.

---

### Conclusion

Six fournisseurs, autant de méthodes, et un système qui garde le catalogue à jour tout en protégeant les prix. Les mises à jour se font toutes seules, et lorsqu'un doute apparaît, c'est le client qui décide.