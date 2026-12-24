# Kuuma

Guide en page web : https://kuumasensei.github.io/kuuma/guide.html  
Tutos (épingler, organiser, régler Kuuma) : https://kuumasensei.github.io/kuuma/tutos.html  
Tuto de Kuuma Music (radios, YouTube, vos fichiers) : https://kuumasensei.github.io/kuuma/musique.html  
Tuto de Kuuma TV (votre abonnement IPTV) : https://kuumasensei.github.io/kuuma/kuumatv.html

Un skin Kodi sombre et épuré, pour la télécommande comme pour l'écran tactile, Kuuma Music, pour écouter radios, playlists et vos propres fichiers, et Kuuma Sync, qui garde le même suivi sur toutes vos box. Pour Kodi 20 (Nexus) et Kodi 21 (Omega).

## 1. Installer le dépôt Kuuma

À faire une seule fois sur chaque box. Ensuite, Kuuma, Kuuma Music et Kuuma Sync se mettent à jour tout seuls.

### Autoriser les sources inconnues

1. Dans Kodi : **Paramètres**, puis **Système**, puis **Extensions**.
2. Activez **Sources inconnues** et confirmez.

### Ajouter l'adresse du dépôt

1. **Paramètres**, puis **Gestionnaire de fichiers**, puis **Ajouter une source**.
2. Choisissez **&lt;Aucun&gt;** et tapez exactement :  
`https://kuumasensei.github.io/kuuma/`  
Tout en minuscules, sans espace, avec la barre « / » à la fin.
3. Donnez-lui le nom **kuuma**, puis **OK**.

### Installer le dépôt

1. **Paramètres**, puis **Extensions**, puis **Installer depuis un fichier zip**.
2. Ouvrez **kuuma** et choisissez **repository.kuuma-1.0.0.zip**.
3. Attendez le message « Dépôt Kuuma installé ».
4. **Redémarrez Kodi** : quittez-le complètement, puis rouvrez-le.

### Installer Kuuma, Kuuma Music et Kuuma Sync

1. Toujours dans **Extensions** : **Installer depuis un dépôt**, puis **Dépôt Kuuma**.
2. **Skin**, puis **Kuuma**, puis **Installer**. Acceptez de passer à Kuuma.
3. Revenez au Dépôt Kuuma : **Extensions Musique**, puis **Kuuma Music**, puis **Installer**. Pour les morceaux, il faut aussi installer YouTube et s'y connecter : voir la partie 3.
4. Si vous avez un abonnement IPTV, revenez au Dépôt Kuuma : **Extensions vidéo**, puis **Kuuma TV**, puis **Installer** : voir la partie 4.
5. Revenez au Dépôt Kuuma : **Services**, puis **Kuuma Sync**, puis **Installer**.

Le dépôt donne automatiquement la bonne version selon que la box est en Kodi 20 ou en Kodi 21.

**Quand tout est installé, redémarrez Kodi une dernière fois** (quittez-le complètement, puis rouvrez-le). Sans ce redémarrage, Kodi peut se bloquer ou se fermer tout seul.

## 2. Kuuma Sync

