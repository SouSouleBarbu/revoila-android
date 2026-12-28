# Revoilà pour Android

**Version de test 1.0-alpha28** · Android 8 ou plus récent · 30 langues

[Télécharger Revoilà pour Android](https://github.com/SouSouleBarbu/revoila-android/releases/latest/download/Revoila.apk)

Ce dépôt distribue l’application signée et sa notice de test. Vérifiez la provenance du fichier avant de l’installer. Pour une mise à jour, gardez l’application existante et installez la nouvelle version par-dessus.

## Répéter un rappel

Mettez à jour tous vos téléphones avant de synchroniser les nouveaux calendriers.

1. Choisissez un moment et ouvrez **Répétition → Chaque jour → Ajouter un horaire**. Vous pouvez garder 5 h et 18 h sur une même fiche et choisir des jours différents pour chaque heure en mode hebdomadaire.
2. Avec **Chaque mois**, cochez plusieurs jours de 1 à 31. Avec **Chaque année**, ouvrez **Ajouter une date**, choisissez un mois et cochez des jours. Vous pouvez changer de mois avant de valider. Le 31 avril tombe le 30 avril. Le 29 février tombe le 28 les années ordinaires. Deux dates ramenées au même jour donnent une seule alerte par horaire.
3. Sélectionnez un lieu. Si seul **Maintenant** était sélectionné, la répétition passe sous le lieu. Avec un moment et un lieu, **Combiner les deux ?** laisse place à **ET / OU**. Réglez les deux répétitions séparément.
4. Pour le lieu, gardez **Une seule fois** ou choisissez **À chaque passage** ou **La première fois**. Vous retrouvez les mêmes jours, dates, intervalles et fins. Ajoutez une heure **À partir de** ou gardez toute la journée.

Avec **À chaque passage**, lundi et mercredi à partir de 18 h, chaque retour ces jours-là compte jusqu’à minuit. Avec **La première fois**, le 5 et le 20 à partir de 18 h, un premier retour le 6 à 9 h compte pour le 5. Le rappel se réarme le 20 à 18 h.

Avec **ET** et 18 h chaque jour, la première arrivée peut avoir lieu le lendemain matin. Pour être averti à chaque retour entre 18 h et 20 h, choisissez **À chaque passage → Date et heure** et fixez la fin à 20 h. Un retour à 20 h est hors créneau. Vous pouvez aussi fixer un nombre de passages par créneau. Avec plusieurs horaires, la même durée s’applique à chaque ouverture et la fin ne peut pas dépasser l’ouverture suivante.

Avec **OU**, les deux répétitions peuvent chacune déclencher une alerte. Terminer l’une laisse les autres disponibles. Les alertes géographiques dépendent de la détection locale par Android.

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
3. Pour un rappel ponctuel, choisissez **Arrivée**. Avec **ET**, la première entrée à partir de 18 h déclenche le rappel. Une arrivée avant 18 h ne suffit pas. Avec **OU**, le rappel se déclenche à votre arrivée ou à 18 h, selon ce qui arrive en premier.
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

APK 1.0-alpha28 · SHA-256 `629ed7e5ef6a6c756a2f4be998ea0730fae758c47f63cb7c8799187194e6b651`

Nom de package `com.sousoulebarbu.revoila` · Certificat de signature SHA-256 `f1bed7044208319e29d2d2e306b100dc45c4681723a6175bb409fd36ad0d714b`

[Assistance et accès au test](mailto:revoila@assouly.fr)
