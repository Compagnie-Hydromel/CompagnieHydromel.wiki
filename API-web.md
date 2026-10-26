# API web

FastAPI expose les routes sous **`/api`**. L’interface React compilée est servie
depuis `http/public/`, avec repli sur `index.html` pour la navigation SPA.

## Référence générée

Sur une instance démarrée :

- `/api/docs` : interface Swagger ;
- `/api/redoc` : autre lecture de la référence ;
- `/api/openapi.json` : schéma des routes HTTP et des modèles.

Le schéma produit par le code est la référence pour les champs, contraintes
et réponses exactes. Les routes sont définies dans
[http/controllers/](https://github.com/Compagnie-Hydromel/CompagnieHydromel/tree/main/http/controllers)
et chargées par `http/bootstrap.py`.

## Sessions

`/web` génère un lien vers `GET /api/sessions?authorization=<jeton>`.
Le serveur vérifie le jeton, place l’identifiant utilisateur dans la session
puis redirige vers `/dashboard`. Le cookie de session s’appelle `session`.
Les appels du frontend s’appuient sur cette session.

| Route | Usage |
| --- | --- |
| `GET /api/sessions` | Lit la session courante, ou traite le jeton du lien de connexion |
| `GET /api/sessions/guilds` | Liste les serveurs enregistrés pour l’utilisateur |
| `GET /api/sessions/guilds/{guild_id}/user` | Charge le profil de serveur et synchronise les droits Discord |
| `DELETE /api/sessions` | Efface la session courante |

Les ID de serveur dans ces chemins sont les **ID internes de la base**.
Les identifiants Discord sont conservés séparément, en particulier pour les
appels au bot et les recherches de membres.

## Fonctions par serveur

Dans le tableau suivant, `{base}` désigne `/api/sessions/guilds/{guild_id}`.

| Famille | Routes principales | Accès |
| --- | --- | --- |
| Dashboard | `GET {base}/dashboard` | Membre courant du serveur ; visibilité Discord appliquée |
| Profil | `GET`, `PATCH {base}/profile` | Profil de l’utilisateur connecté |
| Achat de fond | `POST {base}/profile/wallpapers/{wallpaper_id}/buy` | Utilisateur connecté, avec contrôle de propriété et du solde |
| Musique | `GET`, `POST {base}/music` | Session, puis contrôles métier par le Ménestrel |
| Administration | `{base}/admin` et `/access` | Administrator Discord |
| Membres | `{base}/admin/members` et `/{discord_id}` | Administrator Discord |
| Dispositions et fonds | `{base}/admin/layouts`, `/wallpapers` et routes d’édition d’image | Administrator Discord |
| Rôles | `{base}/admin/roles` et `/sync` | Administrator Discord et contrôles de hiérarchie |
| Règlement | `{base}/admin/rules-acceptance` | Administrator Discord |
| Bannière | `{base}/admin/banner` et routes `/image`, `/channels` | Administrator Discord |
| Messages automatiques | `{base}/admin/messages` et routes de pièce jointe | Administrator Discord |

Le `POST` musical accepte une action parmi `play`, `pause`, `resume`, `skip`,
`back` et `stop`, une `query` et une source `youtube`, `soundcloud` ou `radio`.
La lecture d’état utilise `GET`. Le contrôleur déduit l’utilisateur de la session,
convertit le serveur interne en ID Discord puis appelle `menestrel / music.control`
avec un délai de 90 secondes. Le navigateur ne choisit pas son identité.

## Super administration et fichiers

| Famille | Routes | Accès |
| --- | --- | --- |
| Utilisateurs | `/api/superadmin/users` et `/{user_id}` | `users.is_superadmin` |
| Badges | `/api/superadmin/badges`, images et attributions | `users.is_superadmin` |
| Radios | `/api/superadmin/radios` et `/{radio_id}` | `users.is_superadmin` |
| Images de fonds | `/api/wallpapers/{filename}` | Fichiers publics normalisés |
| Images de bannières | `/api/banners/{filename}` | Fichiers publics normalisés |
| Images de badges | `/api/badge-images/{filename}` | Fichiers publics normalisés |

Les téléversements d’images utilisent des formulaires multipart.
Les pièces jointes des messages automatiques ne sont pas exposées par une route
publique de téléchargement. Aucun endpoint ne change `is_superadmin`.

## Erreurs et indisponibilité

| Statut | Cause habituelle |
| --- | --- |
| `401` | Session absente ou invalide |
| `403` | Permission, appartenance ou accès Discord refusé |
| `404` | Ressource ou serveur absent |
| `400` / `422` | Données invalides ou contrainte non respectée |
| `409` | Conflit, par exemple nom de radio déjà utilisé |
| `503` | Discord en démarrage ou indisponible, bus non configuré ou composant déconnecté |
| `504` | Délai d’appel au composant dépassé |

Pendant certains accès de session au démarrage, un `503` inclut `Retry-After`.
Suivre [Dépannage](Depannage) pour distinguer les erreurs de session, de Discord
et du bus.

## WebSocket interne

`/api/internal/bus` est une connexion WebSocket entre composants, authentifiée
par des secrets distincts. Elle n’utilise pas la session du navigateur et doit
rester sur le réseau privé. Les actions et le protocole sont documentés dans
[Communication](Communication).
