# Configuration

L’exécution locale charge `.env` à la racine du dépôt. Docker Compose utilise
`deploy/docker/.env`, avec certaines valeurs imposées par le fichier Compose.
Les deux exemples sont dans le
[dépôt applicatif](https://github.com/Compagnie-Hydromel/CompagnieHydromel).

## Applications Discord

Créer une application et un bot pour **Barman**, **Ménestrel** et **Archiveuse**
dans le portail développeur Discord. Conserver un token différent pour chacun,
puis inviter les trois bots sur le serveur de test avec les scopes `bot`
et `applications.commands`.

Le code demande `discord.Intents.all()`. Activer les intents privilégiés
**Presence**, **Server Members** et **Message Content** dans les paramètres Bot
des applications, selon les autorisations accordées à celles-ci.

| Fonction | Permissions Discord à prévoir |
| --- | --- |
| Commandes et messages | Voir les salons, envoyer des messages, intégrer des liens, joindre des fichiers selon la fonction |
| Réactions et règlement | Voir le salon, lire l’historique et ajouter des réactions pour l’initialisation |
| Attribution de rôles | Gérer les rôles ; rôle du bot au-dessus des rôles attribués |
| Bannière vocale | Gérer le serveur ; serveur disposant de la fonction bannière |
| Musique | Voir le salon vocal, se connecter et parler |
| Déplacer des membres | Déplacer des membres |
| Purger un salon | Gérer les messages |

La visibilité des commandes se configure aussi dans les paramètres d’intégration
Discord du serveur. Les contrôles applicatifs restent nécessaires.

## Identité et interface web

| Variable | Rôle / valeur locale de l’exemple |
| --- | --- |
| `BARMAN_TOKEN` | Token Discord de Barman |
| `MENESTREL_TOKEN` | Token Discord du Ménestrel |
| `ARCHIVEUSE_TOKEN` | Token Discord de l’Archiveuse |
| `WEBSERVER_BOT` | Bot utilisé par le client Discord du web ; `BARMAN` par défaut |
| `APP_URL` | URL accessible aux utilisateurs, par exemple `http://127.0.0.1:8000` |
| `WEB_HOST` | Adresse d’écoute locale : `127.0.0.1` |
| `WEB_PORT` | Port HTTP : `8000` |
| `SESSION_SECRET_KEY` | Secret de signature des sessions et des liens de connexion |

Le client Discord du web démarre avec les commandes désactivées. Garder
`WEBSERVER_BOT=BARMAN` pour éviter de partager le token vocal du Ménestrel.
Tous les processus doivent utiliser le même secret de session afin que le lien
généré par `/web` soit accepté par le serveur web.

Générer un secret avec `openssl rand -hex 32`. Répéter la commande pour chaque
secret : une seule valeur recopiée partout ne convient pas au bus.
Ne pas conserver la valeur d’exemple de `SESSION_SECRET_KEY`.

## Bus de communication

| Variable | Rôle |
| --- | --- |
| `BUS_URL` | URL WebSocket du hub ; localement `ws://127.0.0.1:8000/api/internal/bus` |
| `BUS_WEBSERVER_TOKEN` | Secret propre au client web |
| `BUS_BARMAN_TOKEN` | Secret propre à Barman |
| `BUS_MENESTREL_TOKEN` | Secret propre au Ménestrel |
| `BUS_ARCHIVEUSE_TOKEN` | Secret propre à l’Archiveuse |
| `BUS_COMPONENTS` | Extension éventuelle de la liste des composants ; valeur par défaut `webserver,barman,menestrel,archiveuse` |

Ces secrets sont indépendants des tokens Discord. Le hub doit connaître ceux
des composants autorisés. Sans son jeton, un composant démarre sans client de bus ;
les fonctions web qui en dépendent deviennent indisponibles.
Voir [Communication](Communication) pour les actions, événements et limites.

## Base de données

| Variable | Rôle / défaut du code si absente ou vide |
| --- | --- |
| `DB_TYPE` | `sqlite` ou `mariadb` ; défaut `sqlite` |
| `DB_NAME` | Chemin SQLite ou nom MariaDB ; défaut `compagnieHydromel` |
| `DB_HOST` | Hôte MariaDB ; défaut `localhost` |
| `DB_PORT` | Port MariaDB ; défaut `3306` |
| `DB_USER` | Utilisateur MariaDB ; défaut `root` |
| `DB_PASSWORD` | Mot de passe MariaDB ; défaut vide |
| `DB_COLLATION` | Collation ; défaut `utf8mb4_general_ci` |
| `SQL_LOG_FILE` | Journal SQL ; défaut `libs/databases/<DB_TYPE>.sql.log` |

L’exemple `.env.example` sélectionne explicitement MariaDB : le défaut du code
ne remplace pas une valeur déjà renseignée. Tous les services doivent viser
la même base. Les chemins relatifs dépendent du répertoire de lancement.

## Journaux

`LOG_FILE` choisit le journal applicatif. Une valeur vide ou absente utilise
`log.txt`. Les logs sont également écrits dans la console. Le répertoire parent
d’un chemin personnalisé doit déjà exister et être accessible en écriture.

## Variables propres à Docker

| Variable | Rôle |
| --- | --- |
| `HYDROMEL_IMAGE` | Image GHCR et version à utiliser |
| `HYDROMEL_ENV_FILE` | Fichier injecté dans les services, relatif au répertoire Compose ; `.env` par défaut |
| `WEB_BIND_ADDRESS` | Adresse de publication côté hôte ; `127.0.0.1` par défaut |
| `WEB_PUBLISHED_PORT` | Port côté hôte ; `8000` par défaut |
| `MARIADB_ROOT_PASSWORD` | Secret initial de MariaDB avec la surcharge MariaDB |

Compose impose notamment `WEB_HOST=0.0.0.0`, `WEB_PORT=8000`, l’URL interne du bus
et les chemins de stockage. Le port hôte est distinct du port du conteneur.
Voir [Déploiement Docker](Deploiement-Docker).

## Réseau et secrets

Les bots ont besoin de connexions sortantes HTTPS/WebSocket ; la voix utilise
aussi UDP. Pour un accès public, placer le web derrière un reverse proxy HTTPS
et donner cette URL à `APP_URL`. Garder `/api/internal/bus` sur le réseau privé ;
utiliser WSS si les composants communiquent entre machines sur un réseau non fiable.

Conserver `.env` hors de Git et réserver sa lecture aux opérateurs et processus
concernés. Ne pas placer de tokens dans le wiki, une capture d’écran ou une issue.
