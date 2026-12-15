---
title: Repas de noël
image: "@assets/docs/projets/noel.png"
imageAlt: Repas de noël appli
date: 2026-11-01
author: [mathieu-escabias]
---


### Repas de Noël — Un « Trello » pour organiser le repas de famille

Chaque année, organiser un repas de Noël à plusieurs, c'est jongler avec les messages, les listes qui se perdent et la question habituelle : *qui apporte quoi ?* Cette année, on a décidé de régler ça avec une petite appli faite maison, et d'ajouter un peu de jeu.

---

### Le principe

Chaque membre de la famille **tire un pays** et prépare un plat de ce pays. Le Repas du 24 est devenu un tour du monde : États-Unis, Afrique du Sud, République dominicaine, Espagne, Suède, Belgique...

L'application ressemble à un **Trello pour les repas** :

- **Une colonne par personne**, avec le pays tiré et son drapeau
- **Deux repas séparés** : le **Repas du 24** (les pays) et le **Repas du 25**
- **Les plats classés par catégorie** : entrées, plats, desserts, boissons, avec un badge de couleur pour chacune
- **Une photo** pour chaque plat, pour donner envie
- Un bouton **« Ajouter un plat »** dans chaque section, pour que chacun complète sa colonne
- Le **nombre de plats de chaque personne** en bas de sa colonne
- Un **bilan en bas de l'écran** : combien d'entrées, de plats, de desserts et de boissons au total pour le repas du 24 et pour celui du 25

On voit ainsi d'un coup d'œil si la table est équilibrée, par exemple s'il y a sept desserts mais seulement deux plats, et chacun peut corriger le tir.

---

### Un accès protégé

L'application est **protégée par un mot de passe**. Pour le moment, seule la famille peut y accéder. Une version gratuite en ligne, ouverte à tous pour organiser ses propres repas de fêtes, est une piste envisagée.

---

### Comment elle est faite

- **HTML, CSS et JavaScript** : une application légère, qui s'ouvre directement dans le navigateur, sur ordinateur comme sur téléphone
- **Firebase** : une base de données en ligne qui **enregistre les plats** et les **partage entre tous les utilisateurs**. Quand quelqu'un ajoute un plat, les autres le voient sans avoir à s'envoyer de fichier
- Une interface sombre, colorée et lisible, avec un défilement horizontal entre les colonnes

---

### Mise en place technique

- Front-end en **JavaScript**, **HTML** et **CSS**
- Base de données **Firebase**
- **Accès protégé par mot de passe**
- Colonnes par personne, plats classés par catégorie, compteurs automatiques
- Aucune installation : un simple navigateur suffit

---

### Retour personnel

C'est un petit projet fait pour la famille, et c'est ce qui le rend sympathique. Il rend un vrai service (savoir qui prépare quoi), il ajoute une part de jeu avec les pays tirés au sort, et il montre qu'avec quelques fichiers et une base de données en ligne, on peut construire un outil collaboratif utile.

---

### Conclusion

Pas besoin d'une grosse infrastructure pour organiser un repas de Noël. Une appli légère, une base de données Firebase et un peu d'imagination ont suffi pour faire du repas de famille un tour du monde bien organisé.
