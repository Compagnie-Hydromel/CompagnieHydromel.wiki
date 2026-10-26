# Installation locale

Toutes les commandes de ce guide se lancent à la racine du dépôt applicatif,
sauf les commandes npm, exécutées dans `http/frontend/`.
Pour un serveur avec conteneurs, suivre le [déploiement Docker](Deploiement-Docker).

## Prérequis

- Python **3.13** ; la CI Python utilise 3.13.2 et l’image Docker utilise la branche 3.13.
- Git, pip et le module `venv` ; Git est aussi nécessaire pour installer MIWOS.
- Node.js **22.12+** et npm pour compiler l’interface et résoudre les sources YouTube.
- FFmpeg et libopus pour la voix du Ménestrel, accessibles au processus Python.
- Trois applications Discord avec trois tokens distincts, et un serveur de test.

L’image Docker inclut les dépendances système. Pour une installation locale,
les installer avec le gestionnaire de paquets du système. La liste Python exacte
se trouve dans [requirements.txt](https://github.com/Compagnie-Hydromel/CompagnieHydromel/blob/main/requirements.txt).

## 1. Préparer Python

```bash
git clone https://github.com/Compagnie-Hydromel/CompagnieHydromel.git
cd CompagnieHydromel
python3 -m venv env
source env/bin/activate
python3 -m pip install -r requirements.txt
```

Sous Windows PowerShell, activer l’environnement avec `./env/Scripts/Activate.ps1`.
Vérifier `python3 --version` ; adapter le nom de l’exécutable si le système
l’appelle `python` ou `python3.13`.

## 2. Configurer l’application

```bash
cp .env.example .env
```

Renseigner les trois tokens Discord, `APP_URL`, un `SESSION_SECRET_KEY` aléatoire
et un jeton distinct pour chacun des quatre composants du bus. Suivre la
[configuration](Configuration) pour les applications Discord et les permissions.

Le fichier d’exemple local sélectionne **MariaDB**. Pour commencer avec SQLite,
remplacer les valeurs correspondantes par :

```dotenv
DB_TYPE=sqlite
DB_NAME=storages/development.sqlite3
```

## 3. Initialiser la base

```bash
python3 bot.py migrate
```

Les migrations créent notamment les tables et le catalogue radio initial.
Les refaire à chaque mise à jour avant le redémarrage des services.
Voir [Base de données](Base-de-donnees).

## 4. Compiler le tableau de bord

Dans `http/frontend/` :

```bash
npm ci
npm run build
```

Le résultat est écrit dans `http/public/`, servi par FastAPI.
Revenir à la racine du projet avant de lancer Python. Sans cette compilation,
l’API peut fonctionner alors que le navigateur ne trouve pas l’interface.

Pour le rechargement automatique du frontend, suivre le guide
[Développement](Developpement).

## 5. Démarrer

```bash
python3 bot.py
```

Sans argument, la commande lance **Barman, Ménestrel, Archiveuse et le serveur web**
dans quatre processus. Les sous-commandes permettent de les démarrer séparément :

```bash
python3 bot.py barman
python3 bot.py menestrel
python3 bot.py archiveuse
python3 bot.py webserver
```

Exécuter chaque service dans son propre terminal pour un démarrage séparé.
Le serveur web héberge le bus ; les bots s’y reconnectent automatiquement.
`start` n’est pas une sous-commande exposée : utiliser `python3 bot.py` pour tout lancer.

## 6. Vérifier le premier lancement

1. Attendre les messages de connexion Discord des bots et du client Discord du web.
2. Ouvrir `http://127.0.0.1:8000` avec les valeurs locales par défaut.
3. Exécuter `/web` sur Discord et ouvrir rapidement le lien reçu en message privé.
4. Choisir le serveur, puis vérifier le dashboard et le profil.
5. Pour la musique, rejoindre un salon vocal puis essayer `/play` ou `/radio`.

Pour donner les droits globaux à un opérateur, utiliser la commande
[superadmin](Super-administration) après les migrations.
En cas d’échec, suivre le [dépannage](Depannage).
