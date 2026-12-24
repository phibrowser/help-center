---
description: "Trouvez des réponses rapides sur les dispositions de Phi Browser, les Espaces, les Espaces de navigation privée, les favoris, la Split View, la synchronisation, les fonctions d'IA, l'IA privée, Phi Sentinel, Phi Link, les tarifs, la confidentialité et les Sauvegardes Time Machine."
---

# Questions fréquentes

Des réponses rapides aux questions courantes sur Phi Browser, regroupées par thème. Pour la vue d'ensemble et le « pourquoi » derrière la conception de Phi, lisez le [guide](/fr/what-is-phi-browser/). Vous découvrez Phi Browser ? Consultez [Premiers pas](/fr/get-started/).

## Dispositions et navigation

::: details Quels sont les trois modes de disposition ?
Phi propose trois modes qui arbitrent entre espace à l'écran et repères familiers. **Performance** donne le plus de place à la page et regroupe onglets et favoris dans la barre latérale verticale. **Équilibré** conserve la barre latérale mais ajoute une barre d'adresse au-dessus du contenu. **Confortable** est le plus proche d'un navigateur traditionnel, avec les onglets en haut et une barre d'adresse visible. Vous en choisissez un lors du premier démarrage et pouvez en changer à tout moment.
:::

::: details Par quel mode commencer ?
Si vous venez de Chrome ou de Safari, commencez par **Confortable** pour une transition en douceur. Si vous voulez un navigateur moderne à barre latérale avec une barre d'adresse visible, essayez **Équilibré**. Si vous voulez un maximum d'espace pour la page, utilisez **Performance**. Consultez [Passer à Phi](/fr/switching-to-phi/) pour le guide de migration complet.
:::

::: details Pourquoi une barre latérale verticale ?
La plupart des écrans modernes sont larges, pas hauts. L'espace vertical est le premier qui manque quand on lit, écrit ou fait des recherches ; une barre latérale verticale exploite donc mieux la forme des écrans actuels et laisse plus de place à la page elle-même.
:::

## Espaces et Profils

::: details Quelle est la différence entre un Espace et un Profil ?
Un **Espace** est un espace de travail dans la barre latérale, avec son nom, son icône, sa couleur et ses favoris. Un **Profil** est la couche d'isolation en dessous : chaque Profil a ses propres cookies, son historique, ses identifiants et ses extensions. Les Espaces organisent l'apparence et l'usage ; les Profils décident de ce qui reste séparé. Pour une vision complète, consultez [Espaces et Profils](/fr/spaces/) dans le guide.
:::

::: details Un même Profil peut-il porter plusieurs Espaces ?
Oui. Chaque Espace appartient à exactement un Profil, mais un Profil peut porter plusieurs Espaces. Les Espaces qui partagent un Profil partagent les mêmes identifiants. Le partage des onglets épinglés dépend de la portée d'épinglage que vous choisissez. Pour séparer complètement deux Espaces, cookies et comptes connectés compris, donnez-leur des Profils différents.
:::

::: details Comment créer un Espace ?
Créez un Espace depuis la bande des Espaces dans la barre latérale. Donnez-lui un nom et choisissez le Profil auquel il appartient, ou créez à cet endroit un **Nouveau profil** si l'Espace doit être entièrement séparé.
:::

::: details Que se passe-t-il quand je change d'Espace ?
Les onglets, les favoris et le thème de la barre latérale changent pour refléter l'Espace, et Phi met en avant la fenêtre de cet Espace (en en ouvrant une si nécessaire). Les onglets épinglés changent ou restent visibles selon la portée choisie dans **Paramètres → Espaces** : Espace, Profil ou application.
:::

::: details Chaque Espace a-t-il ses propres favoris et son propre thème ?
Oui. Chaque Espace dispose d'un ensemble de favoris indépendant et peut utiliser son propre thème de couleur ou **Suivre le thème global**. Vous pouvez aussi renommer un Espace et changer son icône depuis son menu.
:::

::: details Que sont les Règles d'URL ?
Les Règles d'URL ouvrent les sites correspondants dans un Espace normal, en Navigation privée ou dans Kiosk, quel que soit l'endroit où vous cliquez ou saisissez le lien. Gérez-les dans **Paramètres → Navigation**. Vous pouvez cibler un suffixe de domaine, un domaine exact, un « domaine contenant », ou un hôte plus un préfixe de chemin. Réglez une règle sur **Toujours demander** pour afficher une invite **Ouvrir dans quel Espace ?** au lieu d'un aiguillage silencieux. Quand plusieurs règles correspondent, la plus spécifique l'emporte.
:::

