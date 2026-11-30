---
title: plugin WP de réservation
image: "@assets/docs/projets/reservation.png"
imageAlt: Image module gestion de de réservation
date: 2026-11-24
author: [mathieu-escabias]
---

### Plugin WordPress de réservation — Simple pour le restaurateur, clair pour le client

Un restaurant n'a pas besoin d'un système de réservation capable de tout faire. Il a besoin d'un système qui fait bien ce qu'il doit faire, sans que personne ait à lire un manuel. C'est l'idée derrière ce plugin, développé avec Lory.

---

### Le contexte

Le restaurateur pour qui on a conçu ce plugin dépendait d'un plugin de réservation payant, et cher, pour un usage finalement très limité. Il payait pour une longue liste de fonctionnalités dont il n'utilisait qu'une infime partie.

Ce cas est très courant sur WordPress. Les plugins de réservation du marché sont vendus à un prix qu'il faut justifier. Pour cela, ils cherchent à couvrir un maximum de situations : réservation de salles, de services, de ressources, paiements en ligne, multiples types d'événements... Le résultat est une **usine à gaz** :

- Des dizaines de réglages répartis dans de nombreux menus
- Une prise en main longue, même pour une fonction aussi simple que « fermer le restaurant le lundi »
- Un risque d'erreur de configuration à chaque modification
- Un coût, souvent récurrent, pour des options que personne n'active

Pour un restaurateur, qui a déjà un service à assurer, c'est du temps perdu et de la complexité inutile.

---

### L'approche : partir des contraintes réelles d'un restaurant

Plutôt que de chercher à tout couvrir, on est parti de ce qu'un restaurateur doit réellement contrôler. Le plugin ne fait que cela, mais il le fait de façon claire.

#### Un nombre de places limité par service

Un restaurant n'a pas la même capacité à midi et le soir, et surtout, il ne peut pas accepter des réservations à l'infini. Le restaurateur définit donc un **nombre de places maximum pour chaque service**, midi et soir séparément. Une fois la limite atteinte, le service n'est plus proposé à la réservation : le restaurant évite le surbooking sans avoir à surveiller ses demandes.

#### Des jours de congé

Un restaurant ferme : jours de repos hebdomadaires, vacances, jours fériés, fermetures exceptionnelles. Le restaurateur **renseigne lui-même ses jours de congé**, et ces dates ne sont plus réservables. Le client ne peut tout simplement pas faire une demande sur un jour où personne ne sera là pour l'accueillir.

#### Des horaires au choix

Chaque restaurant a ses propres horaires de service. Le restaurateur **choisit ses créneaux** et peut les adapter quand son organisation change, sans passer par un développeur.

#### Des mails de confirmation via SMTP

Le plugin est relié à un **système d'envoi de mails SMTP**. Chaque demande déclenche un mail au client pour lui indiquer si sa **réservation est validée ou non**. Le client n'a donc pas à se demander si sa demande a bien été prise en compte, et le restaurant n'a pas à répondre manuellement à chaque réservation.

L'utilisation du SMTP rend aussi les envois plus fiables que le système de mail par défaut de WordPress, qui finit souvent dans les spams.

#### Une protection anti-spam avec Cloudflare

Un formulaire de réservation public attire les robots. Pour éviter de remplir l'agenda du restaurant de fausses demandes, on a ajouté un **système d'authentification Cloudflare**. Il filtre les envois automatisés et ne laisse passer que de vraies personnes. Le restaurateur n'a que des réservations certifiées, sans avoir à trier.

---

### Une interface épurée côté client

Pour le visiteur, le formulaire doit rester évident, même sur téléphone, où se font beaucoup de réservations de dernière minute. L'interface est donc **simple et claire** : toutes les informations nécessaires sont affichées, et rien d'autre. Le client choisit sa date, son service et réserve, sans être noyé sous des champs inutiles.

Cette sobriété a un double effet : elle réduit les abandons côté client, et elle réduit les erreurs de saisie côté restaurant.

---

### Une configuration simple côté restaurateur

La même logique s'applique à l'administration. Comme le plugin ne propose que ce dont le restaurateur a besoin, tout se règle depuis un espace limité et lisible : capacité, horaires, jours de fermeture. Il n'y a pas de menu à fouiller ni de paramètre à ne surtout pas toucher.

---

### Mise en place technique

- Plugin **WordPress** développé sur mesure, en **PHP**
- Gestion de la **capacité par service** (midi / soir)
- Gestion des **jours de fermeture** et des **horaires** personnalisables
- Envoi des confirmations et refus par mail via **SMTP**
- Protection anti-spam avec un système d'authentification **Cloudflare**
- Interface de réservation légère, responsive, pensée pour le mobile
- Aucun abonnement : le plugin appartient au client

---

### Pourquoi développer plutôt qu'acheter

Un plugin du commerce s'adresse à tout le monde et doit donc tout prévoir. Un plugin sur mesure ne répond qu'à un besoin, mais il y répond complètement. Pour le restaurateur, cela change trois choses :

- **Le coût** : fin de la licence payante
- **La clarté** : une interface qui ne montre que l'utile
- **La maîtrise** : un outil qu'il comprend, et que l'on peut faire évoluer à sa demande

---

### Retour personnel

Ce projet illustre ce que j'aime défendre : un outil bien pensé n'est pas celui qui a le plus de fonctionnalités, c'est celui qu'on utilise sans y penser. Remplacer un plugin cher et lourd par une solution plus légère, plus claire et mieux adaptée, c'est un vrai gain pour le client, et c'est aussi une belle satisfaction à coder.

---

### Voir le plugin en action

Le système est utilisé sur le site de La Croisée des Gourmets : [croise-des-gourmets.fr/reservation](https://www.croise-des-gourmets.fr/reservation/)