# Commandes

## Terminal

Exécuter les commandes depuis la racine du dépôt avec l’environnement Python
activé et la configuration de base disponible.

| Commande | Effet |
| --- | --- |
| `python3 bot.py` | Lance les trois bots et le serveur web dans quatre processus |
| `python3 bot.py barman` | Lance Barman |
| `python3 bot.py menestrel` | Lance le Ménestrel |
| `python3 bot.py archiveuse` | Lance l’Archiveuse |
| `python3 bot.py webserver` | Lance FastAPI, le client Discord du web et le hub WebSocket |
| `python3 bot.py migrate` | Applique les migrations en attente |
| `python3 bot.py rollback` | Annule la dernière migration |
| `python3 bot.py rollback 2` | Annule les deux dernières migrations |
| `python3 bot.py superadmin add <ID_DISCORD>` | Accorde le droit global, en créant le compte si nécessaire |
| `python3 bot.py superadmin remove <ID_DISCORD>` | Retire le droit global sans supprimer le compte |
| `python3 bot.py superadmin list` | Liste les identifiants Discord des super administrateurs |
| `python3 bot.py test` | Exécute les tests unittest dans `tests/` |
| `python3 bot.py check-format` | Vérifie le format Python sans modifier les fichiers |
| `python3 bot.py format` | Reformate les fichiers Python |
| `python3 bot.py interactive` | Ouvre une console Python avec les modèles chargés |

`start` n’est pas une sous-commande enregistrée. Pour tout démarrer, ne fournir
aucun argument. Un rollback peut supprimer des données : lire la migration
et faire une sauvegarde avant de l’utiliser.

## Discord : membres

| Bot | Commande | Utilisation |
| --- | --- | --- |
| Barman | `/web` | Reçoit le lien de connexion web en message privé |
| Archiveuse | `/profile` | Affiche le profil du serveur courant |
| Archiveuse | `/smartpoint`, `/iq` | Affiche le solde de smartpoints |
| Archiveuse | `/top type:<choix>` | Classement `most active`, `smartpoint` ou `monthly active` |

## Discord : musique

| Commande du Ménestrel | Effet |
| --- | --- |
| `/play search:<titre ou lien> source:<youtube ou soundcloud>` | Ajoute un titre ; source YouTube par défaut |
| `/radio station:<station proposée>` | Lance une station du catalogue |
| `/play source:radio search:<slug>` | Lance une station par son identifiant de catalogue |
| `/pause`, `/resume` | Met en pause ou reprend |
| `/skip`, `/back` | Passe au suivant ou revient au précédent |
| `/stop` | Arrête, vide la file et l’historique, puis déconnecte le bot |
| `/queue`, `/now` | Affiche la file ou le titre courant |

Les commandes et le web partagent le même lecteur. Les changements nécessitent
la présence dans le même salon vocal que le bot. Voir [Musique](Musique).

## Discord : administration

Les commandes suivantes restent dans Barman et nécessitent les droits applicatifs
correspondants. Vérifier les permissions Discord du bot pour l’action demandée.

| Commande | Effet |
| --- | --- |
| `/broadcast channel:<salon> message:<texte>` | Envoie un message dans un salon du serveur |
| `/info message:<texte> title:<titre> color:<couleur>` | Publie une annonce dans le salon d’information configuré |
| `/set_config key:information_channel value:<salon>` | Choisit le salon d’information |
| `/set_config key:monthlytop_channel value:<salon>` | Choisit le salon du classement mensuel |
| `/clear` | Purge les messages du salon courant selon les droits et limites Discord |
| `/move_all_users from_channel:<salon> to_channel:<salon>` | Déplace les membres vocaux |
| `/message_user user:<utilisateur> message:<texte>` | Envoie un message privé ; droit global superadmin requis |

## Fonctions déplacées vers le web

| Ancienne commande | Page actuelle |
| --- | --- |
| `/automatic_message` | Administration → Messages automatiques |
| `/manage_role` | Administration → Rôles |
| `/manage_accepted_rules_message` | Administration → Rôles → Acceptation du règlement |
| `/manage_banner_voice_channels` | Administration → Bannière vocale |

La personnalisation du profil se fait également dans le web. Les procédures
sont détaillées dans [Administration](Administration) et le
[guide utilisateur](Guide-utilisateur).
