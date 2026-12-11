---
description: "Comprenez les favoris vivants de Phi Browser, l'organisation de la barre latérale, les onglets épinglés, leur portée configurable et quand utiliser chacun."
---

# Favoris et onglets épinglés

Dans Phi, la barre latérale est votre espace de travail, et les favoris et les onglets épinglés sont les deux façons de garder les pages qui comptent. Ce chapitre va plus loin que [Dispositions et navigation](/fr/layouts/) sur leur comportement, en commençant par ce qui surprend beaucoup de personnes venant d'un navigateur traditionnel : dans Phi, un favori s'ouvre sur place, comme un onglet.

## Des favoris qui s'ouvrent sur place

Dans un navigateur traditionnel, un favori est un lien inerte : cliquer dessus ouvre toujours un nouvel onglet, et vous finissez avec des doublons de la même page. Phi traite au contraire le favori comme une entrée vivante. Cliquez dessus et il s'ouvre sur place : cette même entrée de la barre latérale devient son onglet actif. Fermez la page et le favori reste exactement là où il était, prêt à s'ouvrir de nouveau. Si le favori est déjà ouvert, cliquer dessus active cet onglet au lieu d'en créer une seconde copie.

C'est l'idée qu'Arc et Dia ont popularisée : la barre latérale contient des choses vivantes, pas une archive à part que vous visitez deux fois par an. Phi suit ce modèle, tout en conservant une vraie arborescence de favoris, dossiers compris, pour que vous gardiez l'organisation qu'offre une archive de favoris.

## Créer et organiser les favoris

