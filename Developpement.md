# Développement et contribution

## Préparer le travail

Suivre [Installation](Installation) et utiliser un serveur Discord de test avec
des tokens et une base réservés au développement. Lancer Python depuis la racine
du dépôt pour les chemins des cogs, ressources, migrations et fichiers locaux.

L’[architecture](Architecture) indique où placer les fonctions. Les routes sont
dans `http/controllers/`, les pages React dans `http/frontend/src/pages/` et les
opérations partagées dans `libs/`. Utiliser les contrôles de session et de
permissions existants pour une nouvelle route d’administration.

## Frontend en développement

Dans un premier terminal, avec le virtualenv activé, lancer à la racine :

```bash
python3 bot.py webserver
```

Dans un second terminal, depuis `http/frontend/` :

```bash
npm ci
npm run dev
```

Vite relaie `/api` vers `http://127.0.0.1:8000`. Pour recevoir le lien de connexion
sur l’origine Vite, régler `APP_URL` sur l’adresse affichée par Vite, généralement
`http://localhost:5173`, puis relancer le processus Barman qui génère `/web`.
Garder le web et le bus sur le port 8000. Utiliser la même origine dans le navigateur
et `APP_URL` pour éviter de disperser les cookies de session.

Lancer aussi Barman pour `/web`, le Ménestrel pour le lecteur et l’Archiveuse pour
la progression, ou utiliser `python3 bot.py` pour les quatre processus.
Pour servir le résultat depuis FastAPI, exécuter `npm run build` : la sortie
est dans `http/public/`.

## Vérifier Python

Avec les dépendances du projet installées et une configuration de développement :

```bash
python3 bot.py check-format
python3 bot.py test
```

Le runner de tests transmet le code de sortie de `unittest`.
Pour une suite ciblée sans passer par l’initialisation de la CLI :

```bash
python3 -m unittest discover -s tests -p 'test_music.py'
python3 -m unittest discover -s tests -p 'test_component_bus.py'
python3 -m unittest discover -s tests -p 'test_docker_config.py'
```

La suite Docker vérifie les fichiers et valide les deux variantes Compose si
Docker Compose est disponible. La validation Compose ne démarre pas les services.

### Travailler aussi sur MIWOS

Placer les dépôts `MIWOS` et `CompagnieHydromel` côte à côte. Depuis l’application,
dans son environnement virtuel avec les dépendances installées :

```bash
python3 -m pip install --no-deps -e ../MIWOS
python3 -m unittest discover -s ../MIWOS/tests -p 'test_*.py' -v
python3 -m unittest discover -s tests -p 'test_miwos_integration.py' -v
python3 -m unittest discover -s tests
```

Pour vérifier les sources locales sans installation éditable, préfixer les
commandes de tests par `PYTHONPATH=../MIWOS`. Les tests d’intégration appliquent les
migrations dans une base SQLite temporaire et vérifient les nombres de requêtes,
l’isolation des serveurs, les index utilisés et leur retour arrière. Ils ne
se connectent pas à Discord. Les générateurs SQL sont aussi vérifiés pour MariaDB ;
une validation sur un serveur MariaDB reste nécessaire pour ce moteur.

Publier MIWOS avant l’application qui utilise ses nouvelles méthodes, puis
mettre à jour la dépendance et appliquer la migration d’index décrite dans
[Base de données](Base-de-donnees).

`python3 bot.py format` applique le formatage Python. Il peut retourner un code
non nul lorsqu’il a modifié des fichiers ; relancer `check-format` après correction.

## Vérifier le frontend

Depuis `http/frontend/` :

```bash
npm run check-pretty
npm run lint
npm run build
```

`npm run prettier` reformate les fichiers du frontend. Les textes traduits sont
dans `src/assets/locales/fr.json` et `en.json` ; ajouter les nouvelles clés dans
les deux langues. Vérifier les états chargement, erreur, permission refusée et
absence de données lors d’une modification de page.

## Ajouter une fonction

- **Commande Discord** : ajouter le cog au bot responsable ; ses fichiers sont
  chargés au démarrage depuis le répertoire du bot.
- **Route web** : ajouter un contrôleur avec son `router` ; le bootstrap le charge
  avec le préfixe `/api`.
- **Action entre services** : enregistrer un handler avec ses appelants autorisés
  et utiliser le [bus partagé](Communication).
- **Modification de schéma** : créer une migration dans `libs/databases/migrations/`
  et documenter ses conséquences sur les données et le retour arrière.

Les handlers du bus tournent sur la boucle du composant. Ne pas déplacer les
accès SQLite dans un thread ; réserver les déports aux opérations bloquantes
appropriées. Le frontend ne reçoit jamais les secrets du bus.

## Intégration continue

Les workflows du dépôt vérifient le format Python, les tests, le format frontend,
le lint et la construction React. Le workflow Docker valide les exemples Compose,
construit l’image et la publie selon la branche ou le tag.
La CI Python utilise 3.13.2 ; l’image Docker utilise Node 22. Le workflow React
déclare actuellement Node 20 : pour le travail local, utiliser Node 22 comme
dans l’image et les prérequis de ce wiki.

## Mettre à jour le wiki

Le wiki est un **dépôt Git séparé** de l’application. Pour le récupérer :

```bash
git clone https://github.com/Compagnie-Hydromel/CompagnieHydromel.wiki.git
cd CompagnieHydromel.wiki
```

Chaque page est un fichier Markdown à la racine. Un lien comme
`[Configuration](Configuration)` pointe vers `Configuration.md` sur GitHub.
Conserver des noms de fichiers stables et mettre à jour `Home.md` ainsi que
`_Sidebar.md` à chaque ajout de rubrique. `_Footer.md` porte les liens communs.

Les guides restent dans le wiki. Dans l’application, garder les fichiers de
déploiement dans `deploy/docker/` et les liens d’orientation dans `README.md`.
Les modifications et publications Git du wiki sont indépendantes de celles
du dépôt applicatif ; inclure les deux dans une livraison qui change les chemins
ou les procédures. Ne jamais publier les fichiers `.env` réels.
