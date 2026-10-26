# Guide utilisateur

## Se connecter

1. Sur Discord, utiliser la commande **`/web`** de Barman.
2. Ouvrir le lien reçu en message privé. En message privé avec le bot, la réponse
   contient directement le lien.
3. Choisir le serveur dans le tableau de bord.

Le lien est valable **une minute**. En demander un nouveau s’il expire, et ne pas
le partager : il ouvre une session à votre nom. Les messages privés du serveur
doivent être autorisés pour recevoir la réponse du bot.

Le serveur sélectionné détermine le profil, les smartpoints, les classements et
les réglages affichés. Changer de serveur pour consulter ses autres données.

## Consulter le dashboard

L’accueil montre les salons vocaux et Stage visibles et leurs participants,
ainsi que les dix premiers membres du classement mensuel et du classement de
niveau. Les égalités de niveau utilisent l’XP du niveau en cours.
Les informations se rafraîchissent toutes les **20 secondes** lorsque la page
est visible. La visibilité des salons dépend des permissions du membre et du bot.

Un identifiant Discord peut remplacer un nom si le profil n’est pas disponible
dans le cache du bot.

## Personnaliser le profil

Ouvrir **Profil** dans le dashboard pour :

- changer la couleur du nom et de la barre de progression ;
- choisir une disposition de profil disponible sur le serveur ;
- prévisualiser les fonds proposés ;
- acheter un fond avec ses smartpoints puis sélectionner un fond possédé.

La commande Discord **`/profile`** affiche l’image du profil. La personnalisation
se fait dans le web. Les dispositions et fonds nouvellement créés appartiennent
au serveur concerné ; les anciennes dispositions peuvent être partagées.
Les badges sont attribués par la [super administration](Super-administration).

## Progression et smartpoints

L’Archiveuse attribue des points à partir de l’activité textuelle et vocale.
Le niveau et les smartpoints sont propres à chaque serveur.
Le seuil d’XP du niveau courant vaut `200 × min(niveau, 15)` : par exemple,
200 au niveau 1 et 3 000 à partir du niveau 15.
Un passage de niveau normal donne aussi des smartpoints et peut débloquer un fond.

Consulter le solde avec **`/smartpoint`** ou **`/iq`**. La commande **`/top`**
propose les classements `most active`, `smartpoint` et `monthly active`.
Les administrateurs peuvent corriger un solde, un niveau ou l’XP depuis la page
Membres ; ces modifications manuelles ne donnent pas les récompenses d’un passage
de niveau normal.

## Écouter de la musique

Rejoindre un salon vocal classique, puis utiliser `/play`, `/radio` ou le lecteur
web. La page **Musique** affiche la file complète ; les contrôles compacts sont
aussi présents dans le dashboard. Web et Discord pilotent le même lecteur par
serveur. Voir [Musique](Musique) pour les sources et commandes.

## Accéder aux menus d’administration

**Administration** dépend de la permission Discord Administrator sur le serveur
sélectionné. **Super administration** dépend d’un droit global attribué par
un opérateur depuis le terminal. Ces accès ont des périmètres différents.
Voir [Administration](Administration) et [Super administration](Super-administration).

Pour un lien de connexion expiré, un serveur absent ou une page indisponible,
consulter le [dépannage](Depannage).

Le pied de page de l’accueil et du dashboard propose les liens **GitHub**,
**Wiki** et **Signaler un problème**. Ils ouvrent le dépôt, cette documentation
et les issues du projet dans un nouvel onglet.
