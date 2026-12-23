SYNCHRONISATION DES BOX KODI
Shield, Fire Stick, box Android
==================================================


QUI SYNCHRONISE QUOI
--------------------------------------------------

alkoPaste (intégré à alkoFlix)
  - tout alkoFlix : réglages et menus, favoris, sagas, "déjà vu", reprise

Kuuma Sync (l'extension maison, via GitHub)
  - vStream : "déjà vu", reprise, "en cours"
  - Catch-up TV : "déjà vu", reprise, favoris
  - les favoris Kodi
  - les réglages de Kuuma (menu, rangées de l'accueil, accueils de section,
    couleurs, options). Le mode tactile reste propre à chaque appareil.

Les deux ne se marchent pas dessus : ne pas faire synchroniser les favoris
alkoFlix par autre chose qu'alkoPaste (ni par Trakt, ni par Kuuma Sync).


==================================================
PARTIE 1 - ALKOPASTE (pour alkoFlix)
==================================================

A faire sur CHAQUE box
--------------------------------------------------
1. Dans alkoFlix : Outils -> Me connecter.
   Toujours le même compte alkoPaste sur toutes les box.


1. Réglages et menus d'alkoFlix (maître / secondaire)
--------------------------------------------------
Endroit : paramètres d'alkoFlix -> onglet "Préréglages"
          -> groupe "Restauration depuis une sauvegarde"

Sur la box MAITRE (celle où tu règles tout) :
  1. "Ceci est mon appareil maître".
  2. Créer la sauvegarde et lui donner un nom (ex. "Shield du salon").
  3. Activer "Sauvegarde auto".

Sur chaque box SECONDAIRE :
  1. "Ceci est un appareil secondaire".
  2. Choisir la sauvegarde de la maître.
  3. "Restaurer maintenant".
  4. Activer "Restauration auto".

Règle d'or : on ne change les réglages d'alkoFlix QUE sur la maître.
Ce qui est changé sur une secondaire est écrasé à la restauration suivante.

Après la première restauration sur une secondaire, vérifier que les comptes
(AllDebrid, etc.) sont toujours connectés. Sinon, les reconnecter sur cette box.


2. "Déjà vu" et reprise d'alkoFlix
--------------------------------------------------
Sur CHAQUE box :
  1. Onglet "Préréglages" : "Fournisseur de suivi" = alkoFlix.
  2. Onglet "Comptes", groupe "Indicateurs de visionnage" :
     activer "Synchroniser le suivi vers alkoPaste".

Ici, pas de maître : chaque box envoie et reçoit.
Délai : environ 1 minute.


3. Favoris et sagas d'alkoFlix
--------------------------------------------------
Endroit : onglet "Synchro"
          -> groupe "Synchronisation des favoris et des sagas avec alkoPastes"

Sur CHAQUE box, maître comme secondaires :
  1. Activer "Synchroniser d'autres appareils".
  2. Activer "Envoi auto".
  3. Activer "Récupération auto", fréquence "Démarrage".

Dans le même onglet, groupe "Favoris Trakt" :
  désactiver "Synchroniser mes favoris avec Trakt" sur toutes les box
  (sinon doublons, ou favoris supprimés qui reviennent).

La toute première fois :
  1. Sur la maître : "Envoyer maintenant".
  2. Sur chaque secondaire : "Récupérer maintenant".
Ensuite tout est automatique.


==================================================
PARTIE 2 - KUUMA SYNC (pour le reste)
==================================================

Ce qu'il faut avoir (une seule fois)
--------------------------------------------------
1. Un compte GitHub gratuit (github.com).
2. Une clé GitHub :
   - aller sur github.com/settings/tokens/new
   - Note : Kuuma Sync
   - Expiration : No expiration
   - cocher SEULEMENT la case "gist"
   - bouton vert "Generate token"
   - recopier la clé (elle commence par ghp_) et la garder en lieu sûr :
     GitHub ne la remontre plus jamais.
3. Un mot de passe de chiffrement, inventé par toi, à noter quelque part.
   Sans lui, personne ne peut lire tes données sur GitHub.

Ne jamais envoyer la clé ni le mot de passe à quelqu'un.


Installer sur CHAQUE box
--------------------------------------------------
1. Paramètres -> Extensions -> Installer depuis un fichier zip :
   - service.kuumasync (dernière version)
   - skin.kuuma (zip kodi21, ou kodi20 si la box est en Kodi 20)
2. Options Kuuma -> colonne Général -> "Réglages de Kuuma Sync" :
   - Clé GitHub (jeton d'accès) : la clé ghp_...
     (attention aux majuscules et minuscules)
   - Mot de passe de chiffrement : EXACTEMENT le même sur toutes les box
   - OK
3. Options Kuuma -> "Kuuma Sync : synchroniser".
   La ligne en dessous doit afficher "OK" avec l'heure.

Une box qui rejoint la synchronisation récupère d'abord tout ce que les autres
ont envoyé, puis ajoute ce qu'elle a en plus.


Au quotidien
--------------------------------------------------
- Tout se fait tout seul : au démarrage de Kodi, puis toutes les minutes,
  et une dizaine de secondes après l'arrêt d'une vidéo.
- Pour forcer : Options Kuuma -> "Kuuma Sync : synchroniser".
- Une liste déjà ouverte à l'écran ne se met pas à jour toute seule :
  en sortir et y revenir.
- Si on regarde la même vidéo sur deux box en même temps,
  c'est le dernier changement qui gagne.
- Quelques replays Catch-up ont une adresse qui change d'un jour à l'autre :
  pour ceux-là, la reprise ne se retrouve pas.


Réglages de Kuuma Sync (ce qu'on peut couper)
--------------------------------------------------
- Catch-up TV : déjà vu, reprise et favoris
- vStream : déjà vu, reprise et "en cours"
- Favoris Kodi
- Réglages de Kuuma
- Fréquence (en minutes)


Si ça coince : ce qu'affiche la ligne sous "Kuuma Sync : synchroniser"
--------------------------------------------------
"À configurer : clé GitHub et mot de passe"
   -> la clé ou le mot de passe n'a pas été tapé dans les réglages.

"Mot de passe différent de celui des autres box"
   -> retaper le mot de passe : une seule lettre de différence suffit à bloquer.

"Clé GitHub refusée"
   -> la clé est mal recopiée, ou elle a été supprimée sur GitHub.
      En créer une nouvelle (même méthode) et la taper sur toutes les box.

"Pas de connexion à GitHub"
   -> la box n'a pas internet à ce moment-là. Ça repart tout seul.


Nouvelle box ou box réinitialisée
--------------------------------------------------
1. alkoFlix : se connecter à alkoPaste, la déclarer secondaire,
   "Restaurer maintenant", puis régler le suivi et la synchro des favoris
   comme dans la partie 1.
2. Installer les zips Kuuma Sync et Kuuma, taper la même clé et le même
   mot de passe, puis "Kuuma Sync : synchroniser".


Soutenir Kuuma : ko-fi.com/kuumasensei
