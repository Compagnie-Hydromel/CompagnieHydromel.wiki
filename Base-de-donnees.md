# Base de données

Le projet utilise **MIWOS** pour les modèles, associations et migrations.
La configuration est initialisée par `libs/databases/bootstrap.py` et les modèles
sont chargés avant les sous-commandes CLI.

## Choisir un moteur

**SQLite** convient à une installation simple : définir `DB_TYPE=sqlite` et un
chemin `DB_NAME`, par exemple `storages/development.sqlite3`. Le répertoire parent
est créé si nécessaire. Les services doivent accéder au même fichier, et les
écritures concurrentes restent soumises aux limites SQLite.

**MariaDB** utilise `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` et `DB_PASSWORD`.
Créer une base accessible à l’utilisateur de l’application avant les migrations,
ou utiliser la surcharge [Docker](Deploiement-Docker), qui initialise le serveur.
Changer le moteur ne transfère pas les données existantes.

## Modèles principaux

| Modèle / table | Données et périmètre |
| --- | --- |
| `User` / `users` | Identité Discord globale et droit `is_superadmin` |
| `Guild` / `guilds` | Identité Discord du serveur et réglages communs |
| `GuildUser` / `guildusers` | Lien utilisateur-serveur, niveau, XP, points mensuels, smartpoints, profil et droits enregistrés |
| `Role` / `roles` | Règles de niveau ou de réaction d’un serveur |
| `VoiceChannel` / `voicechannels` | Salons de la bannière et positions |
| `Wallpaper` / `wallpapers` | Fonds de profil rattachés aux serveurs |
| `ProfileLayout` / `profilelayouts` | Dispositions de profil, globales pour l’héritage ou rattachées à un serveur |
| `Badge` / `badges` | Catalogue global et associations aux utilisateurs |
| `ScheduledMessage` / `scheduledmessages` | Planification, dernière date d’envoi et chemin de pièce jointe |
| `Radio` / `radios` | Catalogue global de stations avec slug, nom et URL |

Les associations conservent aussi les fonds possédés et les badges attribués.
Les identifiants internes de modèles et les identifiants Discord sont distincts.
La commande `superadmin` prend un ID Discord ; les routes web prennent généralement
un ID interne pour `{guild_id}` ou `{user_id}`.

## Appliquer les migrations

Arrêter les processus qui écrivent, sauvegarder, puis lancer à la racine :

```bash
python3 bot.py migrate
```

| Fichier | Objet |
| --- | --- |
| `20250728134440_create_base_database.py` | Tables initiales et associations |
| `20260923000000_create_scheduled_messages.py` | Messages automatiques et pièces jointes |
| `20261025120000_scope_profile_layouts_to_guilds.py` | Propriété de serveur pour les nouvelles dispositions ; héritage partagé conservé |
| `20261026220000_create_radios.py` | Catalogue radio et stations initiales |

Les sources sont dans
[libs/databases/migrations/](https://github.com/Compagnie-Hydromel/CompagnieHydromel/tree/main/libs/databases/migrations).
Docker Compose exécute automatiquement `migrate` avant les services applicatifs.

## Retour arrière

```bash
python3 bot.py rollback
python3 bot.py rollback 2
```

La première commande annule la dernière migration ; la seconde en annule deux.
**Un rollback peut supprimer des tables et leur contenu.** Le retour arrière du
rattachement des dispositions supprime les dispositions appartenant à des serveurs
avant de retirer la colonne. Celui des radios supprime le catalogue radio.

Préparer le retour arrière à partir du code et d’une sauvegarde compatible,
avec les services arrêtés. Revenir à une ancienne image sans vérifier le schéma
ne constitue pas une restauration complète.

## Fichiers associés

La base référence des images et pièces jointes qui sont stockées séparément.
Une sauvegarde de base seule ne suffit pas pour restaurer les profils, bannières,
badges et messages avec fichiers. Suivre [Exploitation et sauvegardes](Exploitation-et-sauvegardes).
