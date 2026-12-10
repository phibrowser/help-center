---
description: "Découvrez quand utiliser une fenêtre Kiosk, comment changer de Profil, déplacer une page dans un Espace, choisir quels liens s'ouvrent dans Kiosk et restaurer une page archivée automatiquement."
---

# Kiosk

Un Kiosk est une fenêtre légère pour une seule page. Il vous permet d'ouvrir un lien à l'écart de vos onglets et de votre barre latérale, de le parcourir, puis de décider s'il a sa place dans l'un de vos Espaces.

Utilisez un Kiosk pour les liens qui peuvent être utiles mais n'ont pas encore mérité de place permanente. Un article venu de Mail, un document venu de Messages ou un lien à vérifier sans interrompre votre travail en cours peuvent tous rester dans leur propre fenêtre. Fermez le Kiosk quand vous avez terminé, ou déplacez la page dans un Espace si vous voulez la garder.

Un Kiosk est temporaire et ne revient pas quand Phi redémarre.

## Ouvrir une page dans Kiosk

Il existe trois façons courantes d'en ouvrir un :

| Où se trouve le lien                            | Que faire                                                                          |
| ----------------------------------------------- | ---------------------------------------------------------------------------------- |
| Sur une page dans Phi                           | Faites un clic droit sur le lien et choisissez **Ouvrir dans Kiosk**.              |
| Sur une page dans Phi, avec le raccourci activé | Maintenez Commande et Option, puis cliquez sur le lien.                            |
| Dans une autre app                              | Activez **Ouvrir les liens externes dans Kiosk** sous **Paramètres → Navigation**. |

Un Kiosk ouvert depuis une page dans Phi utilise le Profil de cette page. Un lien ouvert depuis une autre app utilise votre dernier Profil utilisé.

## Ouvrir Kiosk depuis n'importe quelle app {#open-kiosk-from-any-app}

Appuyez sur **⌘⌥N** pour ouvrir une nouvelle fenêtre Kiosk. Pour utiliser ce raccourci lorsqu'une autre app est active, ouvrez **Paramètres → Navigation → Kiosk** et activez **Ouvrir Kiosk en appuyant sur ⌘⌥N depuis n'importe quelle app**.

Pour changer la combinaison de touches, ouvrez **Paramètres → Raccourcis**, repérez **Nouvelle fenêtre Kiosk** sous **Fichier**, puis définissez le raccourci de votre choix. Le bouton d'activation dans Navigation affiche le raccourci choisi.

## Ouvrir les liens correspondants avec les Règles d'URL

Utilisez une Règle d'URL quand les liens vers un site doivent toujours s'ouvrir dans Kiosk.

1. Ouvrez **Paramètres → Navigation**.
2. Sous **Règles d'URL**, cliquez sur **Gérer les règles d'URL…**.
3. Ajoutez une règle pour le domaine ou l'URL à reconnaître.
4. Choisissez **Kiosk** comme destination.

Les liens qui correspondent à la règle s'ouvrent désormais dans une fenêtre Kiosk. Cela convient bien aux sites que vous voulez garder en dehors de vos Espaces, à moins de décider plus tard d'y déplacer la page.

## Changer de Profil

Le Profil actuel apparaît à gauche de la barre d'adresse.

1. Cliquez sur le nom du Profil.
2. Choisissez un autre Profil dans le menu.

Phi rouvre la page actuelle avec le Profil choisi. Le compte affiché sur le site peut changer, car chaque Profil a ses propres cookies et ses propres sessions connectées. Tout ce que vous n'avez pas encore envoyé sur la page, comme le texte d'un formulaire, peut être perdu au rechargement.

## Ouvrir la page dans un Espace

La commande **Ouvrir dans [Espace]** se trouve à droite de la barre d'outils du Kiosk.

- Cliquez sur la partie principale de la commande, ou appuyez sur **⌘O**, pour déplacer la page dans l'Espace affiché dans la barre d'outils.
- Cliquez sur la flèche, ou appuyez sur **⌘⇧O**, pour ouvrir le menu et choisir un autre Espace.

Ce sont les raccourcis par défaut. Pour les modifier, ouvrez **Paramètres → Raccourcis → Kiosk et Peek** et repérez **Ouvrir Kiosk ou Peek dans l'Espace actuel** et **Afficher le menu « Ouvrir dans » de Kiosk**.

La page devient un onglet normal dans l'Espace sélectionné. La déplacer vers un autre Espace peut recharger la page ; envoyez ou enregistrez donc votre travail d'abord.

## Choisir quand Kiosk s'ouvre

Ouvrez **Paramètres → Navigation**, puis repérez **Kiosk**.

- **Ouvrir les liens externes dans Kiosk** envoie les liens d'apps comme Mail et Messages vers leur propre fenêtre Kiosk. Désactivez-le pour ouvrir ces liens dans une fenêtre Phi normale.
- **Ouvrir Kiosk en cliquant sur un lien avec ⌘⌥ enfoncées** vous laisse maintenir Commande et Option en cliquant sur un lien dans Phi. Désactivez-le si vous ne voulez pas que ce geste ouvre un Kiosk.

Ces réglages ne retirent pas l'élément **Ouvrir dans Kiosk** du menu contextuel d'un lien.

## Archiver automatiquement les fenêtres Kiosk inactives {#automatically-archive-inactive-kiosk-windows}

Ouvrez **Paramètres → Navigation → Kiosk**. Pour **Archiver les fenêtres Kiosk inactives après**, choisissez **1 heure**, **6 heures** ou **12 heures**. La valeur par défaut est **Désactivé**. Ce réglage s'applique à tous les Profils, indépendamment de [l'archivage des onglets](/fr/tab-management/#automatically-archive-inactive-tabs).

Le délai commence lorsque vous passez à une autre fenêtre. Une fenêtre Kiosk qui diffuse du son, utilise le micro ou la caméra, ou partage l'écran reste ouverte tant que cette activité se poursuit. Une fois le délai d'inactivité écoulé, Phi ferme la fenêtre et enregistre la page dans l'Historique de ce Profil.

Pour retrouver la page, ouvrez l'Historique dans le même Profil, sélectionnez **Archivés**, puis **Kiosk** dans le menu des filtres. Faites un clic droit sur l'entrée et choisissez **Restaurer**. La page se rouvre dans un onglet ordinaire d'un Espace.

## Pour continuer

- [Espaces et Profils](/fr/spaces/), comment les espaces de travail et les données de navigation s'articulent.
- [Vue Peek](/fr/peek/), comment prévisualiser un lien sans quitter la page que vous lisez.
- [Espaces de navigation privée](/fr/incognito/), comment naviguer sans conserver historique, cookies ni données de sites.