::: details Que se passe-t-il si je supprime un Espace ?
Supprimer un Espace supprime aussi les favoris et les Règles d'URL qui lui appartiennent. Cette action est irréversible. Les onglets épinglés à l'échelle de cet Espace sont également supprimés ; ceux à l'échelle du Profil ou de l'application restent. Le Profil, avec ses cookies, son historique et ses identifiants, n'est pas supprimé quand on retire un Espace. Le dernier Espace restant ne peut pas être supprimé ; consultez la question suivante.
:::

::: details Existe-t-il un Espace par défaut impossible à supprimer ?
Non. N'importe quel Espace peut être supprimé, y compris celui que Phi a créé lors du premier démarrage. La seule règle est que Phi conserve toujours au moins un Espace normal ; **Supprimer** n'est donc pas proposé tant qu'il ne reste qu'un seul Espace. Créez d'abord un autre Espace, puis supprimez celui dont vous ne voulez plus. Les Espaces de navigation privée n'entrent pas dans ce compte ; ils sont fermés, pas supprimés.
:::

::: details En quoi est-ce différent d'Arc et de Dia ?
Phi garde les **Espaces** comme couche visible d'espaces de travail et les **Profils** comme couche d'isolation en dessous. C'est proche du modèle à deux couches d'Arc, tandis que Dia utilise plus directement les profils comme espaces de travail dans des fenêtres séparées. Pour la comparaison complète, consultez [Passer à Phi](/fr/switching-to-phi/).
:::

## Espaces de navigation privée

::: details Qu'est-ce qu'un Espace de navigation privée ?
Un Espace privé dans la barre latérale. Il apparaît dans la bande des Espaces comme n'importe quel autre Espace, mais il repose sur une session en mémoire et rien à son sujet n'est écrit sur le disque. Ouvrez-en un avec **Fichier → Nouvel Espace de navigation privée** ; s'il n'y en a qu'un, il s'appelle **Navigation privée**, et plusieurs ouverts en même temps sont numérotés **Navigation privée 1**, **Navigation privée 2**, et ainsi de suite. Pour une vision complète, consultez [Espaces de navigation privée](/fr/incognito/) dans le guide.
:::

::: details Les Espaces de navigation privée partagent-ils une session entre eux ?
Oui. Tous les Espaces de navigation privée ouverts partagent une même session privée : connectez-vous à un site dans l'un et vous êtes connecté à ce site dans les autres. Cette session est distincte de vos Profils habituels, ainsi que de la classique **Nouvelle fenêtre de navigation privée**, dont la session ne se mélange jamais avec elle.
:::

::: details Qu'est-ce qui est indisponible dans un Espace de navigation privée ?
Les favoris et les onglets épinglés ne sont pas affichés et ne peuvent pas être créés, le chat de l'assistant et le bouton Mémoire sont indisponibles, l'importation de données de navigation est bloquée, et seules les extensions que vous avez autorisées en navigation privée sont actives. Le thème est fixé au style sombre Navigation privée de Phi ; l'icône peut être changée, mais ce choix disparaît avec l'Espace.
:::

::: details Que se passe-t-il quand je ferme un Espace de navigation privée ?
Phi demande **« Cela fermera aussi cet Espace de navigation privée, voulez-vous vraiment continuer ? »** (cochez **Ne plus demander** pour ne plus voir la question), ferme les fenêtres de l'Espace et le retire de la bande des Espaces. Quand la dernière fenêtre d'Espace de navigation privée se ferme, ou quand vous quittez Phi, la session privée partagée est détruite. Les fichiers que vous avez téléchargés restent sur votre Mac.
:::

::: details Les Règles d'URL peuvent-elles envoyer un site vers un Espace de navigation privée ?
Oui. L'éditeur de Règles d'URL propose une cible générique **Navigation privée** aux côtés de vos Espaces habituels et de Kiosk. Une règle ne vise jamais un Espace de navigation privée précis, puisque ceux-ci n'existent que tant qu'ils sont ouverts. Quand une telle règle correspond, Phi utilise un Espace de navigation privée déjà ouvert ou en ouvre un à la demande. L'aiguillage est à sens unique : les règles ne font jamais sortir une navigation d'une session privée vers un Espace normal.
:::

