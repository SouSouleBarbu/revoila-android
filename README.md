# Revoilà pour Android

**Version de test 1.0-alpha26** · Android 8 ou plus récent · 30 langues

[Télécharger Revoilà pour Android](https://github.com/SouSouleBarbu/revoila-android/releases/latest/download/Revoila.apk)

Ce dépôt distribue l’application signée et sa notice de test. Vérifiez la provenance du fichier avant de l’installer. Pour une mise à jour, gardez l’application existante et installez la nouvelle version par-dessus.

## Reporter un rappel de lieu

Sur chaque téléphone, installez cette version avant de reporter un rappel de lieu. Dans la notification ou dans **Rappels → À traiter**, touchez **Reporter**.

- **Arrivée** attend la prochaine entrée dans la zone.
- **Présence** attend que le téléphone détecte une sortie, puis un retour. L’alerte reste masquée tant que vous restez sur place.
- **Départ** attend la prochaine sortie de la zone.

Touchez le bouton au nom du lieu pour confirmer. Ce choix remplace l’heure de cette alerte. Les autres horaires de la série sont conservés. Vous pouvez aussi toucher **Reporter à un autre moment** pour choisir une date ou un délai. Le téléphone doit être autorisé à accéder à la position précise en arrière-plan pour surveiller une zone.

## Créer un rappel

Les boutons **+ Autre** et **+ Autre lieu** ont désormais un contour en tirets. Ils ouvrent les sélecteurs de date et de lieu.

1. Dans **Nouveau**, sous **Déclenchement du rappel**, choisissez un moment, un lieu ou les deux. **Maintenant** est sélectionné à l’ouverture et se désactive dès que vous choisissez un lieu.
2. Touchez **Autre** pour choisir demain à 18 h, puis sélectionnez un favori ou ouvrez la carte avec **Autre lieu**. Vous pouvez aussi commencer par le lieu.
3. Choisissez **Arrivée**. Avec **ET**, la première entrée à partir de 18 h déclenche le rappel. Une arrivée avant 18 h ne suffit pas. Avec **OU**, le rappel se déclenche à votre arrivée ou à 18 h, selon ce qui arrive en premier.
4. Si vous voulez aussi une alerte à 18 h quand vous êtes déjà sur place, choisissez **Présence** et **ET**.
5. Une croix permet de retirer une seule des conditions. Appuyez sur **Programmer** pour enregistrer le rappel.

Mettez tous les téléphones à jour avant d’utiliser les rappels combinés et les séries à plusieurs horaires. Pour le moment, créez et modifiez ces rappels dans Android.

## Vous avez reçu une invitation

Le message reçu contient le rappel et son échéance. Vous pouvez le lire sans installer l’application.

- Pour une alerte sur ce téléphone sans connexion Gmail, ouvrez le fichier `lieu.revoila` joint au message. Vous pouvez aussi le télécharger puis choisir **Paramètres → Ouvrir une invitation** dans Revoilà.
- Vérifiez le message, la date et, le cas échéant, le centre et le rayon du lieu avant d’accepter. Pour un rappel de lieu, autorisez la position précise et l’accès en arrière-plan sur votre téléphone.
- Avec un compte Gmail de test autorisé, Revoilà recherche également les invitations reçues. La première demande une validation. Si elle manque, vérifiez que le message ne se trouve ni dans la corbeille ni dans les spams. Revoilà ignore ces deux dossiers. Vérifiez l’identité de l’expéditeur avant de choisir l’acceptation automatique. Retirez cet accord dans les paramètres quand vous le souhaitez.

## À savoir avant l’essai

Le téléchargement est public. La connexion Gmail reste réservée aux comptes de test autorisés par Google. Vous pouvez commencer en choisissant le mode sans Gmail. Les notifications et les alarmes dépendent des autorisations Android. La réception des invitations dépend du réseau et de la synchronisation de Gmail.

Le choix explicite d’un contact envoie **immédiatement** un e-mail depuis votre boîte Gmail après confirmation. Le message peut comprendre le texte, les pièces jointes choisies et le centre et le rayon du lieu. Le téléphone du destinataire déclenche le rappel après acceptation. Une invitation ne contient pas la position en temps réel du téléphone.

Les téléphones et modules utilisant le même compte Gmail se synchronisent automatiquement. Gmail conserve les favoris (nom, icône, centre et rayon), les réglages partagés et une clé dans un message technique. **Toute application capable de lire ce message peut aussi lire la clé.** Ne transférez pas ces messages. Le mode local vous permet d’essayer l’application sans partager ces données.

APK 1.0-alpha26 · SHA-256 `a3ee8a607fee33080d48a2a5009cbc775a682c7529104c63874e30383e1d8e24`

Nom de package `com.sousoulebarbu.revoila` · Certificat de signature SHA-256 `f1bed7044208319e29d2d2e306b100dc45c4681723a6175bb409fd36ad0d714b`

[Assistance et accès au test](mailto:revoila@assouly.fr)
