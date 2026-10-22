---
title: Présentation de Grammeal
image: "@assets/docs/projets/grammeal-logo.png"
imageAlt: "Logo Grammeal"
pubDate: 2026-10-22
author: [mathieu-escabias]
---

### Grammeal — Le frigo connecté qui sert des repas dans les salles de sport

Scanner un QR code, choisir son repas, le prendre dans le frigo, le manger. Quatre gestes, zéro friction. Derrière cette simplicité apparente se cache un des projets les plus techniques de mon parcours.

---

### Présentation

Grammeal est un service imaginé par **Xavier** et **Sofian**, deux jeunes entrepreneurs dynamiques. Leur idée : installer des frigos réfrigérés directement dans des salles de sport, remplis de repas spécialement conçus pour les sportifs, **pesés au gramme près** et prêts à consommer.

Pas de caisse, pas d'attente, pas de personnel à mobiliser. Le client se sert, le site gère le reste.

Ce projet a été réalisé en collaboration avec **Lory Mattolini**, directrice artistique, qui a conçu l'intégralité de la charte graphique du site.

---

### Le principe : un parcours en quatre étapes

1. **Scanner** le QR code affiché sur le frigo de la salle
2. **Choisir** son repas sur la boutique en ligne
3. **Prendre** le repas dans le frigo
4. **Manger**

Tout l'enjeu du site est de rendre ce parcours évident, y compris pour quelqu'un qui n'a jamais utilisé le service et qui a trente secondes devant lui entre deux séries.

---

### Un tunnel de paiement pensé pour ne perdre personne

Le but était clair dès le départ : concevoir le **tunnel de paiement le plus simple possible**. Un client en tenue de sport, le téléphone à la main, ne veut pas remplir dix champs ni lire des paragraphes d'informations.

Chaque étape inutile a été retirée, chaque information superflue masquée. Le visiteur voit ce dont il a besoin, au moment où il en a besoin, et rien d'autre. C'est un travail de soustraction autant que de construction.

---

### La direction artistique de Lory

Travailler avec une directrice artistique change la nature d'un projet. Lory a posé une **charte graphique complète** : identité visuelle, couleurs, typographies, ambiance. Le site respire l'énergie et la fraîcheur du public visé, tout en restant lisible et clair sur mobile, où se jouent l'essentiel des commandes.

Arriver sur le développement avec une direction artistique solide, c'est pouvoir se concentrer sur l'essentiel : que tout fonctionne, et que tout soit cohérent.

---

### Les défis techniques

Deux points ont demandé un vrai travail de configuration :

- **La gestion multiboutique** : le site est construit sur PrestaShop avec le mode multiboutique, qui permet à Xavier et Sofian d'opérer dans plusieurs salles de sport différentes. Chaque salle a sa propre boutique, son propre stock, son propre QR code, tout en étant administrée depuis une interface commune.
- **La gestion des QR codes** : faire correspondre chaque QR code à la bonne boutique, de façon fiable et sans erreur possible pour le client, a été particulièrement délicat à mettre en place.

Ces deux éléments sont difficiles à configurer individuellement, et encore plus lorsqu'ils doivent fonctionner ensemble sans faille.

---

### Un module de gestion de stock sur mesure

Pour répondre à leur fonctionnement quotidien, j'ai développé un **module personnalisé de gestion de stock**.

Le rythme de Xavier et Sofian est simple : ils préparent les repas le matin, les mettent dans les frigos, et veulent savoir le soir ce qui a été commandé ou non. Le module leur permet de faire tout cela depuis **une seule et même interface** :

- Renseigner en quelques clics les produits préparés le matin
- Visualiser en fin de journée ce qui a été commandé et ce qui reste
- Piloter plusieurs salles sans jongler entre plusieurs écrans

Un outil taillé pour leur quotidien, pas un module générique qu'on adapte tant bien que mal.

---

### Mise en place technique

- Site **PrestaShop** avec configuration **multiboutique**
- Système de **QR codes** reliés à chaque boutique
- Module de **gestion de stock développé sur mesure**
- Tunnel de commande **simplifié** et optimisé pour le mobile
- Charte graphique complète par **Lory Mattolini**

---

### Retour personnel

Grammeal m'a rappelé que la simplicité côté client se paie en complexité côté développeur. Plus le parcours est fluide pour l'utilisateur, plus le travail en coulisses est rigoureux : multiboutique, QR codes, stock en temps réel. Le client ne voit rien de tout ça, et c'est exactement le but.

C'est aussi un plaisir de travailler avec Xavier et Sofian, deux entrepreneurs dynamiques, qui savent ce qu'ils veulent et font avancer leur projet avec énergie.

---

### Conclusion

Grammeal, c'est la rencontre entre un concept malin, une direction artistique soignée et une mécanique technique exigeante. Le résultat : un service qui tient en quatre gestes pour l'utilisateur, et en beaucoup de réflexion pour ceux qui l'ont construit.

Visitez le site : [grammeal.fr](https://www.grammeal.fr/)