- **Créez un favori** en faisant glisser un onglet dans la barre latérale, ou faites un clic droit sur un onglet et choisissez **Ajouter aux favoris** (l'intitulé devient **Ajouter à la barre de favoris** en mode Confortable). Utilisez **Ajouter à un dossier** pour le déposer directement dans un dossier.
- **Organisez avec des dossiers.** Les favoris se rangent dans des dossiers, et vous pouvez créer un sous-dossier avec **Nouveau sous-dossier…**.
- **Enregistrez une Split View comme un seul favori.** Choisissez **Ajouter le Split aux favoris** pour enregistrer toutes les pages de la Split View dans un seul favori. Ouvrez ce favori pour retrouver tous les volets ensemble.
- **Gérez un favori** depuis son menu contextuel : **Copier le lien**, **Renommer…**, **Modifier…**, **Ouvrir dans un nouvel onglet**, **Ouvrir en Split View** et **Supprimer**.

Les favoris sont limités à l'Espace dans lequel vous êtes. Chaque [Espace](/fr/spaces/) garde son propre ensemble, pour que les pages enregistrées d'un Espace professionnel n'encombrent pas un Espace personnel.

## Onglets épinglés

Les onglets épinglés occupent le haut de la barre latérale, en grille, pour la poignée de pages où vous vivez : votre messagerie, un tableau de bord, un outil de projet. Ils sont persistants : un onglet épinglé reste dans la grille même après la fermeture de sa page, et cliquer dessus rouvre la page.

- **Épinglez un onglet** d'un clic droit en choisissant **Épingler**, ou en le faisant glisser dans la grille des épinglés. **Désépingler**, dans le même menu, le renvoie dans la liste des onglets.
- **Réorganisez** les onglets épinglés en les faisant glisser dans la grille.
- **Épinglez une Split View.** Choisissez **Épingler le Split View** pour garder tous les volets dans un seul élément épinglé. **Désépingler la Split View** la remet dans la liste des onglets.

## Aperçu des onglets basé sur le contenu {#content-aware-tab-preview}

Pour voir l'activité récente d'un site pris en charge, survolez son onglet épinglé ou son favori dans la barre latérale, même si l'onglet est fermé. Si vous épinglez une Split View ou l'enregistrez comme favori, l'aperçu montre ses volets. Phi utilise l'URL enregistrée et le compte auquel vous êtes connecté dans le Profil actuel. Cliquez sur un élément de la carte pour l'ouvrir dans cet onglet épinglé ou ce favori.

| Site            | Contenu de la carte                                                                       |
| --------------- | ----------------------------------------------------------------------------------------- |
| Gmail           | Les messages non lus dans la boîte de réception du compte indiqué dans l'URL enregistrée. |
| Google Calendar | Les événements en cours et à venir sur une plage de six heures de la journée en cours.    |
| Linear          | Les tickets ouverts qui vous sont attribués ou que vous avez créés.                       |
| Notion          | Les pages consultées récemment, regroupées par espace de travail.                         |

Lorsque le bouton **+** est disponible, il permet de rédiger un message dans Gmail, de créer un événement dans Google Calendar ou de commencer une nouvelle page dans Notion.

Un point rouge apparaît sur un onglet Gmail épinglé si vous avez reçu au cours de la dernière heure un message encore non lu. Sur un onglet Google Calendar épinglé, il signale un événement qui commence dans l'heure qui vient. Dans la barre latérale, l'activité peut aussi s'afficher sous le titre d'un favori Gmail, Google Calendar ou Linear lorsque ce favori n'est pas sélectionné.

Ouvrez **Paramètres → Avancés → Aperçu des onglets basé sur le contenu** pour choisir les sites dont Phi vérifie l'activité. Les quatre sites sont activés par défaut. Désactivez un site pour que Phi cesse d'y rechercher du contenu pour les aperçus. Pour masquer les points rouges, désactivez **Afficher les points d'activité sur les onglets épinglés**. Dans **Paramètres → Avancés**, le réglage **Afficher une carte d'aperçu au survol d'un onglet** commande séparément les cartes. Si vous le désactivez, l'activité reste visible dans la barre latérale.

## Choisir la portée des onglets épinglés {#choose-a-pinned-tab-scope}

Ouvrez **Paramètres → Espaces**, puis utilisez **Portée des onglets épinglés** pour choisir jusqu'où vos onglets épinglés sont partagés. **Profil** est la valeur par défaut.

| Portée     | Où apparaissent les onglets épinglés                                             |
| ---------- | -------------------------------------------------------------------------------- |
| **Espace** | Chaque Espace a ses propres onglets épinglés.                                    |
| **Profil** | Les Espaces qui utilisent le même Profil partagent leurs onglets épinglés.       |
| **App**    | Les onglets épinglés sont partagés entre tous les Profils et Espaces classiques. |

Les Espaces de navigation privée n'affichent ni n'acceptent jamais d'onglets épinglés, quelle que soit la portée choisie.

Changer de portée déplace aussi vos onglets épinglés existants vers la nouvelle organisation. Quand vous passez à une portée plus étroite, Phi copie les onglets épinglés actuels dans chaque destination existante, et ces copies peuvent ensuite être modifiées indépendamment. Quand vous passez à une portée plus large, Phi fusionne les ensembles existants. Les copies identiques sont regroupées, tandis que les versions différentes sont conservées. Phi affiche une confirmation avant d'appliquer l'un ou l'autre changement.

Les favoris sont toujours limités à un seul Espace. Le réglage des onglets épinglés ne les affecte pas. Voir [Espaces et Profils](/fr/spaces/) pour la façon dont ces couches s'emboîtent.

## Revenir à la page d'origine

Suivre des liens dans un onglet épinglé ou un favori peut l'éloigner de son URL d'origine. Pour revenir, double-cliquez sur l'onglet épinglé, ou cliquez sur l'icône de site (la favicon) d'un favori ouvert comme onglet.

Les liens qui mènent vers un autre site ne déplacent pas l'onglet du tout : Phi les prévisualise dans un panneau flottant, la [vue Peek](/fr/peek/), et le favori ou l'onglet épinglé garde ainsi la page à laquelle il est lié. Si vous préférez que ces liens s'ouvrent dans de nouveaux onglets, désactivez **Ouvrir automatiquement une vue Peek depuis les onglets épinglés et les favoris** dans **Paramètres → Navigation**.

Pour conserver la page actuelle, maintenez **Commande (⌘)** pendant que vous double-cliquez sur l'onglet épinglé ou cliquez sur la favicon du favori. La page actuelle rejoint la liste des onglets comme onglet séparé, et l'onglet épinglé ou le favori revient à son URL d'origine.

## Lequel utiliser ?

Un partage simple des rôles :

- Les **onglets épinglés** sont les pages où vous vivez, toujours en haut, à un clic, et partagées selon la portée Espace, Profil ou App que vous choisissez.
- Les **favoris** sont les pages que vous voulez garder, organisées en dossiers, limitées à un Espace, et ouvertes sur place quand vous en avez besoin.

Si vous venez d'Arc ou de Dia, voir [Passer à Phi](/fr/switching-to-phi/) pour comparer la barre latérale vivante, les favoris et les onglets épinglés de Phi. Pour importer des favoris depuis un autre navigateur ou un fichier, ou pour réexporter les favoris d'un Espace en HTML, voir [Importer et exporter](/fr/import-export/).
