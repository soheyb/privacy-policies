# YOMI — Privacy Policy

**Last updated:** 4 December 2026  
App: YOMI · Package: `com.soheyb.yomi`

> **YOMI has no accounts and no advertising.** Your progress is stored on your device, and we have no server. Information can leave your device in four ways: anonymous statistics about the steps you reach in the game, which you can refuse; a report sent to Unity Technologies when you **buy** the paid content; if you are signed in to Google Play Games, a copy of your progress saved to your Google account; and, if Android's backup is switched on, a copy of your save made by Android in your Google account. All four are explained below.

## What the app stores on your device

YOMI keeps one save file (`profile.json`, with a backup copy) in the app's private storage on your device. It contains your learning progress and settings:

- which kana you have learned and when they are next due for review;
- your runs, score, best depth, coins, relics, Ascension records and creature compendium;
- your preferences: language, music, sound effects, Japanese voice, screen effects;
- whether you have purchased the paid content.

This file is never sent to us. We have no server. Uninstalling YOMI deletes it from your device.

The game engine (Unity) may also keep small technical preferences in the app's private storage. 

## Android backup

YOMI allows Android's standard backup. Depending on your Android settings, Android's backup service, run by Google, may keep a copy of the app's save file and preferences in your Google account, and restore it if you reinstall YOMI or set up a new phone. This is done by Android and Google, not by YOMI: we never receive that copy, and it is covered by the [Google Privacy Policy](https://policies.google.com/privacy). You can switch the backup off in your Android settings, and delete existing backups from your Google account. 

## Saving your progress to your Google account

