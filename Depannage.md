# Dépannage

Commencer par identifier le service en erreur. En local, lire sa console et
`LOG_FILE` ; avec Docker, utiliser `ps -a` et `logs --tail=100` avec les mêmes
fichiers Compose que lors du démarrage. Ne pas partager de tokens ni de liens
de connexion encore valables dans une issue.

## Installation et démarrage

| Symptôme | Vérification et action |
| --- | --- |
| Module Python introuvable | Activer le virtualenv et installer `requirements.txt` avec le même interpréteur |
| Échec d’installation de MIWOS | Vérifier Git et l’accès au dépôt Git référencé dans `requirements.txt` |
| Bot refusé par Discord | Vérifier son token et les intents privilégiés de l’application concernée |
| `Subcommand not found` avec `start` | Tout lancer avec `python3 bot.py`, sans argument |
| Table ou colonne manquante | Arrêter les écrivains, sauvegarder, puis lancer `python3 bot.py migrate` |
| Connexion MariaDB refusée | Vérifier hôte, port, base, utilisateur et mot de passe ; en conteneur, `localhost` désigne le conteneur courant |
| Erreur d’écriture du journal | Vérifier les droits et l’existence du dossier parent de `LOG_FILE` |
| Page vide ou `index.html` absent | Compiler le frontend avec `npm ci` puis `npm run build` dans `http/frontend/` |

Le fichier `.env.example` local sélectionne MariaDB. Pour utiliser SQLite,
modifier explicitement `DB_TYPE` et `DB_NAME` selon [Installation](Installation).

## Connexion et permissions web

| Symptôme | Vérification et action |
| --- | --- |
| `/web` n’envoie pas le lien | Vérifier Barman et autoriser les messages privés du serveur |
| Retour à l’accueil après le lien | Le lien dure une minute ; en demander un nouveau et vérifier le même `SESSION_SECRET_KEY` dans Barman et le web |
| Mauvaise adresse dans le lien | Corriger `APP_URL`, puis relancer Barman ; `WEB_HOST` règle l’écoute, pas l’URL publique |
| `401` | Ouvrir un nouveau lien `/web` sur l’origine utilisée dans le navigateur |
| `503` au démarrage des sessions | Attendre la connexion du client Discord du web ; vérifier les tokens si l’erreur persiste |
| Serveur absent | Vérifier la présence des bots, l’appartenance du membre et ses données de serveur enregistrées |
| Administration refusée | Vérifier Administrator sur le serveur sélectionné ; les droits sont resynchronisés avec Discord |
| Super administration refusée | Attribuer le droit global depuis le terminal avec `superadmin add <ID_DISCORD>` |

L’accès Administrator d’un serveur ne donne pas automatiquement les droits globaux.

## Bus et musique

| Symptôme | Vérification et action |
| --- | --- |
| `503` depuis le lecteur | Vérifier le web, le Ménestrel, `BUS_URL` et les jetons distincts du bus |
| Le bus ne se connecte pas en Docker | Utiliser l’adresse interne `ws://webserver:8000/api/internal/bus` fournie par Compose |
| Commande de lecture refusée | Rejoindre un salon vocal classique, ou le même salon que le bot ; vérifier Voir le salon, Se connecter et Parler |
| Pas de son | Vérifier FFmpeg, libopus, les dépendances vocales et la sortie UDP du réseau |
| Flux YouTube refusé en HTTP 403 | Consulter `Music failure [étape]`, essayer un autre titre ou une autre source ; le repli HLS ne contourne pas toutes les restrictions |
| Radio absente | Appliquer la migration des radios, puis vérifier le catalogue dans la super administration |
| Radio ajoutée mais illisible | Vérifier une URL de flux audio direct publique et les éventuelles redirections |
| File perdue après redémarrage | La file est en mémoire dans le Ménestrel ; elle n’est pas restaurée |

Ne pas réinstaller Lavalink pour résoudre un problème de la version actuelle.
Les instructions détaillées sont dans [Musique](Musique) et [Communication](Communication).

## Administration et fichiers

| Symptôme | Vérification et action |
| --- | --- |
| Rôle non attribué | Vérifier Gérer les rôles, la hiérarchie du bot et de l’acteur, l’acceptation du règlement, puis relancer la synchronisation |
| Rôle de réaction inactif | Vérifier le message et l’emoji, ajouter la réaction initiale et vérifier que Barman est en ligne |
| Message automatique non envoyé | Vérifier jour, heure, fuseau IANA et droits du salon ; Barman doit être en ligne pendant la minute prévue |
| Message modifié mais pas renvoyé le même jour | La date du dernier envoi est conservée pour éviter un doublon |
| Bannière pas encore modifiée | Attendre un changement d’état vocal ; vérifier la fonction bannière et Gérer le serveur |
| Téléversement refusé | Images statiques PNG/JPEG/WebP, 8 Mio et 16 mégapixels maximum ; pièces jointes 8 Mio maximum |
| Image présente sur le web mais absente du profil Discord | Vérifier que le web et les bots partagent `storages/locals/` et les mêmes données |
| Écriture refusée dans le conteneur | Vérifier les droits du volume pour l’UID/GID 10001:10001 |

Les modifications de fonds et les images ont des sauvegardes séparées dans
l’interface. Prévisualiser une image ne la téléverse pas automatiquement.

## Docker

Si Compose signale un fichier `.env` absent, créer `deploy/docker/.env` et fournir
`--env-file deploy/docker/.env`. La validation sans secrets utilise aussi
`HYDROMEL_ENV_FILE=.env.example`, comme expliqué dans [Déploiement Docker](Deploiement-Docker).

Si les services attendent `migrate`, lire ses logs : c’est un service ponctuel
dont la sortie réussie conditionne les autres. Avec MariaDB, ajouter sa surcharge
à toutes les commandes. Modifier les mots de passe dans `.env` ne les change pas
dans une base déjà initialisée.

`down` conserve les volumes ; `down -v` les supprime et ne doit pas servir de
procédure de dépannage d’une base contenant des données utiles.

## Signaler un problème

Ouvrir une [issue du projet](https://github.com/Compagnie-Hydromel/CompagnieHydromel/issues)
avec la version ou le commit, le service concerné, le moteur de base, les étapes
de reproduction, le résultat attendu et un extrait de logs nettoyé des secrets.
