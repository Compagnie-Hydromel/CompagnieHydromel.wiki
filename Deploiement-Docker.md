# Déploiement Docker

Le `Dockerfile` à la racine construit l’interface React et les dépendances Python
dans des étapes séparées. L’image finale contient les bots, le web compilé,
FFmpeg, libopus et Node.js. Elle utilise Python 3.13, Node 22 et l’utilisateur
**10001:10001**. La plateforme publiée est `linux/amd64`.

Les fichiers exécutables restent dans
[deploy/docker/](https://github.com/Compagnie-Hydromel/CompagnieHydromel/tree/main/deploy/docker).
Toutes les commandes ci-dessous se lancent **depuis la racine du dépôt applicatif**
avec Docker et Docker Compose disponibles.

## 1. Préparer la configuration

```bash
cp deploy/docker/.env.example deploy/docker/.env
```

Renseigner les trois tokens Discord, `APP_URL`, `SESSION_SECRET_KEY` et les quatre
jetons `BUS_*_TOKEN`. Générer chaque secret séparément avec `openssl rand -hex 32`.
Activer les intents Discord requis, comme indiqué dans [Configuration](Configuration).
Si un déploiement existe déjà, déplacer son fichier de configuration dans
`deploy/docker/.env` en conservant ses secrets.

Compose utilise automatiquement `BUS_URL=ws://webserver:8000/api/internal/bus`.
Le client Discord du web utilise Barman par défaut, avec les commandes désactivées.
La musique utilise yt-dlp et FFmpeg ; aucun service Lavalink n’est nécessaire.

## 2. Construire et démarrer avec SQLite

```bash
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml up -d --build
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml ps -a
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml logs -f
```

Le service ponctuel `migrate` doit sortir avec le code **0** avant le démarrage de
Barman, Ménestrel, Archiveuse et du web. Tous utilisent la même image, mais des
processus séparés. Ouvrir `http://localhost:8000`, puis utiliser `/web` sur Discord
pour se connecter. Le healthcheck web appelle `/api/openapi.json` ; il ne vérifie
pas la connexion Discord ni le fonctionnement du bus.

Le port est publié sur la boucle locale de l’hôte par défaut. Pour l’accès distant,
placer un reverse proxy HTTPS devant le web et adapter `APP_URL`. Garder
`/api/internal/bus` inaccessible depuis le proxy public. Les composants doivent
pouvoir joindre Discord en sortie, y compris en UDP pour la voix.

## 3. Variante MariaDB

Définir des valeurs fortes et distinctes pour `DB_PASSWORD` et
`MARIADB_ROOT_PASSWORD`, puis utiliser la surcharge **dès le premier démarrage** :

```bash
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml -f deploy/docker/compose.mariadb.yml up -d --build
```

MariaDB reste sur le réseau interne Compose. Les migrations attendent son
healthcheck. **Conserver les deux options `-f` dans toutes les commandes suivantes**,
y compris `logs`, `down`, `pull`, `run` et `up`.

Le changement de `DB_TYPE` ne convertit pas une base SQLite existante en MariaDB.
Les identifiants initialisent MariaDB seulement si son volume est vide ; modifier
`.env` ne change pas les mots de passe des utilisateurs déjà créés.

## 4. Stockage persistant

| Volume | Contenu |
| --- | --- |
| `hydromel-data` | SQLite, images, pièces jointes, caches et journal SQL dans `/app/storages` |
| `mariadb-data` | Fichiers de MariaDB, avec la surcharge seulement |

Le projet Compose conserve le nom `hydromel` : le déplacement des fichiers
Compose ne change pas les noms de volumes avec la configuration fournie.
Ne pas lancer plusieurs répliques avec l’exemple SQLite. Les uploads doivent
rester accessibles aux bots et au web, quel que soit le moteur de base.

Le journal applicatif `log.txt` reste dans la couche de chaque conteneur ;
`docker compose logs` récupère aussi la sortie console. Pour le rendre persistant,
définir par exemple `LOG_FILE=/app/storages/application.log`.
Les bind mounts personnalisés doivent être accessibles en écriture à l’UID/GID
10001:10001. Voir [Exploitation et sauvegardes](Exploitation-et-sauvegardes).

## 5. Utiliser une image publiée

`HYDROMEL_IMAGE` choisit l’image ; l’exemple utilise
`ghcr.io/compagnie-hydromel/compagniehydromel:latest`.
Préférer une version identifiée ou un digest en production.

```bash
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml pull
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml up -d --no-build
```

Le package GHCR doit être public pour un téléchargement anonyme ; sinon utiliser
`docker login ghcr.io` avec un compte autorisé à lire le package.

Le workflow de publication définit les règles suivantes :

| Déclencheur | Publication |
| --- | --- |
| Push sur `main` | `latest` et `sha-<commit>` |
| Tag Git, par exemple `v1.2.3` | Tag correspondant et `sha-<commit>`, sans remplacer `latest` |
| Pull request | Construction seulement |
| Exécution manuelle | Image du commit ; `latest` si la référence est `main` |

Les Actions du dépôt doivent pouvoir écrire les packages. Les dépendances Git
suivent les références de `requirements.txt`, dont MIWOS `main` : reconstruire une
ancienne révision ne garantit pas les mêmes dépendances qu’à sa première construction.

## 6. Mettre à jour

Sauvegarder les données et identifier l’image précédente avant la mise à jour.
Arrêter les services, télécharger l’image, puis recréer les services pour rejouer
le service de migrations avant les bots :

```bash
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml down
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml pull
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml up -d --no-build
```

`down` sans `-v` préserve les volumes. **`down -v` supprime les données persistantes.**
Pour une construction locale, remplacer le téléchargement et le démarrage sans
construction par `up -d --build` après mise à jour du code.

## 7. Commandes d’administration

Après les migrations :

```bash
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml run --rm --no-deps webserver superadmin add 123456789012345678
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yml run --rm --no-deps webserver superadmin list
```

L’entrypoint contient déjà `python3 bot.py` : passer seulement la sous-commande.
`--no-deps` suppose que la base MariaDB, si utilisée, tourne déjà.
Ne pas lancer de migration manuelle pendant que des services écrivent dans la base.

## 8. Vérifier les exemples sans secrets réels

```bash
HYDROMEL_ENV_FILE=.env.example docker compose --env-file deploy/docker/.env.example -f deploy/docker/compose.yml config --quiet
HYDROMEL_ENV_FILE=.env.example docker compose --env-file deploy/docker/.env.example -f deploy/docker/compose.yml -f deploy/docker/compose.mariadb.yml config --quiet
```

`--env-file` fournit les valeurs d’interpolation de Compose ; `HYDROMEL_ENV_FILE`
choisit aussi l’exemple pour l’environnement des services. La CI utilise les deux
afin de valider les configurations sans fichier privé `.env`.