Kuuma Sync garde le même suivi sur toutes vos box : « déjà vu », reprise, liste « en cours » et favoris de Catch-up TV & More et des extensions vidéo prises en charge, favoris Kodi, et réglages de Kuuma (menu, rangées de l'accueil, accueils de section, couleurs, options). Il partage aussi les profils, les favoris et les derniers titres de Kuuma Music. Le mode tactile reste propre à chaque appareil.

Les données passent par un espace privé de votre compte GitHub, chiffrées avec un mot de passe que vous seul connaissez.

### À préparer une seule fois

1. Un compte GitHub gratuit, sur `github.com`.
2. Une clé GitHub :
   - allez sur `github.com/settings/tokens/new` ;
   - Note : **Kuuma Sync** ;
   - Expiration : **No expiration** ;
   - cochez seulement la case **gist** ;
   - bouton vert **Generate token** ;
   - recopiez la clé (elle commence par ghp_) et gardez-la en lieu sûr : GitHub ne la remontre plus jamais.

3. Un mot de passe de chiffrement, inventé par vous, à noter quelque part. Sans lui, personne ne peut lire vos données.

**N'envoyez jamais la clé ni le mot de passe à quelqu'un.**

### Régler chaque box

1. Dans Kuuma : **Options Kuuma**, colonne Général, **Réglages de Kuuma Sync**.
2. Appuyez sur **Taper la clé GitHub en clair** et tapez la clé ghp_… Les lettres restent visibles pendant la saisie : vérifiez bien les majuscules et les minuscules.
3. Appuyez sur **Taper le mot de passe en clair** et tapez le mot de passe. Il doit être exactement le même sur toutes les box.
4. Revenez aux options et choisissez **Kuuma Sync : synchroniser**. La ligne en dessous doit afficher « OK » avec l'heure.

Une box qui rejoint la synchronisation récupère d'abord tout ce que les autres ont envoyé, puis ajoute ce qu'elle a en plus.

### Au quotidien

- Tout se fait tout seul : au démarrage de Kodi, à intervalles réguliers, et quelques secondes après l'arrêt d'une vidéo.
- Pour forcer : **Options Kuuma**, puis **Kuuma Sync : synchroniser**.
- Une liste déjà ouverte à l'écran ne se met pas à jour toute seule : sortez-en et revenez-y.
- Si la même vidéo est regardée sur deux box en même temps, c'est le dernier changement qui gagne.
- Quelques replays ont une adresse qui change d'un jour à l'autre : pour ceux-là, la reprise ne se retrouve pas.

### Ce qu'on peut couper

Dans les réglages de Kuuma Sync, chaque partie se décoche séparément : les replays Catch-up TV, les extensions vidéo, les favoris Kodi, les réglages de Kuuma, Kuuma Music. On y règle aussi la fréquence en minutes.

### Si ça coince

Regardez la ligne affichée sous **Kuuma Sync : synchroniser**.

- **« À configurer : clé GitHub et mot de passe »** : la clé ou le mot de passe n'a pas été tapé.
- **« Mot de passe différent de celui des autres box »** : retapez le mot de passe, une seule lettre de différence suffit à bloquer.
- **« Clé GitHub refusée »** : la clé est mal recopiée, ou elle a été supprimée sur GitHub. Créez-en une nouvelle de la même façon et tapez-la sur toutes les box.
- **« Pas de connexion à GitHub »** : la box n'a pas internet à ce moment-là. Ça repart tout seul.

## 3. Kuuma Music

### Pourquoi Kuuma Music

Il fut un temps où l'on mettait un disque, et où la soirée commençait. Pas d'écran à surveiller, pas de fenêtre à fermer : juste le son, et la pièce qui changeait d'humeur.

Sur Kodi, la musique est toujours restée au fond du couloir. On y vient pour un film, on y reste pour une série, et l'on oublie que la plus belle installation sonore de la maison est souvent là, branchée à la télé, silencieuse.

**Kuuma Music est né de cette envie toute simple : redonner le goût d'écouter du son sur Kodi.** Une radio au réveil, du jazz pendant qu'on cuisine, un bol tibétain pour souffler, un vieux tube des années 80 parce que c'est vendredi. On ouvre, on choisit une ambiance, et on laisse tourner.

L'écran, lui, se fait discret : du noir, une petite pochette, et quelques halos dorés qui respirent lentement. Au bout d'un moment, il s'assombrit. La musique reste.

Le tout a été pensé léger, pour tourner aussi bien sur une petite Fire Stick que sur une grosse box, un téléphone ou une tablette.

### Ce que vous y trouvez

- **Radio** : celles de votre pays et du monde entier, classées par genre. Sans compte et sans réglage.
- **Ambiances** : 25 univers prêts à écouter, du zen au rap, du classique au disco, sans oublier les enfants et Noël.
- **Recherche** : un artiste, un titre ou une radio. Vos 20 dernières recherches restent à portée de main.
- **Mes fichiers** : votre propre musique, sur une clé USB, dans la mémoire de l'appareil ou sur le réseau.
- **Favoris** et **Derniers titres** : chacun les siens, grâce aux profils.

Les radios et vos fichiers marchent tout de suite. Les morceaux et les playlists passent par l'extension YouTube, à installer à côté, avec un compte Google connecté : c'est expliqué plus bas.

### Installer Kuuma Music

Il faut d'abord le Dépôt Kuuma : voir le [guide d'installation](#1-installer-le-dépôt-kuuma). Ensuite :

1. Dans Kodi : **Paramètres**, puis **Extensions**, puis **Installer depuis un dépôt**, puis **Dépôt Kuuma**.
2. **Extensions Musique**, puis **Kuuma Music**, puis **Installer**.
3. Avec le skin Kuuma, l'entrée **Musique** apparaît toute seule dans le menu. Avec un autre skin, Kuuma Music se trouve dans les extensions musique.

Les mises à jour arrivent ensuite toutes seules.

### Installer YouTube 8 (bêta 21)

**Pour Kodi 21 seulement.** Cette version est encore en test, mais c'est celle avec laquelle Kuuma Music a été réglé. Elle est développée par anxdpanic, qui propose un dépôt de test : on l'installe donc comme le Dépôt Kuuma, et les versions suivantes arrivent toutes seules.

#### Ajouter l'adresse

1. **Paramètres**, puis **Gestionnaire de fichiers**, puis **Ajouter une source**.
2. Choisissez **&lt;Aucun&gt;** et tapez exactement :  
`https://download.osmc.tv/dev/anxdpanic/repositories/`
3. Donnez-lui le nom **youtube**, puis **OK**.

#### Installer le dépôt, puis YouTube

1. **Paramètres**, puis **Extensions**, puis **Installer depuis un fichier zip**, puis **youtube**.
2. Choisissez **repository.yt.testing_official-2.0.7.zip**. Attention à bien prendre « official » et non « unofficial ».
3. Attendez le message d'installation, puis choisissez **Installer depuis un dépôt**, puis **YouTube Test Repo (Official)**.
4. **Extensions Vidéos**, puis **YouTube**, puis **Installer**. Vérifiez que la version affichée commence par **8.0.0**.
5. Vérifiez que **InputStream Adaptive** est installé et activé : **Paramètres**, puis **Extensions**, puis **Mes extensions**, puis **Flux d'entrée du lecteur VideoPlayer**. YouTube ne peut rien lire sans lui. S'il n'y est pas, il se trouve au même endroit dans **Installer depuis un dépôt**, puis le dépôt officiel de Kodi.
6. **Redémarrez Kodi** : quittez-le complètement, puis rouvrez-le.

Si YouTube était déjà installé dans une version plus ancienne, ouvrez sa fiche dans vos extensions, choisissez **Versions**, puis la version 8.0.0.

Vous préférez le fichier ? Il est sur la [page de la bêta 21](https://github.com/anxdpanic/plugin.video.youtube/releases/tag/v8.0.0-beta21), tout en bas, dans **Assets** : prenez **plugin.video.youtube-8.0.0.beta21.zip**, et non « Source code ».

#### Et sur Kodi 20 ?

La version 8 ne s'y installe pas. Les radios et vos fichiers marchent normalement. Pour les morceaux, il faut l'extension YouTube 7 du dépôt officiel de Kodi, qui demande une clé Google gratuite.

### Se connecter à YouTube

**Ne sautez pas cette étape : elle est nécessaire pour écouter les morceaux et les playlists.** Sans connexion, la recherche marche et la lecture démarre, mais les morceaux peuvent se couper au bout d'une quinzaine de secondes, avec un bruit désagréable. Les radios et vos fichiers, eux, n'en ont pas besoin.

1. Dans Kuuma Music, ouvrez les réglages avec le bouton en haut à droite, puis choisissez **Se connecter à YouTube**.
2. Un code s'affiche à la télé, avec une adresse et un QR code à scanner.
3. Sur votre téléphone, ouvrez cette adresse, tapez le code, puis choisissez votre compte Google et acceptez.
4. La télé affiche **Signed in as**, suivi de votre nom : c'est fait.

**Ne tapez ce code que sur la page de Google**, et ne l'envoyez à personne. Pour vous déconnecter : dans les réglages de YouTube, rubrique **General**, choisissez **Sign out**.

Si vous l'oubliez, Kuuma Music vous le proposera de lui-même la première fois qu'un morceau se coupe.

### Les bons réglages de YouTube

Dans les réglages de Kuuma Music, choisissez **Ouvrir les réglages de YouTube**. Ceux de la version 8 sont en anglais. Voici ceux à changer, et rien d'autre.

#### Rubrique Playback

- **Auto-play suggested videos** : désactivé. C'est le plus important, sinon YouTube glisse ses propres vidéos dans votre écoute.
- **Show related videos when a video ends** : désactivé.
- **Allow surround sound** : désactivé, pour un son stéréo plus léger.
- **Audio only** : laissez désactivé. Kuuma Music demande déjà le son seul, et vos vidéos YouTube garderont leur image.

#### Rubrique Menu

- **Fetch descriptions for listed videos** : désactivé. Les listes et la recherche s'ouvrent plus vite.

#### Rubrique Maintenance

- **YouTube visitor ID** : à effacer une fois si des morceaux se coupent encore alors que vous êtes connecté. Le reste du temps, n'y touchez pas.

### Bien utiliser Kuuma Music

#### Pendant l'écoute

- **Avancer ou reculer** : montez sur la barre de temps, puis gauche ou droite pour sauter de 10 secondes. En insistant, les sauts s'allongent. Au doigt, touchez l'endroit voulu.
- **Continuer dans Kodi** : la musique ne s'arrête pas quand vous sortez. Dans le menu de Kuuma, vous retrouvez **Musique en cours**, la pause, l'arrêt, et **Relancer la musique**.
- **S'endormir** : le bouton en forme de lune arrête la musique après le temps choisi, de 15 minutes à 2 heures.

#### Dans les listes

- **Ajouter un favori** : appui long sur un titre ou une radio. Pendant l'écoute, c'est le bouton cœur.
- **Tout écouter** : les deux boutons en haut à droite lancent la liste dans l'ordre ou au hasard.
- **Lire un titre trop long** : pointez dessus, le texte défile.

#### Votre propre musique

1. Ouvrez **Mes fichiers**, puis **Ajouter un dossier**.
2. Choisissez la clé USB, la mémoire interne ou un dossier du réseau, puis validez et donnez-lui un nom.
3. Ouvrez le dossier, ou lancez-le en entier avec le bouton de lecture : les sous-dossiers sont compris.

#### Les profils

Le bouton en forme de personnage permet de changer de profil, de le renommer ou d'en ajouter un. Favoris, derniers titres et recherches sont propres à chacun.

#### Les réglages

- **Affichage** : vignettes ou liste.
- **Halos dorés animés** : à décocher si l'écran d'écoute manque de fluidité.
- **Assombrir l'écran** : jamais, ou après 1, 3 ou 10 minutes.

### Avec plusieurs box

Kuuma Sync partage aussi Kuuma Music : le nom des profils, les favoris et les derniers titres. Il faut avoir ouvert Kuuma Music une première fois sur chaque box. Vos fichiers personnels, vos recherches et les réglages d'écran restent sur leur appareil.

### Si ça coince

- **« Échec de lecture » dès le lancement d'un morceau** : il manque sans doute InputStream Adaptive sur cet appareil. Relancez un morceau depuis Kuuma Music, qui vous propose de l'ajouter.
- **Un morceau se coupe au bout de quelques secondes** : vérifiez d'abord que vous êtes bien connecté à YouTube (voir « Se connecter à YouTube »), c'est la cause la plus fréquente. Kuuma Music relance le morceau au même endroit, puis passe au suivant après deux essais. Si cela revient alors que vous êtes connecté, effacez **YouTube visitor ID** (voir « Les bons réglages de YouTube ») et mettez YouTube à jour.
- **« La radio ne répond pas »** : elle est arrêtée ou a changé d'adresse. Essayez-en une autre.
- **« YouTube n'a rien renvoyé »** : vérifiez la connexion internet, puis que vous êtes bien connecté à YouTube (voir « Se connecter à YouTube »).
- **« Dossier introuvable »** : la clé USB est débranchée, ou elle a changé de nom.
- **L'écran d'écoute saccade** : décochez **Halos dorés animés** dans les réglages.

Les radios viennent de Radio Browser, un annuaire libre rempli par le public. Il reçoit vos recherches de radios et la radio que vous lancez, sans compte ni nom.

## 4. Kuuma TV

### Pourquoi Kuuma TV
Allumer la télé, choisir une chaîne, zapper. Avec un abonnement IPTV, ce geste si simple se perd souvent dans des listes interminables et des réglages obscurs. Kuuma TV le remet au centre : trois onglets, vos chaînes, le programme à côté, et la télécommande qui répond.

**Kuuma TV est un lecteur vide.** Il ne fournit ni chaîne, ni liste, ni abonnement : il lit celui que vous avez déjà. N'utilisez que des contenus auxquels vous avez droit.

### Installer Kuuma TV
Il faut d'abord le Dépôt Kuuma : voir le [guide d'installation](https://kuumasensei.github.io/kuuma/guide.html). Ensuite :

1. Dans Kodi : **Paramètres**, puis **Extensions**, puis **Installer depuis un dépôt**, puis **Dépôt Kuuma**.
2. **Extensions vidéo**, puis **Kuuma TV**, puis **Installer**.
3. Avec le skin Kuuma, l'entrée **Kuuma TV** apparaît toute seule dans le menu. Avec un autre skin, Kuuma TV se trouve dans les extensions vidéo.

Les mises à jour arrivent ensuite toutes seules.

### Entrer votre abonnement
Votre fournisseur vous a donné soit des identifiants (une adresse, un nom, un mot de passe), soit un lien M3U. Les deux conviennent.

#### Avec votre téléphone, le plus simple
1. Mettez le téléphone sur le même wifi que la box.
2. Au premier lancement de Kuuma TV, choisissez **Avec mon téléphone (copier-coller)**. Un QR code s'affiche.
3. Scannez-le avec l'appareil photo du téléphone. Une page s'ouvre.
4. Collez le lien, ou bien les trois identifiants, puis **Envoyer à Kodi**.

Kodi vérifie l'abonnement et affiche vos chaînes. La page se ferme toute seule après l'envoi, ou au bout de cinq minutes.

**Si Kodi tourne sur ce même téléphone ou sur une tablette** : touchez **Ouvrir la page sur cet appareil**, collez, envoyez, puis retournez dans Kodi. L'envoi se termine à votre retour.

#### Sans téléphone
Choisissez **Des identifiants** ou **Un lien M3U** et tapez-les à la télécommande, ou **Un fichier M3U** pour lire une liste posée sur une clé USB ou dans la mémoire de l'appareil.

**Ne publiez jamais vos identifiants ni votre lien M3U** : toute personne qui les a peut se servir de votre abonnement.

### Regarder la télé
En haut, trois onglets : **TV en direct**, **Films** et **Séries**. À gauche, les catégories. À droite, les chaînes et le programme de celle que vous pointez.

#### Pendant une chaîne
- **Haut** ou **Bas** : changer de chaîne.
- **Gauche** : revenir à la chaîne d'avant.
- **Droite** : afficher le nom de la chaîne et le programme.
- **OK**, ou un toucher sur l'écran : ouvrir la liste des chaînes, avec les boutons favori, son et sous-titres.
- **Retour** : quitter le direct.

Si une chaîne se fige, Kuuma TV la relance toute seule.

#### Le programme télé
Il s'affiche si votre fournisseur le donne. Depuis une chaîne, allez à droite pour parcourir la suite de la journée. Un appui sur **OK** montre le résumé.

### Films et séries
- **OK** sur une affiche ouvre la fiche : résumé, acteurs, note du fournisseur.
- Un film arrêté en route propose **Reprendre** là où vous étiez, ou **Depuis le début**.
- Pour une série, les épisodes d'une saison s'enchaînent tout seuls.
- **Reprendre**, en haut à gauche, rassemble ce que vous avez commencé.

#### Favoris et recherche
- **Appui long** sur une chaîne ou un titre : l'ajouter aux favoris, ou l'en retirer.
- **Recherche** porte sur l'onglet ouvert. La première recherche de la journée est plus longue, car Kuuma TV lit tout le catalogue. Les suivantes sont immédiates.

### Votre clé d'accès
En bas à droite de l'accueil, vous voyez la date d'expiration de l'abonnement, si le fournisseur la donne. Le bouton **Recharger la clé** permet de :

- **Actualiser les chaînes, films et séries** ;
- **Entrer une nouvelle clé** après un renouvellement, vos favoris restent ;
- **Ajouter un autre abonnement**, et passer de l'un à l'autre ;
- **Renommer** ou **Retirer cet abonnement**.

### Profils et réglages
**Les profils** : le bouton en forme de personnage, en haut. Chacun a ses favoris et ses reprises. Vous pouvez les renommer et en ajouter.

**Le code adulte** : les catégories pour adultes sont cachées d'office. Pour les voir, ouvrez les réglages, puis **Afficher les catégories adultes**. Vous choisissez un code la première fois. Elles se cachent à nouveau quand on ferme Kuuma TV. Kuuma TV les reconnaît à leur nom : vérifiez qu'aucune ne passe au travers.

**L'appli VPN** : Kodi ne fait pas de VPN lui-même. Sur Android et Fire TV, ce réglage ouvre l'appli VPN déjà installée sur l'appareil.

**Le format du direct** : laissez **Normal (TS)**. Essayez **HLS** seulement si des chaînes ne passent pas.

### Avec plusieurs box
[Kuuma Sync](https://kuumasensei.github.io/kuuma/guide.html) partage les profils, les favoris et les films et séries à reprendre. Il faut avoir ouvert Kuuma TV une première fois sur chaque box. Le code adulte et les dernières chaînes restent propres à chaque box.

Il peut aussi partager l'abonnement : vous l'entrez une fois, les autres box le reçoivent. Dans les réglages de Kuuma Sync, activez **Partager l'abonnement IPTV** sur chaque box concernée.

- Vos identifiants passent alors par votre espace privé GitHub, chiffrés avec votre mot de passe Kuuma Sync. Choisissez-le long.
- **Retirer cet abonnement** le retire aussi des autres box. Pour l'enlever d'une seule, coupez d'abord l'option sur celle-là.
- Beaucoup d'abonnements n'acceptent qu'un écran à la fois, même partagés entre plusieurs box.

### Si ça coince
- **« Le serveur refuse ces identifiants »** : vérifiez le nom, le mot de passe et les majuscules, puis la date de fin de l'abonnement.
- **« Le serveur ne répond pas »** : vérifiez l'adresse et la connexion internet. Le fournisseur est peut-être en panne : réessayez plus tard.
- **« Cette chaîne ne répond pas »** : essayez-en une autre. Si aucune ne marche, vérifiez que l'abonnement ne sert pas déjà sur un autre écran, puis essayez le format **HLS**.
- **L'image saccade** : essayez la même chaîne en qualité plus basse, si votre fournisseur en propose une.
- **Pas de programme avec un lien M3U** : **Recharger la clé**, puis **Lien du programme télé (XMLTV)**, si votre fournisseur vous en a donné un.
- **La page ne s'ouvre pas sur le téléphone** : vérifiez qu'il est sur le même wifi que la box, et coupez le VPN le temps de la saisie.
- **Code adulte oublié** : retirez tous les abonnements, puis remettez-les.

Vos identifiants restent sur votre appareil, mais Kodi les note aussi dans son journal : ne partagez pas le fichier kodi.log.

## 5. Nouvelle box ou box réinitialisée

1. Installez le dépôt, puis Kuuma, Kuuma Music et Kuuma Sync (partie 1), sans oublier les deux redémarrages de Kodi.
2. Tapez la même clé et le même mot de passe que sur les autres box, puis **Kuuma Sync : synchroniser**.
3. Ouvrez Kuuma Music une fois : vos favoris et vos derniers titres arrivent à la synchronisation suivante.

---

Kuuma, Kuuma TV, Kuuma Music et Kuuma Sync sont gratuits. S'ils vous rendent service, vous pouvez offrir un café : [ko-fi.com/kuumasensei](https://ko-fi.com/kuumasensei)
