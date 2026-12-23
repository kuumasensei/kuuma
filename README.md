# Kuuma

Guide en page web : https://kuumasensei.github.io/kuuma/guide.html  
Tutos (épingler, organiser, régler Kuuma) : https://kuumasensei.github.io/kuuma/tutos.html

Un skin Kodi sombre et épuré, pour la télécommande comme pour l'écran tactile, et Kuuma Sync, qui garde le même suivi sur toutes vos box. Pour Kodi 20 (Nexus) et Kodi 21 (Omega).

## 1. Installer le dépôt Kuuma

À faire une seule fois sur chaque box. Ensuite, Kuuma et Kuuma Sync se mettent à jour tout seuls.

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

### Installer Kuuma et Kuuma Sync

1. Toujours dans **Extensions** : **Installer depuis un dépôt**, puis **Dépôt Kuuma**.
2. **Skin**, puis **Kuuma**, puis **Installer**. Acceptez de passer à Kuuma.
3. Revenez au Dépôt Kuuma : **Services**, puis **Kuuma Sync**, puis **Installer**.

Le dépôt donne automatiquement la bonne version selon que la box est en Kodi 20 ou en Kodi 21.

**Quand tout est installé, redémarrez Kodi une dernière fois** (quittez-le complètement, puis rouvrez-le). Sans ce redémarrage, Kodi peut se bloquer ou se fermer tout seul.

## 2. Kuuma Sync

Kuuma Sync garde le même suivi sur toutes vos box : « déjà vu », reprise, liste « en cours » et favoris de Catch-up TV & More et des extensions vidéo prises en charge, favoris Kodi, et réglages de Kuuma (menu, rangées de l'accueil, accueils de section, couleurs, options). Le mode tactile reste propre à chaque appareil.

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

Dans les réglages de Kuuma Sync, chaque partie se décoche séparément : les replays Catch-up TV, les extensions vidéo, les favoris Kodi, les réglages de Kuuma. On y règle aussi la fréquence en minutes.

### Si ça coince

Regardez la ligne affichée sous **Kuuma Sync : synchroniser**.

- **« À configurer : clé GitHub et mot de passe »** : la clé ou le mot de passe n'a pas été tapé.
- **« Mot de passe différent de celui des autres box »** : retapez le mot de passe, une seule lettre de différence suffit à bloquer.
- **« Clé GitHub refusée »** : la clé est mal recopiée, ou elle a été supprimée sur GitHub. Créez-en une nouvelle de la même façon et tapez-la sur toutes les box.
- **« Pas de connexion à GitHub »** : la box n'a pas internet à ce moment-là. Ça repart tout seul.

## 3. Nouvelle box ou box réinitialisée

1. Installez le dépôt, puis Kuuma et Kuuma Sync (partie 1), sans oublier les deux redémarrages de Kodi.
2. Tapez la même clé et le même mot de passe que sur les autres box, puis **Kuuma Sync : synchroniser**.

---

Kuuma et Kuuma Sync sont gratuits. S'ils vous rendent service, vous pouvez offrir un café : [ko-fi.com/kuumasensei](https://ko-fi.com/kuumasensei)
