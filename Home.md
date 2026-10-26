# Compagnie de l’Hydromel

Bienvenue dans la documentation de la Compagnie de l’Hydromel. Le projet réunit
trois bots Discord et une application web qui partagent la même base de données
et les mêmes fichiers téléversés.

| Composant | Fonction |
| --- | --- |
| Barman | Administration du serveur, rôles, règlement, messages automatiques et bannière vocale |
| Archiveuse | Profils, progression, smartpoints et classements |
| Ménestrel | Lecture musicale et radios dans les salons vocaux |
| Serveur web | Connexion des membres, dashboard, administration et bus de communication |

## Démarrer

1. Choisir [l’installation locale](Installation) ou le [déploiement Docker](Deploiement-Docker).
2. Préparer les applications Discord et les secrets avec la [configuration](Configuration).
3. Appliquer les [migrations de base de données](Base-de-donnees) avant le démarrage.
4. Utiliser `/web` sur Discord pour ouvrir le dashboard, puis suivre le [guide utilisateur](Guide-utilisateur).

## Utiliser et administrer

- [Guide utilisateur](Guide-utilisateur) : connexion, dashboard, profils et smartpoints.
- [Commandes](Commandes) : commandes du terminal et commandes Discord.
- [Musique](Musique) : sources, radios, file d’attente et contrôles web/Discord.
- [Administration](Administration) : membres, rôles, règlement, messages, bannières, layouts et fonds.
- [Super administration](Super-administration) : droits globaux, utilisateurs, badges et catalogue radio.

## Installer et maintenir

- [Installation](Installation) : environnement Python, interface React et premier lancement.
- [Configuration](Configuration) : variables d’environnement, permissions et accès réseau.
- [Déploiement Docker](Deploiement-Docker) : Compose, SQLite, MariaDB et images GHCR.
- [Base de données](Base-de-donnees) : modèles, migrations et retour arrière.
- [Exploitation et sauvegardes](Exploitation-et-sauvegardes) : mises à jour, données persistantes et restauration.
- [Dépannage](Depannage) : symptômes, vérifications et solutions.

## Développer

- [Architecture](Architecture) : organisation du code et dépendances entre services.
- [Communication](Communication) : bus WebSocket, appels RPC et événements.
- [API web](API-web) : sessions, familles de routes et permissions.
- [Développement](Developpement) : travail local, tests, formatage et contribution au wiki.

## Où modifier la documentation ?

Les guides sont maintenus dans ce wiki, dont le dépôt Git est
`https://github.com/Compagnie-Hydromel/CompagnieHydromel.wiki.git`.
Le [dépôt applicatif](https://github.com/Compagnie-Hydromel/CompagnieHydromel)
conserve le README d’orientation, le code et les fichiers exécutables de déploiement
dans `deploy/docker/`.

La musique actuelle utilise yt-dlp et FFmpeg. L’ancienne page
[Lavalink](Lavalink-server-integration) renvoie vers le guide musical à jour.