If you are signed in to Google Play Games, YOMI saves your progress to your Google account, so you can pick it up again on another phone or after a reinstall. What is saved: what you have learned and your review schedule, your records and coins, the log of your descents with their dates, the announcements you have already seen, the name you may have written on your diplomas, and a random identifier made by the game, only used to tell your phones apart; it is not the advertising ID. It is sent to Google through Google Play Games Services, encrypted in transit, and stored in the game's saved-games space on your account. We, the developers, never receive it and cannot read it. It is not sent if you are not signed in, and the game works the same without it. The purchase of the full version, your settings (sound, voice, language, reminder) and your choice about anonymous statistics are not saved there. Your finger tracings and your answers themselves are not kept: only their result counts in the memory of each character. You can delete this copy from the settings of the Google Play Games app. Google's handling of it is covered by the [Google Privacy Policy](https://policies.google.com/privacy).

## Anonymous statistics

YOMI uses **Google Analytics for Firebase**, a service provided by Google, to learn where players stop, so that the game can be improved. It records which steps of the game are reached: the end of the intro, the first lesson, each completed level of the school, the end of a run (its result, depth and alphabet), a defeated lord, and the screen that presents the paid content. Firebase also records on its own when the app is opened, how long sessions last and whether players come back on the following days, app updates, and the purchase of the paid content through Google Play. Two properties are attached: the language you play in, and whether you have bought the paid content.

**What is never sent:** what you write or trace, your answers, your save file. No advertising identifier is collected (the permission is removed from the app), and there is no account.

**What comes with these statistics:** a random identifier created by Firebase for this installation (reset when you uninstall), your device model, Android version, app version and language, and the approximate country or region that Google derives from the connection.

**Your choice.** In the European Union, the European Economic Area, the United Kingdom and Switzerland (and whenever the country cannot be determined), YOMI asks before sending anything, once, after the intro. Elsewhere, statistics are on by default. Everywhere, **Settings › Anonymous statistics** turns them off at any time; nothing is sent while they are off.

Google processes this data on our behalf. Event-level data is kept for 14 months, then deleted automatically; it is covered by the [Google Privacy Policy](https://policies.google.com/privacy) and by [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). Because these statistics are not linked to your identity, we cannot find the ones that concern you; turning them off, or uninstalling the app, stops them.

## Purchases

YOMI is free, and offers a single optional one-time purchase that unlocks the katakana content, and what is added to it later. Payment is handled entirely by **Google Play**. We never see, receive or store your payment details. Google's handling of the transaction is covered by the [Google Privacy Policy](https://policies.google.com/privacy).

### What the purchase library sends to Unity

The app talks to Google Play through **Unity In-App Purchasing** (version 5.4.4), a library made by Unity Technologies. Each time a purchase goes through one of the following steps, this library sends a report over an encrypted connection (HTTPS) to Unity's servers (`prd.insights.analytics.unity3d.com`):

- when you tap the button to buy;
- when Google Play reports the payment;
- when the purchase fails or is cancelled;
- when the purchase is confirmed.

Finding, at start-up, a purchase you already own and that is already confirmed does not send this report. A purchase that still needs confirming (for example a payment that completed while the app was closed) sends the confirmation report when the app confirms it. 

Each report can contain:

- **about the purchase**: the product (its identifier, name, description, type), its displayed price, price and currency, the transaction identifier and, once the purchase is confirmed, the purchase record issued by Google Play (order number, purchase token, purchase time, purchase state) and its signature. If the purchase fails, it also contains the failure reason;
- **about the device and the app**: device model, Android version, system language and language list, total storage space, the time the device was last started, the app's package name and version, the engine version, the time the app was installed and how it was installed;
- **identifiers**: a random identifier generated for each report, a timestamp, and an installation identifier created by Unity's services for this installation of the app. 

The report does **not** contain your name, your email address, your Google account or your payment card. It does not contain your advertising ID: Unity's library only reads it after advertising consent, and YOMI never asks for it.

Unity receives these reports under Unity's Developer Data framework and its own [Privacy Policy](https://unity.com/legal/privacy-policy). We have no access to them: the app is not linked to any Unity dashboard, and we receive no copy. 

## The game engine

YOMI is built with the Unity engine. In this project, Unity's own analytics, crash reporting, performance reporting and advertising services are switched off, and the project is not linked to Unity's cloud services. The statistics described above come from Google Analytics for Firebase, not from Unity. 

## Japanese pronunciation

The game can read kana aloud using the **text-to-speech engine of your own device**. YOMI sends the character to be spoken to that system engine and nothing else. Depending on your device settings, that engine may be provided by Google or another vendor and may process text on their systems. This is governed by your device's speech settings, not by YOMI. You can turn the voice off at any time in the game settings.

## Children

YOMI is not directed at children under 13 and does not knowingly collect any information from them. The purchase reports and the anonymous statistics described above are the same for every user; they do not identify a person.

## Permissions

The app requests no permission for camera, microphone, contacts, location or storage beyond its own files. It uses:

- **network access**: for Google Play billing, the purchase reports and the anonymous statistics described above;
- **network status**: to check whether a connection is available before contacting Google Play or sending statistics;
- **vibration**: for short haptic feedback in the game;
- **keeping the device awake** (wake lock) and the **Google Play install referrer service**: added by the Firebase library, to send statistics reliably and to know which version of the app was installed;
- the **Google Play billing** permission, required to sell the paid content.

## Your choices and deletion

- You can play the whole free part without buying anything. If you never buy, no purchase report is sent.
- You can refuse the anonymous statistics, or turn them off at any time in **Settings › Anonymous statistics**.
- Uninstalling YOMI deletes everything stored on your device. A copy kept by Android backup in your Google account is managed in your Android and Google settings.
- You can use YOMI without signing in to Google Play Games: nothing is then saved to your account. If you are signed in, you can delete the saved progress from the settings of the Google Play Games app.
- We do not hold any data that identifies you, so there is nothing we can delete on our side. For the purchase reports held by Unity, you can contact Unity through its [privacy page](https://unity.com/legal/privacy-policy), or write to us and we will help you.

## Changes

If this policy changes, the new version will be published on this page with a new date above. Any change that affects what the app collects will be announced in the app's release notes. This version (4 December 2026) replaces the policy of 26 November 2026 and adds the saving of your progress to your Google account (Google Play Games). The policy of 26 November 2026 added the anonymous statistics (Google Analytics for Firebase). The policy of 30 October 2026 replaced that of 26 August 2026: the change of game engine introduced the purchase reports described above, and the save may now be copied by Android's backup.

## Contact

Questions about this policy: [soheyb.alouach@gmail.com](mailto:soheyb.alouach@gmail.com)

---

# YOMI — Politique de confidentialité

**Dernière mise à jour :** 4 décembre 2026  
Application : YOMI · Package : `com.soheyb.yomi`

> **YOMI n'a ni compte ni publicité.** Votre progression est enregistrée sur votre appareil, et nous n'avons aucun serveur. Des informations peuvent en sortir de quatre façons : des statistiques anonymes sur les étapes que vous franchissez dans le jeu, que vous pouvez refuser ; un rapport envoyé à Unity Technologies quand vous **achetez** le contenu payant ; si vous êtes connecté à Google Play Jeux, une copie de votre progression enregistrée sur votre compte Google ; et, si la sauvegarde d'Android est activée, une copie de votre sauvegarde faite par Android dans votre compte Google. Les quatre sont détaillées ci-dessous.

## Ce que l'application enregistre sur votre appareil

YOMI conserve un seul fichier de sauvegarde (`profile.json`, avec une copie de secours) dans l'espace privé de l'application, sur votre appareil. Il contient votre progression et vos réglages :

- les kana que vous avez appris et la date de leur prochaine révision ;
- vos parties, votre score, votre profondeur record, vos pièces, vos reliques, vos records d'Ascension et votre bestiaire ;
- vos préférences : langue, musique, bruitages, voix japonaise, effets d'écran ;
- le fait que vous ayez acheté ou non le contenu payant.

Ce fichier ne nous est jamais transmis : nous n'avons aucun serveur. Désinstaller YOMI le supprime de votre appareil.

Le moteur du jeu (Unity) peut aussi garder quelques préférences techniques dans l'espace privé de l'application. 

## Sauvegarde Android

YOMI autorise la sauvegarde standard d'Android. Selon vos réglages Android, le service de sauvegarde d'Android, géré par Google, peut conserver dans votre compte Google une copie du fichier de sauvegarde et des préférences de l'application, et la restaurer si vous réinstallez YOMI ou configurez un nouveau téléphone. C'est Android et Google qui s'en chargent, pas YOMI : nous ne recevons jamais cette copie, et elle relève de la [politique de confidentialité de Google](https://policies.google.com/privacy). Vous pouvez désactiver la sauvegarde dans les réglages d'Android, et supprimer les sauvegardes existantes depuis votre compte Google. 

## Sauvegarde de votre progression sur votre compte Google

Si vous êtes connecté à Google Play Jeux, YOMI enregistre votre progression sur votre compte Google : vous la retrouvez sur un autre téléphone, ou après une réinstallation. Ce qui est enregistré : ce que vous avez appris et le calendrier de vos révisions, vos records et vos pièces, le carnet de vos descentes avec leurs dates, les annonces déjà vues, le nom que vous avez pu écrire sur vos diplômes, et un identifiant aléatoire propre au jeu, qui sert seulement à distinguer vos téléphones ; ce n'est pas l'identifiant publicitaire. Cette copie part chez Google par Google Play Jeux, chiffrée pendant le transfert, et reste dans l'espace de sauvegarde du jeu sur votre compte. Nous, les créateurs du jeu, ne la recevons jamais et ne pouvons pas la lire. Rien ne part si vous n'êtes pas connecté, et le jeu fonctionne de la même façon sans elle. L'achat de la version complète, vos réglages (son, voix, langue, rappel) et votre choix sur les statistiques anonymes n'y sont pas enregistrés. Le tracé au doigt et vos réponses elles-mêmes ne sont pas conservés ; seul leur résultat compte dans la mémoire de chaque signe. Vous pouvez supprimer cette copie depuis les paramètres de l'application Google Play Jeux. Ce que Google en fait relève de la [politique de confidentialité de Google](https://policies.google.com/privacy).

## Statistiques anonymes

YOMI utilise **Google Analytics for Firebase**, un service fourni par Google, pour savoir où les joueurs s'arrêtent et améliorer le jeu. Il enregistre les étapes du jeu atteintes : la fin de l'intro, le premier cours, chaque niveau terminé de l'école, la fin d'une descente (son résultat, sa profondeur et son alphabet), un seigneur vaincu, et l'écran qui présente le contenu payant. Firebase enregistre aussi, de lui-même, l'ouverture de l'application, la durée des sessions, le retour des joueurs les jours suivants, les mises à jour de l'application et l'achat du contenu payant par Google Play. Deux propriétés y sont attachées : la langue dans laquelle vous jouez, et le fait que vous ayez acheté ou non le contenu payant.

**Ce qui n'est jamais envoyé :** ce que vous écrivez ou tracez, vos réponses, votre fichier de sauvegarde. Aucun identifiant publicitaire n'est collecté (l'autorisation est retirée de l'application), et il n'y a aucun compte.

**Ce qui accompagne ces statistiques :** un identifiant aléatoire créé par Firebase pour cette installation (remis à zéro à la désinstallation), le modèle de votre appareil, la version d'Android, la version et la langue de l'application, et le pays ou la région approximatifs que Google déduit de la connexion.

**Votre choix.** Dans l'Union européenne, l'Espace économique européen, le Royaume-Uni et la Suisse (et chaque fois que le pays ne peut pas être déterminé), YOMI demande avant d'envoyer quoi que ce soit, une seule fois, après l'intro. Ailleurs, les statistiques sont activées par défaut. Partout, **Réglages › Statistiques anonymes** les désactive à tout moment ; rien n'est envoyé tant qu'elles sont désactivées.

Google traite ces données pour notre compte. Les données d'événements sont conservées 14 mois, puis supprimées automatiquement ; elles relèvent de la [politique de confidentialité de Google](https://policies.google.com/privacy) et de [la façon dont Google utilise les informations des sites ou applications qui utilisent ses services](https://policies.google.com/technologies/partner-sites). Ces statistiques n'étant pas liées à votre identité, nous ne pouvons pas retrouver celles qui vous concernent ; les désactiver, ou désinstaller l'application, les arrête.

## Achats

YOMI est gratuit et propose un unique achat facultatif, qui débloque le contenu katakana et ce qui s'y ajoutera ensuite. Le paiement est intégralement traité par **Google Play**. Nous ne voyons, ne recevons et ne stockons aucune donnée de paiement. Le traitement par Google relève de la [politique de confidentialité de Google](https://policies.google.com/privacy).

### Ce que la bibliothèque d'achat transmet à Unity

L'application dialogue avec Google Play par **Unity In-App Purchasing** (version 5.4.4), une bibliothèque d'Unity Technologies. À chacune des étapes suivantes d'un achat, cette bibliothèque envoie un rapport, par une connexion chiffrée (HTTPS), aux serveurs d'Unity (`prd.insights.analytics.unity3d.com`) :

- quand vous touchez le bouton d'achat ;
- quand Google Play signale le paiement ;
- quand l'achat échoue ou est annulé ;
- quand l'achat est confirmé.

Retrouver au démarrage un achat que vous possédez déjà, et déjà confirmé, n'envoie pas ce rapport. Un achat qui reste à confirmer (par exemple un paiement abouti pendant que l'application était fermée) envoie le rapport de confirmation quand l'application le confirme. 

Chaque rapport peut contenir :

- **sur l'achat** : le produit (identifiant, nom, description, type), son prix affiché, son montant et sa monnaie, l'identifiant de la transaction et, une fois l'achat confirmé, le justificatif d'achat émis par Google Play (numéro de commande, jeton d'achat, date d'achat, état de l'achat) avec sa signature ; en cas d'échec, la raison de l'échec ;
- **sur l'appareil et l'application** : le modèle de l'appareil, la version d'Android, la langue du système et la liste des langues, l'espace de stockage total, l'heure du dernier démarrage de l'appareil, le nom de paquet et la version de l'application, la version du moteur, la date d'installation de l'application et son mode d'installation ;
- **des identifiants** : un identifiant aléatoire propre à chaque rapport, un horodatage, et un identifiant d'installation créé par les services d'Unity pour cette installation de l'application. 

Le rapport ne contient **pas** votre nom, votre adresse e-mail, votre compte Google ni votre carte de paiement. Il ne contient pas votre identifiant publicitaire : la bibliothèque d'Unity ne le lit qu'après un consentement publicitaire, que YOMI ne demande jamais.

Unity reçoit ces rapports dans le cadre de son « Developer Data framework » et de sa propre [politique de confidentialité](https://unity.com/legal/privacy-policy). Nous n'y avons pas accès : l'application n'est reliée à aucun tableau de bord Unity, et nous n'en recevons aucune copie. 

## Le moteur du jeu

YOMI est construit avec le moteur Unity. Dans ce projet, les services propres à Unity de mesure d'audience, de rapports de plantage, de rapports de performance et de publicité sont désactivés, et le projet n'est relié à aucun service en ligne d'Unity. Les statistiques décrites plus haut viennent de Google Analytics for Firebase, pas d'Unity. 

## Prononciation japonaise

Le jeu peut lire les kana à voix haute via le **moteur de synthèse vocale de votre appareil**. YOMI lui transmet le caractère à prononcer, et rien d'autre. Selon les réglages de votre appareil, ce moteur peut être fourni par Google ou un autre éditeur et traiter le texte sur ses propres systèmes : cela dépend des réglages vocaux de votre téléphone, pas de YOMI. La voix peut être désactivée à tout moment dans les réglages du jeu.

## Enfants

YOMI ne s'adresse pas aux enfants de moins de 13 ans et ne collecte sciemment aucune information les concernant. Les rapports d'achat et les statistiques anonymes décrits plus haut sont les mêmes pour tous les utilisateurs : ils n'identifient pas une personne.

## Autorisations

L'application ne demande ni caméra, ni micro, ni contacts, ni localisation, ni accès au stockage au-delà de ses propres fichiers. Elle utilise :

- **l'accès réseau** : pour la facturation Google Play, les rapports d'achat et les statistiques anonymes décrits plus haut ;
- **l'état du réseau** : pour savoir si une connexion est disponible avant de contacter Google Play ou d'envoyer les statistiques ;
- **le vibreur** : pour de courts retours tactiles en jeu ;
- **le maintien de l'appareil éveillé** (wake lock) et **le service de provenance d'installation de Google Play** : ajoutés par la bibliothèque Firebase, pour envoyer les statistiques de façon fiable et savoir quelle version de l'application a été installée ;
- l'autorisation de **facturation Google Play**, nécessaire à la vente du contenu payant.

## Vos choix et la suppression

- Toute la partie gratuite se joue sans rien acheter. Sans achat, aucun rapport d'achat n'est envoyé.
- Vous pouvez refuser les statistiques anonymes, ou les désactiver à tout moment dans **Réglages › Statistiques anonymes**.
- Désinstaller YOMI supprime tout ce qui est enregistré sur votre appareil. Une copie conservée par la sauvegarde Android dans votre compte Google se gère dans vos réglages Android et Google.
- Vous pouvez jouer à YOMI sans vous connecter à Google Play Jeux : rien n'est alors enregistré sur votre compte. Si vous êtes connecté, vous pouvez supprimer la progression enregistrée depuis les paramètres de l'application Google Play Jeux.
- Nous ne détenons aucune donnée qui vous identifie : il n'y a rien à supprimer de notre côté. Pour les rapports d'achat détenus par Unity, vous pouvez contacter Unity depuis sa [page de confidentialité](https://unity.com/legal/privacy-policy), ou nous écrire : nous vous aiderons.

## Modifications

Toute nouvelle version de cette politique sera publiée sur cette page avec une nouvelle date. Tout changement affectant ce que l'application collecte sera annoncé dans les notes de version. Cette version (4 décembre 2026) remplace la politique du 26 novembre 2026 et ajoute la sauvegarde de votre progression sur votre compte Google (Google Play Jeux). Celle du 26 novembre 2026 ajoutait les statistiques anonymes (Google Analytics for Firebase). Celle du 30 octobre 2026 remplaçait la politique du 26 août 2026 : le changement de moteur du jeu avait introduit les rapports d'achat décrits plus haut, et la sauvegarde peut désormais être copiée par la sauvegarde d'Android.

## Contact

Questions : [soheyb.alouach@gmail.com](mailto:soheyb.alouach@gmail.com)
