# Super administration

Les menus **Utilisateurs**, **Badges** et **Radios** ont une portée globale à
l’application. Ils nécessitent `users.is_superadmin` en base ; la permission
Discord Administrator ne suffit pas.

## Attribuer le droit global

Après avoir appliqué les migrations, lancer depuis la racine du dépôt :

```bash
python3 bot.py superadmin add 123456789012345678
python3 bot.py superadmin list
python3 bot.py superadmin remove 123456789012345678
```

Les nombres désignent des **identifiants Discord d’utilisateurs**, pas les clés
internes de la base. `add` crée le compte applicatif s’il manque ; `remove`
retire seulement le droit et ne supprime pas le compte. Ces commandes ne se
connectent pas à Discord. Aucun endpoint web ne permet de changer ce drapeau.

Avec Docker, utiliser les commandes `run --rm --no-deps webserver superadmin ...`
du guide [Déploiement Docker](Deploiement-Docker). Réserver l’accès au terminal
et au fichier de configuration aux opérateurs de confiance.

## Consulter les utilisateurs

Ouvrir **Super administration → Utilisateurs**. La liste est paginée et permet
de rechercher un identifiant Discord ou un nom disponible dans le cache du bot.
La fiche d’un utilisateur montre ses appartenances enregistrées, son niveau,
son XP, ses points mensuels, ses smartpoints, les permissions stockées et ses badges.

Ces appartenances décrivent les données connues de l’application ; elles ne
garantissent pas une présence actuelle vérifiée sur Discord.
Les corrections de niveau et de solde se font dans **Administration → Membres**
du serveur concerné.

## Gérer les badges

Dans **Badges**, créer un badge avec son nom et une image PNG, JPEG ou WebP,
le renommer, remplacer son image ou le supprimer. Les limites de téléversement
sont **8 Mio et 16 mégapixels**. Les images sont normalisées en **128 × 128**,
avec conservation de la transparence.

Pour attribuer ou retirer un badge, ouvrir la **fiche de l’utilisateur**.
L’attribution concerne un utilisateur applicatif existant. Les badges sont
globaux et peuvent apparaître sur ses profils de plusieurs serveurs.
Supprimer un badge supprime aussi ses attributions.

Les images sont dans `storages/locals/badges/`. Le web et les bots doivent
partager ce répertoire ; l’inclure dans les sauvegardes.

## Gérer le catalogue radio

Dans **Radios** (`/dashboard/superadmin/radios`), ajouter ou modifier une station
avec un nom unique et l’URL HTTP(S) publique de son **flux audio direct**.
Une page de site radio n’est pas une URL de flux.

Le catalogue est commun à tous les serveurs et s’actualise sans redémarrage,
y compris pour l’autocomplétion `/radio`. Le slug est un identifiant stable
généré à la création ; renommer une station conserve son identifiant.
Les utilisateurs choisissent une station du catalogue et ne saisissent pas
d’URL libre dans le lecteur.

Les URL privées, locales ou contenant des identifiants sont refusées.
Choisir des flux et des redirections de confiance : FFmpeg s’y connecte depuis
le réseau du Ménestrel. Supprimer une station la retire des prochains choix.

La migration de création initialise FIP, France Inter, franceinfo, France Culture,
France Musique et Mouv’ une seule fois. Aucune variable `MUSIC_RADIO_URLS` n’est
requise. Voir [Musique](Musique).
