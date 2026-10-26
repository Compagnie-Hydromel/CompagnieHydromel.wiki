# Architecture

La Compagnie de l’Hydromel fonctionne avec quatre processus qui partagent une base
MIWOS et un stockage de fichiers. Le serveur web héberge aussi le hub WebSocket.

```mermaid
flowchart LR
    Discord[Discord] <--> B[Barman]
    Discord <--> A[Archiveuse]
    Discord <--> M[Ménestrel]
    Discord <--> W[Serveur web / client Discord]
    U[Navigateur React] <-->|HTTP / session| W
    B <-->|WebSocket| W
    A <-->|WebSocket| W
    M <-->|WebSocket| W
    B <--> DB[(Base MIWOS)]
    A <--> DB
    M <--> DB
    W <--> DB
    B <--> S[(Stockage partagé)]
    A <--> S
    W <--> S
```

## Responsabilités

| Composant | Entrée | Responsabilités principales |
| --- | --- | --- |
| Barman | `python3 bot.py barman` | Rôles, règlement, bannière, messages automatiques et lien `/web` |
| Archiveuse | `python3 bot.py archiveuse` | Événements de progression, profil Discord et classements |
| Ménestrel | `python3 bot.py menestrel` | Lecteur en mémoire par serveur, extraction des flux et connexion vocale |
| Web | `python3 bot.py webserver` | FastAPI, fichiers React compilés, sessions, administration et hub du bus |

Le web possède son propre client Discord, avec les commandes désactivées. Il
utilise le token désigné par `WEBSERVER_BOT`, Barman par défaut.
Le lecteur musical reste dans le Ménestrel : le web envoie des actions au travers
du bus et ne crée pas un second lecteur.

## Organisation du dépôt

```text
bot.py                     Entrée CLI
commands/                  Démarrage, migrations, tests et superadmin
cogs/barman/               Fonctionnalités Discord de Barman
cogs/archiveuse/           Profils, progression et classements
cogs/menestrel/            Commandes et événements musicaux
libs/communication/        Client, hub et protocole du bus
libs/databases/            Initialisation, modèles, DTO et migrations MIWOS
libs/music/                Services, lecteurs, radios et diagnostics audio
libs/image_factory/        Images de profil et bannières
libs/storages/             Stockage et validation des téléversements
libs/projections/          Données exposées par les contrôleurs
libs/utils/                Permissions et utilitaires partagés
http/bootstrap.py          FastAPI, lifespan et client Discord du web
http/controllers/          Routes HTTP et WebSocket
http/middlewares/          Journalisation et navigation SPA
http/frontend/             Sources React / TypeScript / Vite
http/public/               Interface compilée servie par FastAPI
assets/                    Ressources, notamment les polices
storages/                  Fichiers locaux et caches d’exécution
deploy/docker/             Compose et exemple de configuration
tests/                     Tests unittest
.github/workflows/         Vérifications et construction Docker
```

La documentation détaillée est dans le dépôt Git séparé du wiki.

## Démarrage et dépendances

La CLI charge `.env`. Pour une sous-commande, elle initialise la configuration
MIWOS et charge les modèles avant d’appeler le module correspondant.
Sans argument, elle lance les quatre sous-commandes dans des processus distincts.
Le démarrage normal n’applique pas automatiquement les migrations en local.

Les bots chargent leurs cogs et les cogs communs. Leurs clients de bus se
reconnectent si le hub n’est pas encore disponible. Dans Docker Compose, le
service ponctuel `migrate` doit réussir avant le démarrage des quatre services.

## Données et état temporaire

Les comptes, profils par serveur, configurations, droits globaux et radios
persistent en base. Les images et pièces jointes persistent dans le stockage.
La file musicale est en mémoire : un redémarrage du Ménestrel la perd.
Le bus ne stocke ni les événements ni les appels en attente de rejeu.

La configuration actuelle prévoit **une connexion active par composant** sur le
bus. Elle n’apporte pas de coordination entre plusieurs instances d’un même bot.
MariaDB peut remplacer SQLite pour la base, sans transformer les tâches planifiées
ou le lecteur en services distribués.

## Permissions

Le web identifie l’utilisateur via sa session. Les accès de serveur sont vérifiés
avec Discord ; les droits d’administration dépendent de la permission Discord
Administrator. Les droits de super administration proviennent du compte global
en base. Le bus ajoute une identité de composant et des autorisations d’action ;
chaque action conserve les contrôles métier propres au membre et au serveur.

Voir [API web](API-web), [Communication](Communication) et
[Base de données](Base-de-donnees) pour les détails.
