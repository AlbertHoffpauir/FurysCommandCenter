![Fury's Command Center](docs/images/banner.png)

# Fury's Command Center

[English](README.md) | [Deutsch](README.de.md) | **Français** | [Español](README.es.md) | [Русский](README.ru.md) | [日本語](README.jp.md) | [简体中文](README.zh.md)

**Site web :** guides, vidéos et nouveautés. [toolset.furyous.me](https://toolset.furyous.me/addons/commandcenter.html) (en anglais)

*Traduction automatique du README anglais. En cas de différence, l'original anglais fait foi. L'addon affiche ses textes dans la langue de votre client de jeu.*

**Mention IA :** Le code de cet addon a été écrit avec l'aide de l'IA, selon mes plans et mes indications. Je teste chaque version en jeu dans mes propres guildes avant sa sortie, et j'en assure la maintenance.

<!-- md-only -->
**Tous les addons de Fury au même endroit, et ce qui vous attend en un coup d'œil.**
<!-- /md-only -->

Des candidatures de guilde en attente, des alertes de banque, des commandes encore ouvertes, un sac presque plein : comment tout voir sans ouvrir cinq fenêtres ? Le Command Center réunit tout sur une petite barre d'icônes et une fenêtre. Cliquez sur une icône et le bon addon s'ouvre, directement au bon endroit.

Il fonctionne avec tous les addons de Fury que vous avez. Les addons de Fury fonctionnent aussi très bien sans lui.

**Vidéo tutoriel :** voyez comment tout fonctionne dans ma vidéo. [La regarder sur YouTube](https://youtube.com/live/1C1KLd0rbt4) (en anglais).

## Ce qu'il vous faut

Il vous faut deux petites bibliothèques. Elles sont gratuites, et l'addon ne se charge pas sans elles. Cherchez chacune dans Minion et installez-la.

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html) (version 43 ou plus récente). Elle crée la page de paramètres.
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html) (2026.12.29.08 ou plus récente). Elle contient l'apparence, les fenêtres contextuelles et les fenêtres de réglages que partagent tous les addons Fury.

L'addon est conçu pour clavier et souris. Il n'est ni prévu ni testé pour le mode manette.

## Vos cinq premières minutes

1. Installez l'addon et les deux bibliothèques, puis lancez le jeu.
2. Connectez-vous. La barre est en haut de l'écran. Elle y reste pendant que vous jouez et se cache en combat.
3. Tapez `/fury` dans la discussion et appuyez sur Entrée. La fenêtre s'ouvre.
4. La première fois, le guide **Commencer ici** s'ouvre aussi. Suivez-le. Il prend environ deux minutes.
5. Faites glisser la barre par sa ligne violette où vous voulez.

La barre est activée dès le départ. Installer le Command Center, c'est choisir de l'avoir. Si vous avez d'autres addons de Fury, leurs tuiles les plus importantes sont aussi sur la barre dès le départ. Les tuiles du Command Center lui-même, toutes les autres tuiles et la boîte de réception démarrent désactivées.

## Le guide « Commencer ici »

Commencer ici est un petit guide avec les vrais interrupteurs de l'addon. Ce que vous réglez dans le guide est vraiment réglé. Il a 6 étapes et prend environ 2 minutes.

- Il s'ouvre tout seul la première fois que vous ouvrez la fenêtre.
- **Retour**, **Suivant** et **Passer** sont en bas. **Passer** ferme le guide pour de bon, le X seulement pour l'instant. Cliquez sur un point pour aller à une étape.
- Les interrupteurs marqués **(conseillé)** ne sont qu'une suggestion. Ils restent désactivés tant que vous ne cliquez pas dessus.
- La dernière étape montre ce qui est activé et ce qui ne l'est pas.
- La première et la dernière étape ont un bouton pour la vidéo d'introduction.
- Envie de le revoir ? Cliquez sur **Commencer ici** dans la barre de titre de la fenêtre, ou tapez `/fury start`.

Les 6 étapes :

1. **Bienvenue dans Fury's Command Center** : Une petite barre d'icônes montre ce qui vous attend. Cliquez sur une icône et vous y êtes.
2. **Essayez une tuile** : Une tuile compte une chose qui vous attend, comme du courrier ou un sac plein.
3. **Votre barre, à votre façon** : Choisissez quand la barre s'affiche et où elle se place.
4. **Choisissez vos tuiles** : Activez les tuiles qui comptent pour vous. Certaines sont déjà activées.
5. **La grande fenêtre** : Tapez /fury pour voir tout ce qui vous attend, dans une seule liste.
6. **C'est prêt** : Bon travail. Voici où vous en êtes.

## La barre

La barre est une petite rangée d'icônes que vous pouvez placer n'importe où à l'écran, en ligne ou en colonne. Vos addons de Fury y sont de A à Z. Chaque icône s'appelle une **tuile**. Une tuile compte une chose qui vous attend.

- **Laissez la souris** sur une tuile pour voir ce qu'elle compte.
- **Clic gauche** sur une tuile : son addon s'ouvre, directement au bon endroit.
- **Clic droit** sur une tuile : les paramètres de cet addon s'ouvrent.
- **Shift+clic** sur une tuile : un petit menu. Les choix en plus de la tuile, « Masquer jusqu'au prochain changement », la retirer de la barre, et les options de la barre.
- **Clic droit sur l'icône du Command Center** (la première) pour le menu rapide de la barre : la verrouiller, rangée ou colonne, une icône par addon, la masquer.
- Une tuile sans rien à faire est grisée. Une tuile avec un nombre vous attend.
- Un addon sans tuile sur la barre peut avoir un simple bouton à la place, pour l'ouvrir quand même depuis là.
- Faites glisser la barre par sa ligne violette. Verrouillez-la quand elle est bien placée.
- Elle reste à l'écran pendant que vous jouez et se cache en combat. Vous pouvez changer les deux.

**Masquer jusqu'au prochain changement.** Vous avez vu un nombre et vous ne voulez pas vous en occuper maintenant ? Faites Shift+clic sur la tuile et choisissez **Masquer jusqu'au prochain changement**. La tuile reste masquée jusqu'à ce que son nombre change. Vous pouvez faire de même par un clic droit sur une ligne sous « Vous attend » dans la fenêtre. **Réafficher les tuiles masquées** se trouve dans le menu rapide de la barre.

**Une icône par addon (optionnel).** Au lieu d'une icône par tuile, la barre peut montrer une icône par addon de Fury, avec le nombre de choses qui vous attendent. Un addon avec quelque chose d'urgent reçoit un anneau et un « ! ». Laissez la souris sur une icône pour voir sa liste, chaque ligne avec son bouton. **Écrire en toutes lettres l'élément du haut** écrit la chose la plus urgente au bout de la rangée. Les deux démarrent désactivés.

## La fenêtre

Tapez `/fury`, ou cliquez sur l'icône du Command Center sur la barre. Tirez un bord pour la redimensionner. Elle a trois onglets.

- **Passerelle :** tout ce qui vous attend, de chaque addon de Fury, dans une seule liste. Le plus urgent d'abord, marqué Urgent ou À faire avec un mot et une icône. Chaque ligne a un bouton qui vous mène au bon endroit. En dessous, **Bon à savoir** liste les tuiles qui ne font qu'informer. À côté, **À venir** montre les 7 prochains jours : réinitialisations, changement des marchands de guilde, recherche et équitation sur ce personnage. En haut : votre or, sac, banque et minuteurs de réinitialisation. Et une ligne qui dit ce qui est nouveau depuis votre dernier passage.
- **Addons :** une carte pour chaque addon de Fury que vous avez. Chaque ligne dit ce qu'il surveille, avec son nombre en couleur, comme « 2 candidatures en attente » ou « 4 commandes ouvertes sur 2 personnages ». En haut : « Tout va bien » ou combien vous attendent. Petits liens Ouvrir et Réglages. Sous les cartes : les addons de Fury que vous n'avez pas encore, chacun avec un bouton vers sa page ESOUI.
- **Boîte de réception :** ce qui s'est passé pendant que vous ne regardiez pas. Voir plus bas.

## Ce que montrent les tuiles

Chaque addon ajoute ses propres tuiles. Les tuiles marquées « dès le départ » sont activées dès l'installation. Toutes les autres démarrent désactivées. Activez ou désactivez les tuiles dans les réglages du Command Center > Tuiles, dans la boîte au nom de l'addon, ou à l'étape 4 du guide Commencer ici.

- **Intégrées (aucun autre addon nécessaire) :** sac presque plein, équipement à réparer, charge d'arme faible, courrier non lu, monnaie proche du plafond, leçon d'équitation prête et points de compétence à dépenser. Les sept démarrent désactivées. La place dans le sac est retirée tant que Fury's Inventory Toolset est installé, et l'équitation et les points de compétence tant que Fury's Character Toolset l'est, pour que rien ne s'affiche deux fois.
- **Fury's Account Sync :** comptes désynchronisés (dès le départ), et date de la dernière synchronisation.
- **Fury's Character Toolset :** commandes ouvertes aujourd'hui (dès le départ), défis journaliers restants, et Prêt pour vous : emplacements de recherche libres, leçons d'équitation, récompenses quotidiennes, points de compétence à dépenser et hebdomadaires restantes.
- **Fury's Guild Toolset :** candidatures en attente, nouvelles alertes de banque, avertissement ou rétrogradation à faire, nouveaux « bank hoppers », actions automatiques à vérifier et enchères de marchand non placées (tous dès le départ). Aussi banques de guilde, membres inactifs, joueur surveillé arrivé, tombola, anniversaires en attente et ventes au marchand cette semaine.
- **Fury's Inventory Toolset :** peu de place dans le sac ou la banque, matériaux qui baissent, or sur tous les personnages et annonces qui finissent bientôt.
- **Fury's Quality of Life :** Quality of Life vous attend, et journal de combat activé.
- **Fury's Tank Toolset :** résistance au-delà du plafond.

## La boîte de réception (optionnelle)

Les tuiles comptent ce qui vous attend maintenant. La boîte de réception garde la liste de ce qui s'est passé pendant que vous ne regardiez pas : une rétrogradation automatique, un joueur surveillé qui arrive, une recherche terminée. L'icône du Command Center sur la barre montre combien sont non lus. Les lignes sont gardées 14 jours, au plus 100. Activez-la dans les réglages du Command Center > Boîte de réception, ou dans le guide « Commencer ici ». Ouvrez-la avec `/fury inbox`.

## Mode furtif (optionnel)

Pour les cours, les streams et le partage d'écran. Un interrupteur fait écrire à chaque addon de Fury les comptes et personnages de votre liste comme « Hidden », et l'or en points. Un badge « Stealth on » s'affiche tant qu'il est activé.

1. Ouvrez les réglages du Command Center > Mode furtif.
2. Tapez les comptes et personnages à cacher dans la zone, un par ligne.
3. Activez-le avec l'interrupteur, avec `/fury stealth`, avec sa touche, ou avec le bouton furtif sur la barre (activez ce bouton dans la même boîte).

Il ne concerne que les addons de Fury. Il ne peut pas cacher les écrans du jeu (liste de guilde, liste d'amis, courrier, choix du personnage, liste des addons et des raccourcis), les addons d'autres auteurs, votre discussion ou les programmes hors du jeu. Vérifiez-les vous-même avant de partager votre écran.

## Paramètres

Ouvrez-les avec l'engrenage de la fenêtre, ou Réglages > Extensions > Fury's Command Center, ou `/fury settings`. Chaque partie a sa boîte. Cliquez sur une boîte pour l'ouvrir.

- **La barre :** l'afficher, l'afficher sans le curseur, la cacher en combat, boutons pour les addons sans tuile, une icône par addon, écrire l'élément du haut en toutes lettres, cacher les tuiles vides, ligne ou colonne, icônes plus grandes, la verrouiller et réinitialiser sa place.
- **Dates et heures :** une horloge sur 24 heures pour tous les addons de Fury.
- **Boîte de réception :** garder les messages de vos addons de Fury, et ouvrir la boîte.
- **Mode furtif :** l'interrupteur, les noms à cacher, cacher l'or, et le bouton de la barre.
- **Messages de discussion :** combien de lignes les addons de Fury écrivent : Tout, Important seulement, ou Aucune.
- **Thème :** Thème Fury ou Thème ESO, pour tous vos addons de Fury ou seulement celui-ci. Un changement s'affiche après un rechargement ; l'addon demande d'abord.
- **Tuiles :** une boîte pour les tuiles intégrées, et une boîte pour chaque addon de Fury que vous avez.

Les paramètres sont enregistrés une fois pour tout le PC, dans `SavedVariables/FurysCommandCenter.lua`.

## Commandes et touches

`/fcc` fait la même chose que `/fury`.

- `/fury` ouvre ou ferme le Command Center sur le dernier onglet utilisé
- `/fury start` le guide « Commencer ici »
- `/fury bridge`, `/fury addons`, `/fury inbox` ouvrent cet onglet
- `/fury strip` affiche ou cache la barre
- `/fury stealth` active ou désactive le mode furtif
- `/fury settings` la page de paramètres
- `/fury demo` quatre tuiles d'essai sur la barre, pour tester. Elles disparaissent après un rechargement. Le guide Commencer ici a un bouton pour cela.

**Touches :** appuyez sur Échap, cliquez sur **Commandes**, puis sur **Fury's Addons**. Sous **Fury's Addons**, il y a une touche pour la fenêtre, une pour la barre et une pour le mode furtif. Elles démarrent sans touche.

## Questions

**Comment déplacer la barre ?** Faites glisser sa ligne violette. Clic droit sur l'icône du Command Center (la première) pour les options de la barre : la verrouiller, en faire une colonne, ou la cacher.

**Une tuile affiche 0 et est grisée.** Rien ne vous y attend. Activez **Masquer les tuiles sans rien à montrer** dans les réglages du Command Center > La barre si vous préférez ne pas la voir.

**Une tuile a disparu et je ne l'ai pas désactivée.** Vous avez peut-être choisi **Masquer jusqu'au prochain changement**. Elle revient quand son nombre change. Pour la faire revenir tout de suite, faites un clic droit sur l'icône du Command Center et choisissez **Réafficher les tuiles masquées**.

**Je ne vois pas la barre.** Vérifiez que **Afficher la barre** est activé dans les réglages du Command Center > La barre, ou tapez `/fury strip`. Elle se cache en combat tant que **Masquer la barre en combat** est activé. Si **Afficher la barre aussi sans le curseur** est désactivé, elle ne s'affiche que quand le curseur de la souris est visible (ouvrez un menu).

**Je n'ai aucun autre addon de Fury. Est-ce utile ?** Oui. Activez les tuiles intégrées que vous voulez (sac, réparation, charge d'arme, courrier, plafond de monnaie, équitation, points de compétence) à l'étape 4 du guide Commencer ici.

**J'utilisais Fury's Addons Menu.** Le Command Center fait tout ce qu'il faisait, et plus. L'Addons Menu est retiré : vous pouvez le désinstaller.

<!-- md-only -->
## Téléchargements

[ESOUI](https://www.esoui.com/downloads/info5131.html) ou Minion. Pour installer à la main, copiez le dossier `FurysCommandCenter` dans `Documents/Elder Scrolls Online/live/AddOns/`.

## Pour les auteurs d'addons

Cette partie s'adresse aux développeurs et se trouve en entier dans le [README anglais](README.md#for-addon-authors).

## Plus de Fury

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html) : alignez vos autres comptes de ce PC sur votre compte principal : réglages, touches, réglages d'addons et builds.
- [Fury's Addon Test Bench](https://www.esoui.com/downloads/info5329-FurysAddonTestBench.html) (alpha) : pour les auteurs d'addons et les curieux : quel addon provoque des erreurs, et lequel coûte du temps.
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html) : plus de builds que l'arsenal n'a d'emplacements : des variations illimitées de compétences, barres, attributs, équipement et points de champion, chargées avec une liste de contrôle pas à pas.
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html) : chaque personnage sur un seul tableau : lignes de compétences, artisanat, recherche, commandes quotidiennes, bourse et équipement.
- [Fury's DPS Toolset](https://www.esoui.com/downloads/info5271-FurysDPSToolset.html) (bêta) : pour les DPS : une barre de rotation qui montre votre prochaine compétence, une relecture de votre rotation après chaque combat, et deux feuilles qui disent quoi corriger en premier.
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html) : la boîte à outils d'un officier : alertes de banque, rapports sur les membres et l'inactivité, totaux hebdomadaires du marchand, tombolas, inscriptions aux événements et recrutement.
- [Fury's Healer Toolset](https://www.esoui.com/downloads/info5265.html) (bêta) : pour les soigneurs : les bonus de groupe d'un coup d'œil, des alertes pour ce dont le groupe a besoin, et une analyse de chaque combat et de chaque mort.
- [Fury's Inventory Toolset](https://www.esoui.com/downloads/info5099.html) : chaque objet que vous possédez dans une seule liste, sur tous vos personnages, la banque et vos maisons, avec export vers Excel.
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html) : un addon plein de petites aides : des corvées faites pour vous, des alertes à temps, moins de fenêtres de confirmation, vos propres barres et fenêtres, et un chat qui a de la mémoire.
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html) : pour les tanks : un avertissement quand votre cible n'est pas provoquée, une liste de provocations avec minuteurs, une jauge, votre atténuation face aux plafonds, et un bilan complet de chaque combat enregistré.

Tous gratuits sur ESOUI et dans Minion.

<!-- md-only -->
## Licence

Libre d'utilisation et de partage à des fins non commerciales sous la PolyForm Noncommercial License 1.0.0 (voir [LICENSE](LICENSE)). La vente, ou tout autre usage commercial, nécessite une licence séparée de l'auteur.

Les rapports de bugs et les idées sont les bienvenus dans les issues ici.
<!-- /md-only -->

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