::: details Les extensions fonctionnent-elles dans un Espace de navigation privée ?
Non, sauf si vous les autorisez une par une, comme dans tout navigateur basé sur Chromium. La session privée repose toujours sur votre Profil par défaut ; seules les extensions de ce Profil peuvent donc y fonctionner. Dans une fenêtre du Profil par défaut, choisissez **Gérer les extensions** dans le menu Extensions (ou saisissez `phi://extensions`), ouvrez les **Détails** de l'extension et activez **Autoriser en mode navigation privée**. Les extensions installées sur d'autres Profils n'apparaissent jamais dans un Espace de navigation privée, et il est impossible d'installer de nouvelles extensions depuis une session privée.
:::

::: details Les Espaces de navigation privée sont-ils inclus dans les Sauvegardes Time Machine ?
Non. Les instantanés les excluent entièrement, parce que leurs sessions sont censées disparaître avec leurs fenêtres ; restaurer une sauvegarde ne ramène donc jamais un Espace de navigation privée.
:::

## Favoris et onglets

::: details Pourquoi les favoris sont-ils différents dans Phi ?
Phi traite les favoris comme une partie de votre espace de travail actif, pas comme une archive cachée que l'on ouvre deux fois par an. Les pages enregistrées restent visibles et accessibles dans la barre latérale au lieu d'être enfouies dans un menu.
:::

::: details Comment fonctionnent les favoris en mode Confortable ?
Le mode Confortable se comporte à peu près comme Chrome. Affichez la barre de favoris avec **Présentation → Toujours afficher la barre de favoris**. Il existe aussi un menu **Favoris** dans la barre des menus, disponible dans tous les modes de disposition.
:::

::: details Comment fonctionnent les favoris en modes Équilibré et Performance ?
Ces modes n'ont pas de barre de favoris traditionnelle. À la place, faites glisser un onglet dans la barre latérale pour l'ajouter aux favoris. La barre latérale devient l'endroit principal où vous organisez vos pages.
:::

::: details Pourquoi les onglets et les favoris partagent-ils la même barre latérale ?
Ce sont les deux facettes d'une même chose : les pages qui comptent pour vous. Les onglets sont ce que vous utilisez maintenant ; les favoris, ce que vous avez enregistré. Les garder ensemble reflète vos allers-retours constants entre ces deux états.
:::

::: details Quelle est la différence entre onglets épinglés et favoris ?
Les onglets épinglés occupent le haut de la barre latérale, pour les pages où vous vivez, comme vos outils préférés ou vos tableaux de bord. Les favoris se placent en dessous et conservent les pages à garder pour plus tard sans les laisser actives.
:::

::: details Que se passe-t-il quand je clique sur un favori ?
Il s'ouvre sur place : l'entrée du favori dans la barre latérale devient son onglet actif au lieu de créer un onglet jetable. Si le favori est déjà ouvert, cliquer dessus active cet onglet plutôt que d'en créer une seconde copie. Fermez la page, et le favori reste dans la barre latérale, prêt à rouvrir.
:::

