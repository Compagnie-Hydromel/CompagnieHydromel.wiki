# Administration d’un serveur

Ouvrir `/web`, sélectionner le serveur puis le menu **Administration**.
L’accès nécessite la permission Discord **Administrator** sur ce serveur.
Le drapeau applicatif `is_admin` est resynchronisé avec Discord lors de l’accès :
retirer la permission Discord retire aussi l’accès web.

Les modifications de cette section concernent le serveur sélectionné.
Les badges, radios et droits globaux sont dans la [super administration](Super-administration).

## Membres

La page **Membres** fournit une liste paginée et une recherche des membres Discord.
Ouvrir un membre pour fixer son solde de smartpoints, son niveau et son XP
du niveau courant. L’XP doit respecter `0 ≤ XP < 200 × min(niveau, 15)`.

Il s’agit de valeurs exactes, pas de bonus à ajouter. Ces corrections ne donnent
ni récompenses de niveau ni variation des points mensuels. Vérifier le serveur
sélectionné avant de valider.

## Rôles automatiques

La page **Rôles** remplace `/manage_role`.

1. Créer le rôle dans Discord et le placer sous le rôle du bot.
2. Ajouter une règle de niveau ou une règle de réaction depuis le dashboard.
3. Pour une réaction, renseigner le message et l’emoji, puis ajouter la première
   réaction au message directement sur Discord.

Les règles de niveau attribuent le plus haut rôle éligible aux membres ayant
accepté le règlement. Les membres suivis sont resynchronisés après les changements ;
le bouton de synchronisation permet de réessayer.
Les réactions sont traitées par Barman : retirer une réaction retire le rôle
correspondant. Les emojis Unicode et personnalisés sont pris en charge.

Le bot doit disposer de **Gérer les rôles**. La hiérarchie de l’administrateur
est aussi vérifiée. Les rôles gérés par une intégration, `@everyone` et les rôles
administratifs privilégiés ne peuvent pas être configurés pour l’attribution
automatique. Supprimer une règle ne supprime pas le rôle Discord et ne retire
pas les attributions de réaction déjà existantes.

## Acceptation du règlement

Dans **Rôles → Acceptation du règlement**, renseigner le lien ou l’identifiant
du message et l’emoji d’acceptation. Le lien doit désigner le serveur sélectionné
et un message que le bot peut récupérer. Les anciens identifiants seuls restent
acceptés. Ajouter la réaction initiale directement sur Discord.

Cette page remplace `/manage_accepted_rules_message`. Elle charge la configuration
existante et permet de la modifier ou de la désactiver. Changer le message ou
désactiver la fonction ne réinitialise pas les acceptations déjà enregistrées.

## Messages automatiques

La page **Messages automatiques** remplace `/automatic_message`.
Choisir le salon textuel, le contenu, une fréquence quotidienne ou un jour de la
semaine, une heure locale et un fuseau IANA, par exemple `Europe/Zurich`.

Après la sauvegarde du message, ajouter éventuellement une pièce jointe de
**8 Mio maximum**. Elle peut ensuite être remplacée ou retirée. Les fichiers
restent privés dans `storages/locals/scheduled_messages/`.

Barman vérifie les échéances toutes les **30 secondes**. Il doit être en ligne
pendant la minute prévue : les envois manqués ne sont pas rattrapés.
La date du dernier envoi est conservée lors des modifications afin d’éviter un
second envoi le même jour. Le bot doit pouvoir écrire et joindre des fichiers
dans le salon choisi.

## Bannière vocale

La page **Bannière vocale** remplace `/manage_banner_voice_channels`.

1. Téléverser un fond PNG, JPEG ou WebP de **8 Mio / 16 mégapixels maximum**.
2. Ajouter des salons vocaux existants.
3. Déplacer leurs avatars d’exemple dans l’aperçu ou saisir les coordonnées.
4. Enregistrer chaque position ; les coordonnées égales à zéro sont valides.

Le fond est normalisé en **960 × 540** dans `storages/locals/banners/`.
Barman applique la configuration au prochain changement d’état vocal.
Le serveur Discord doit disposer des bannières et le bot de **Gérer le serveur**.

Retirer un salon de la composition ne supprime pas le salon Discord. Désactiver
les mises à jour laisse la bannière Discord courante en place.

## Dispositions de profil

Dans **Layouts**, déplacer les éléments sur l’aperçu pour créer une disposition.
Les flèches du clavier ajustent les positions ; Maj permet de plus grands pas.
Les nouvelles dispositions appartiennent au serveur sélectionné. Les anciennes
dispositions, antérieures au rattachement aux serveurs, restent partagées.

## Fonds de profil

Dans **Fonds d’écran / Wallpapers**, téléverser une image statique PNG, JPEG
ou WebP de **8 Mio / 16 mégapixels maximum**. Choisir son nom, son prix en
smartpoints, sa condition de niveau ou sa disponibilité exclusive.
L’image est recadrée en **500 × 281** et stockée dans `storages/locals/wallpapers/`.

L’action **Modifier le fond** change les métadonnées sans toucher aux propriétaires.
**Remplacer l’image** conserve aussi l’identifiant et les achats existants ;
le nouveau fichier reçoit une nouvelle URL. Les deux sauvegardes sont indépendantes.

Le web et les bots doivent accéder aux mêmes fichiers. Inclure fonds, bannières
et pièces jointes dans les [sauvegardes](Exploitation-et-sauvegardes).