::: details Les favoris et les onglets épinglés sont-ils propres à chaque Espace ?
Les favoris sont toujours propres à un Espace, et chaque Espace garde son propre ensemble. Les onglets épinglés peuvent être limités à un Espace, partagés entre les Espaces d'un même Profil, ou partagés dans toute l'application. Choisissez la portée dans **Paramètres → Espaces**. **Profil** est la valeur par défaut. Consultez [Favoris et onglets épinglés](/fr/bookmarks/#choose-a-pinned-tab-scope).
:::

::: details Comment épingler ou désépingler un onglet ?
Faites un clic droit sur un onglet et choisissez **Épingler**, ou faites-le glisser dans la grille d'onglets épinglés en haut de la barre latérale. **Désépingler** le renvoie dans la liste des onglets. Vous pouvez réordonner les onglets épinglés en les faisant glisser. Pour garder toute une Split View dans un seul élément épinglé, choisissez **Épingler le Split View**.
:::

::: details Comment ramener un onglet épinglé ou un favori à sa page d'origine ?
Double-cliquez sur l'onglet épinglé, ou cliquez sur la favicon d'un favori ouvert dans un onglet. Pour conserver la page en cours, maintenez **Commande (⌘)** pendant le double-clic sur l'onglet épinglé ou le clic sur la favicon du favori. La page en cours passe dans la liste des onglets comme onglet séparé, et l'onglet épinglé ou le favori revient à son URL d'origine.
:::

::: details Puis-je empêcher les liens des onglets épinglés et des favoris de s'ouvrir dans une vue Peek ?
Oui. Désactivez **Ouvrir automatiquement une vue Peek depuis les onglets épinglés et les favoris** dans **Paramètres → Navigation**. Les liens vers d'autres sites s'ouvrent alors dans de nouveaux onglets, et le clic avec Maj ouvre toujours une vue Peek quand vous en voulez une. Désactivez **Activer la vue Peek** pour couper entièrement la fonctionnalité. Consultez [Vue Peek](/fr/peek/).
:::

::: details Est-ce comparable à Arc ou à Dia ?
Oui. Phi reprend la même grande idée de barre latérale vivante, où les pages enregistrées restent visibles et les pages épinglées occupent le haut, tout en gardant sa propre arborescence de favoris et son propre comportement. Consultez [Passer à Phi](/fr/switching-to-phi/) pour la comparaison de migration et [Favoris et onglets épinglés](/fr/bookmarks/) pour le détail des fonctionnalités.
:::

## Split View et Groupes d'onglets

::: details Comment articuler onglets, Split View et Groupes d'onglets ?
Les onglets sont vos pages du moment. La Split View affiche jusqu'à quatre pages dans une même fenêtre. Les Groupes d'onglets rassemblent des pages liées par projet ou par sujet.
:::

::: details Qu'est-ce que la Split View ?
La Split View affiche de deux à quatre pages côte à côte ou les unes au-dessus des autres. Vous pouvez garder votre brouillon, vos sources et une page de référence sous les yeux pendant que vous rédigez.
:::

::: details Comment créer une Split View ?
Sélectionnez deux à quatre onglets, faites un clic droit sur la sélection et choisissez **Ouvrir en Split View**. Pour partir d'un lien compatible, maintenez la touche Option (⌥) enfoncée et cliquez sur le lien pour l'ouvrir à côté de la page actuelle. Pour ajouter ou redimensionner des volets, consultez la section [Split View](/fr/layouts/#split-view).
:::

::: details Que sont les Groupes d'onglets ?
Les Groupes d'onglets rassemblent des onglets liés dans un groupe nommé : pratique pour un projet, un voyage, un sujet de recherche ou une séance de shopping.
:::

::: details Comment la Split View et les Groupes d'onglets fonctionnent-ils ensemble ?
Ils sont conçus pour se compléter : vous pouvez utiliser la Split View au sein d'un groupe et déplacer des onglets en Split View vers un groupe ou hors d'un groupe, pour garder le travail lié organisé au lieu de le laisser flotter en onglets épars.
:::

::: details L'assistant peut-il comprendre une Split View ou un Groupe d'onglets entier ?
Oui. Lorsque vous discutez depuis une Split View, vous pouvez poser des questions sur les pages qu'elle contient. Vous pouvez aussi joindre un Groupe d'onglets entier pour interroger plusieurs pages liées en même temps.
:::

::: details Les Groupes d'onglets sont-ils la même chose que les favoris ?
Non. Les Groupes d'onglets organisent les pages sur lesquelles vous travaillez activement ; les favoris conservent des pages pour un usage ultérieur.
:::

## Synchronisation

::: details Phi se synchronise-t-il entre plusieurs Mac ?
Oui. Connectez-vous au même compte Phi sur chaque Mac et configurez la synchronisation dans **Paramètres → Synchronisation**. Les Espaces, les Profils, les favoris, les onglets épinglés, les Règles d'URL, les réglages pris en charge et l'historique de navigation de chaque Profil sont synchronisés, chiffrés sur votre Mac avant l'envoi. Les mots de passe, les cookies, la saisie automatique, les onglets ouverts, les raccourcis clavier, la Mémoire et les conversations Phi Chat ne le sont pas ; voir [pourquoi un deuxième Mac ne les a pas](/fr/sync/#missing-shortcuts-and-open-tabs). Si vous choisissez **Utiliser les données de votre compte** lors de l'ajout d'un Mac, Phi supprime d'abord les données Phi propres à ce Mac et les remplace par celles de votre compte. Voir [Synchronisation](/fr/sync/) dans le Guide.
:::

::: details Pourquoi un Mac reste-t-il bloqué sur « La synchronisation ne s'est pas terminée » ?
En général parce qu'il garde des onglets épinglés qu'il ne peut pas placer : sa ligne **Onglets épinglés** dans **Détails** affiche **en suspens** avec un nombre, alors que l'autre Mac indique **À jour**. La cause habituelle est que deux Profils par défaut n'ont pas été associés l'un à l'autre pendant la configuration. Retirer ce Mac de la synchronisation puis le configurer à nouveau règle le problème. Voir [Un Mac ne termine pas la synchronisation](/fr/sync/#held-pinned-tabs).
:::

::: details Que se passe-t-il si je perds mon code de récupération ?
Si vous avez encore un Mac configuré pour la synchronisation, vous pouvez ajouter de nouveaux Mac en les approuvant depuis celui-ci. Le code lui-même n'est affiché qu'une fois, ne nous est jamais envoyé, et ne peut être ni renvoyé, ni remplacé, ni réinitialisé. Si le Mac que vous avez est le seul configuré pour la synchronisation, **Réinitialiser la synchronisation** sur ce Mac supprime les données de synchronisation de votre compte pour que vous puissiez configurer à nouveau la synchronisation avec un nouveau code ; vos données de navigation locales restent. Si vous perdez le code et tous les Mac configurés, plus rien ne peut déverrouiller la copie chiffrée de votre compte. Voir [Code de récupération oublié ?](/fr/sync/#forgot-your-recovery-code) dans le Guide.
:::

::: details Puis-je retirer un Mac que je n'ai plus ?
Pas encore. Chaque Mac se retire lui-même, depuis **Paramètres → Synchronisation**, sous **Suppression**. Un Mac perdu reste sur le compte et continue de recevoir les modifications tant qu'il est connecté. Retirer un Mac ne change pas non plus les clés de chiffrement du compte ; ce que ce Mac avait déjà synchronisé y reste donc. Le dernier Mac que vous avez encore peut lui aussi se retirer : lorsqu'il est le seul Mac configuré pour la synchronisation, la ligne affiche **Réinitialiser la synchronisation**, une option qui supprime aussi les données de synchronisation du compte. Voir [Réinitialiser la synchronisation](/fr/sync/#reset-sync).
:::

## Fonctions d'IA {#ai-features}

::: details L'IA est-elle activée par défaut ?
Oui. Phi est livré avec les fonctions d'IA activées par défaut, parce qu'elles font partie du cœur du produit. Vous pouvez les désactiver si vous préférez un navigateur classique.
:::

::: details Puis-je désactiver toutes les fonctions d'IA ?
Oui, dans **Paramètres → Phi et IA**. Désactiver l'IA ferme vos conversations d'IA et déconnecte tout Connecteur de données externes. Votre Mémoire reste sur votre appareil ; pour l'effacer aussi, utilisez l'option d'effacement de la page Mémoire, et cette suppression est définitive.
:::

::: details Quels sont les principaux composants d'IA ?
Quatre parties, chacune avec un rôle distinct : la **Mémoire**, l'**assistant**, les capacités **agentiques** et les **Browser Skills**.
:::

::: details Qu'est-ce que la Mémoire de Phi ?
La Mémoire de Phi est le système qui construit du contexte à partir de votre navigation au fil du temps, automatiquement et sans configuration manuelle.
:::

::: details Dois-je enregistrer des souvenirs manuellement ?
Non. La Mémoire est automatique. Phi observe les comportements de navigation pertinents et construit le contexte pour vous en arrière-plan.
:::

::: details Où la Mémoire de Phi est-elle stockée ?
Localement, sur votre appareil. La priorité au stockage local est un principe de conception fondamental.
:::

::: details Puis-je voir ou gérer ce que Phi retient ?
Oui. Vous pouvez consulter, gérer et supprimer vos données de mémoire directement dans Phi.
:::

::: details Phi envoie-t-il ma mémoire sur ses serveurs ?
Non. Les données de mémoire restent locales. Des modèles de langage peuvent traiter des tâches, mais votre mémoire personnelle n'est pas envoyée ailleurs pour être stockée ou utilisée pour l'entraînement.
:::

::: details Phi utilise-t-il mes données pour entraîner des modèles d'IA ?
Non. Phi n'utilise ni vos données de mémoire, ni votre contexte de navigation, ni vos interactions avec l'IA pour entraîner des modèles.
:::

::: details Qu'est-ce que l'assistant ?
Le compagnon avec lequel vous interagissez directement dans le navigateur. Vous lui donnez un nom lors du premier démarrage, il génère un avatar assorti, et vous l'appelez ensuite par ce nom : il a ainsi sa propre identité au lieu de ressembler à un chatbot générique.
:::

::: details Comment parler à l'assistant ?
Cliquez sur le bouton **Chat**, situé en bas de la barre latérale en mode Performance et en haut à droite de l'en-tête de page en modes Équilibré et Confortable. Vous pouvez aussi sélectionner du texte sur une page, faire un clic droit et choisir **Demander à [votre assistant] à propos de…** pour l'interroger en contexte. Vous pouvez aussi lui parler dans [Phi Chat](/fr/phi-chat/), sa propre fenêtre.
:::

::: details Qu'est-ce que Phi Chat ?
Votre assistant dans une fenêtre à lui, avec sa propre icône dans le Dock. Il a les mêmes conversations que la barre latérale, et c'est le seul endroit qui affiche les conversations de tous vos Profils, avec la recherche, les catégories et les conversations dans lesquelles vos tâches rendent compte. Ouvrez-le depuis l'icône de Phi Sentinel dans la barre des menus, avec **Ouvrir dans Phi Chat** dans la barre latérale, ou en appuyant trois fois sur Maj (⇧) une fois cette option activée dans **Paramètres → Phi et IA**. Consultez [Phi Chat](/fr/phi-chat/).
:::

::: details Pourquoi une conversation n'apparaît-elle pas dans la barre latérale ?
La barre latérale n'affiche que les conversations du Profil dans lequel vous êtes, plus celles qui n'appartiennent à aucun Profil. Les conversations de vos autres Profils se trouvent dans [Phi Chat](/fr/phi-chat/#conversations-from-every-profile), qui les affiche toutes.
:::

::: details Où vont les résultats des tâches ?
Dans la conversation où vous avez demandé la tâche, sous forme de réponse de l'assistant. La conversation est marquée comme non lue, et la vue **Tâches** de Phi Chat rassemble ces conversations. Consultez [Automatisation et Phi Link](/fr/automation/#tasks-report-back-to-their-conversation).
:::

::: details Que se passe-t-il quand j'atteins la limite d'utilisation ?
Un bandeau au-dessus du champ de message vous prévient et, quand une heure précise est prévue, vous indique quand vous pourrez continuer. D'ici là, vous pouvez continuer à écrire, mais pas envoyer. Consultez [Limites d'utilisation](/fr/ai/#usage-limits).
:::

::: details Que peut faire l'assistant ?
Il peut répondre à des questions, résumer du contenu, expliquer des pages et vous aider dans vos tâches, en s'appuyant sur le contexte de l'onglet actuel, sur votre Mémoire Phi et sur vos données externes connectées.
:::

::: details Que signifie « agentique » ?
Cela signifie que l'IA peut faire plus que répondre à des questions. Elle peut agir dans le navigateur et accomplir des tâches pour vous, de l'action ponctuelle à l'automatisation récurrente.
:::

::: details Que sont les actions à la demande ?
Des tâches que l'assistant effectue quand vous le demandez, comme naviguer entre des pages ou interagir avec des sites web à votre place.
:::

::: details Que sont les tâches planifiées ?
Des automatisations récurrentes qui s'exécutent selon le calendrier que vous définissez, par exemple surveiller le prix d'un produit ou guetter les changements d'une page.
:::

## IA privée {#private-ai}

::: details Qu'est-ce que Phi Cloud ? Est-ce un agent ?
Non. C'est l'assistant qui est l'agent : c'est lui qui décide quoi faire. Phi Cloud est le service d'IA intégré à Phi qui fournit, par défaut, le modèle avec lequel l'assistant réfléchit. Il utilise votre connexion Phi, ne demande aucune clé API et compte dans votre quota d'utilisation. Consultez [L'assistant, Phi Cloud et les fournisseurs d'IA](/fr/private-ai/#assistant-phi-cloud-and-providers).
:::

::: details Quel est le rapport entre Phi Cloud et des fournisseurs d'IA comme Ollama ou OpenAI ?
Ce sont des solutions de rechange pour le même travail. Chaque tâche d'IA, comme Chat ou Tâches web, prend son modèle auprès d'une seule source : Phi Cloud, un modèle local sur votre Mac, ou un fournisseur que vous connectez vous-même. Phi Cloud est la source intégrée par défaut, et les autres sont à configurer vous-même. Consultez [Comparaison des sources](/fr/private-ai/#comparing-sources).
:::

::: details Phi utilisera-t-il le fournisseur d'IA que j'ai ajouté ?
Uniquement pour les tâches que vous lui attribuez, et uniquement tant que l'IA privée est activée. Ajouter un fournisseur ne change rien à lui seul, et toutes les tâches que vous n'avez pas modifiées restent sur Phi Cloud. Consultez [Quand Phi utilise votre fournisseur](/fr/private-ai/#when-phi-uses-your-provider).
:::

::: details L'IA privée garde-t-elle tout sur mon Mac ?
Seulement les tâches qui utilisent un modèle sur votre Mac ou sur votre propre réseau. Une tâche que vous confiez à un fournisseur cloud comme OpenAI part chez ce fournisseur. Par défaut, une tâche dont la source locale cesse de répondre bascule temporairement vers Phi Cloud ; pour l'éviter, choisissez **Suspendre les fonctionnalités d'IA concernées (ne jamais envoyer de données vers le cloud)**. Consultez [Quand une source locale est indisponible](/fr/private-ai/#when-a-local-source-is-unavailable).
:::

::: details De quoi ai-je besoin pour exécuter des modèles sur mon Mac ?
D'un Mac Apple Silicon avec au moins 16 Go de mémoire vive et 10 Go d'espace disque libre. Chat et Tâches web demandent un modèle plus grand, ce qui suppose en pratique 32 Go de mémoire vive ou plus. Consultez [Configuration requise](/fr/private-ai/#requirements) et [Modèles recommandés](/fr/private-ai/#recommended-models).
:::

## Phi Sentinel {#phi-sentinel}

::: details Qu'est-ce que Phi Sentinel ?
Phi Sentinel gère les services d'arrière-plan de Phi sur votre Mac : les services qui exécutent vos tâches, construisent votre Mémoire, indexent vos données connectées et acheminent les requêtes d'IA. Son Runner les démarre, les surveille et les met à jour. Consultez [Phi Sentinel](/fr/sentinel/).
:::

::: details Pourquoi Phi Sentinel est-il séparé du navigateur ?
Pour que les tâches planifiées et les autres services d'arrière-plan continuent de s'exécuter même quand la fenêtre du navigateur est fermée, tout en gardant le navigateur lui-même léger.
:::

::: details Où trouver les paramètres de l'IA privée ?
Dans Phi Chat, sous le bouton des paramètres (roue dentée), choisissez **IA privée**. Depuis le navigateur, allez dans **Paramètres → Phi et IA → Phi Sentinel → IA privée**. Consultez [IA privée](/fr/private-ai/#turning-on-private-ai).
:::

## Phi Link

::: details Qu'est-ce que Phi Link ?
Phi Link relie Phi Browser à Telegram, pour utiliser votre assistant depuis votre téléphone et recevoir des nouvelles de vos tâches quand vous êtes loin de votre Mac.
:::

::: details Comment configurer Phi Link ?
Le bot officiel de Phi Link n'est plus disponible. Créez votre propre bot avec **@BotFather** dans Telegram, puis collez, vérifiez et enregistrez son **Bot Token** dans **Réglages → Phi et IA → Phi Link → Bot Telegram personnalisé**. Ouvrez votre bot dans Telegram et envoyez un message de test. Consultez [le guide de configuration](/fr/automation/#phi-link).
:::

::: details Que peut faire Phi Link ?
Discuter avec votre assistant, recevoir les résultats des exécutions de tâches terminées, et poursuivre vos flux de travail loin du navigateur.
:::

::: details Phi Link utilise-t-il la même identité d'assistant ?
Oui. Vous utilisez votre assistant Phi via votre propre bot Telegram, dont vous pouvez personnaliser le nom et l'avatar.
:::

## Tarifs et disponibilité

::: details Phi est-il gratuit ?
Oui, pour le moment. Phi Browser est actuellement gratuit, utilisation de l'IA comprise, dans certaines limites.
:::

::: details Phi restera-t-il gratuit pour toujours ?
Probablement pas exactement sous cette forme. Une tarification pourra être introduite à l'avenir pour des fonctions avancées.
:::

## Confidentialité et données

::: details Quel est le modèle de confidentialité de Phi ?
Phi Browser repose sur une architecture qui privilégie le local : ce que Phi retient reste sur votre appareil et n'est pas utilisé pour l'entraînement.
:::

::: details Que Phi ne collecte-t-il jamais ?
Phi ne collecte jamais vos données de mémoire, vos interactions avec l'IA ni votre contexte de navigation, et il ne les utilise pas pour l'entraînement.

Phi envoie bien un petit comptage anonyme toujours actif (combien d'installations définissent Phi par défaut, utilisent les Espaces, utilisent les Profils, et le fait qu'un plantage s'est produit), et, tant que l'interrupteur **Contribuer à améliorer les fonctionnalités et les performances de Phi** est activé, des statistiques d'utilisation détaillées et des rapports de plantage. Consultez [ce que Phi envoie](/fr/privacy/#what-phi-does-send).
:::

::: details Mes souvenirs sont-ils stockés localement ?
Oui. Vos données de mémoire vivent sur votre appareil, et vous pouvez les consulter, les gérer et les supprimer.
:::

::: details Phi vend-il mon historique de navigation ou s'en sert-il pour entraîner des modèles ?
Non. Phi n'utilise ni la mémoire issue de votre navigation ni vos interactions avec l'IA pour entraîner des modèles, et il ne vend pas les données issues de votre navigation.
:::

::: details Phi collecte-t-il des statistiques d'utilisation ?
Oui. Tant que l'interrupteur **Contribuer à améliorer les fonctionnalités et les performances de Phi** est activé, Phi envoie des statistiques d'utilisation détaillées et des rapports de plantage à Phinomenon. Dans la plupart des régions, il est activé sauf si vous décochez la case lors de la configuration ; en Europe, il est désactivé au départ. Ces statistiques portent sur le navigateur lui-même : quelles fonctions sont utilisées et comment l'application se comporte. Elles n'incluent jamais les pages que vous visitez, votre Mémoire ni vos conversations d'IA. Lorsque vous êtes connecté, les statistiques et les rapports de plantage portent votre identifiant de compte. Un petit comptage anonyme continue, que l'interrupteur soit activé ou non. Consultez [Confidentialité et vos données](/fr/privacy/#usage-statistics).
:::

::: details Comment désactiver les statistiques d'utilisation ?
Ouvrez `phi://settings` et désactivez **Contribuer à améliorer les fonctionnalités et les performances de Phi** dans la section **Phi et vous**, puis cliquez sur le bouton **Relancer** qui apparaît pour appliquer le changement. Les statistiques d'utilisation détaillées et les rapports de plantage cessent alors d'être envoyés ; seul le petit comptage anonyme continue.
:::

## Sauvegardes Time Machine

::: details Qu'est-ce que la Time Machine de Phi ?
C'est un filet de sécurité de **retour à une version antérieure**. Avant certaines mises à jour majeures, Phi enregistre automatiquement un instantané de la version en cours et de vos données, pour que vous puissiez y revenir si une nouvelle version ne vous convient pas. Pour une vision complète, consultez [Sauvegardes Time Machine](/fr/time-machine/) dans le guide.
:::

::: details Est-ce la fonctionnalité Time Machine d'Apple ?
Non. Elle ne sauvegarde pas votre Mac et n'a aucun lien avec la fonctionnalité macOS du même nom. Elle ne fait que ramener Phi à une version précédente.
:::

::: details Ma navigation est-elle sauvegardée en continu ?
Non. Il ne s'agit pas d'une sauvegarde continue ni planifiée. Un instantané est créé automatiquement et seulement de temps en temps, juste avant une mise à jour plus risquée que d'habitude, et une seule fois par mise à jour de ce type. Pour une sauvegarde que vous contrôlez, utilisez plutôt **Exporter les données utilisateur**.
:::

::: details Que contient un instantané ?
Les données Phi de la version précédente, c'est-à-dire les favoris, les Espaces, les onglets épinglés, les paramètres, la Mémoire et l'état de navigation, plus l'indication de la version de l'application à restaurer. L'application elle-même est téléchargée pendant la restauration ; un retour arrière rétablit donc une configuration cohérente.
:::

::: details Où les instantanés sont-ils stockés ?
Localement, sur votre Mac. Ils ne sont pas envoyés dans le cloud, ne sont pas liés à votre compte et ne peuvent pas être déplacés vers un autre Mac.
:::

::: details Comment revenir à une version précédente ?
Ouvrez le menu **Aide**, choisissez **Sauvegardes Time Machine**, puis choisissez un instantané (classé par version, build et date, comme _Phi 1.6 (590) du 2026.6.11_). Confirmez **Restaurer** ; Phi télécharge la version précédente, remplace l'application actuelle et les données correspondantes, puis se relance. Une connexion internet est nécessaire pendant la restauration. S'il n'y a aucun instantané, le menu affiche **Aucune sauvegarde disponible**.
:::

::: details Quelle différence avec l'exportation de mes données ?
La Time Machine gère automatiquement les retours de version après mise à jour. Pour créer et conserver votre propre sauvegarde, par exemple pour passer sur un nouveau Mac ou garder une copie personnelle, utilisez **Gérer les données utilisateur** dans le menu **Aide** (**Exporter les données utilisateur…** et **Importer les données utilisateur…**).
:::
