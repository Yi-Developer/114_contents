# Politique de confidentialité

Dernière mise à jour : 12 novembre 2026

Cette politique explique quelles données l’application « 114 » (le Coran avec analyse mot à mot) traite, pourquoi, et comment vous pouvez les contrôler. Je développe et maintiens l’application seul, donc « je » dans ce texte désigne le développeur.

## Sans compte

L’application fonctionne sans connexion. Les signets, les mots enregistrés, votre position et votre progression de lecture ainsi que les paramètres sont stockés uniquement sur votre appareil. Je ne les reçois pas.

## Connexion avec Google

Si vous vous connectez avec Google, je reçois votre nom, votre adresse e-mail, votre photo de profil et l’identifiant de votre compte via [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Je les utilise pour afficher votre profil et synchroniser vos données entre vos appareils.

## Synchronisation

Après la connexion, les éléments suivants sont envoyés et stockés sur mon serveur ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) : signets, mots enregistrés, position et progression de lecture, ainsi que vos discussions avec l’assistant IA et l’historique de vos questions. Ainsi, vos données restent en sécurité et disponibles sur tous vos appareils. Lorsque vous vous déconnectez, vos données sont d’abord enregistrées sur le serveur, puis supprimées du téléphone.

## Assistant IA (Premium)

Votre question, les messages précédents de cette discussion, le texte du verset ou du mot sur lequel porte la question et la langue de l’application sont envoyés à mon serveur, puis de là à un service d’intelligence artificielle pour obtenir une réponse. Merci de ne pas inclure d’informations personnelles dans vos questions. Le nombre de questions par jour est comptabilisé pour la limite de votre abonnement.

## Achats

Les abonnements sont gérés par [Google Play](https://play.google.com/about/play-terms/). [Google](https://policies.google.com/privacy) traite vos données de paiement ; je ne les vois jamais. Mon serveur reçoit de l’application les données d’achat (l’identifiant du produit et le jeton d’achat) afin de vérifier l’abonnement auprès de Google et d’activer Premium.

## Mémorisation et mode Réciter

Dans la section Mémorisation, votre progression (les sourates que vous apprenez, le mode et le pourcentage) est stockée uniquement sur votre appareil et n’est pas envoyée au serveur. Le mode Construction ne transmet aucune donnée.

En mode Réciter, l’application vous écoute réciter une sourate de mémoire et la compare au texte. Cela nécessite le micro : l’application demande l’autorisation la première fois que vous activez le mode, et le micro ne fonctionne que pendant la vérification. Votre voix n’est pas enregistrée et ne m’est pas envoyée.

- Si vous avez téléchargé le modèle de reconnaissance (bouton du mode Réciter, environ 60 Mo), la récitation est reconnue directement sur votre téléphone, sans Internet. Le modèle est whisper-base-ar-quran de Tarteel AI (licence Apache-2.0) ; il est téléchargé depuis [Hugging Face](https://huggingface.co/privacy).
- Tant que le modèle n’est pas téléchargé, la reconnaissance vocale intégrée du téléphone est utilisée (Google sur Android, Apple sur iPhone). Elle peut envoyer l’audio aux serveurs de son entreprise selon les règles de celle-ci : [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Textes et audio téléchargés

- Les textes de l’interface, les traductions des mots et ce document sont téléchargés depuis [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- L’audio des versets est chargé depuis [everyayah.com](https://everyayah.com) ; l’audio des sourates et la liste des récitateurs proviennent de [mp3quran.net](https://mp3quran.net).
- Le modèle de reconnaissance du mode Réciter provient de [Hugging Face](https://huggingface.co/privacy), uniquement si vous le téléchargez.

Ces services voient votre adresse IP, comme tout site web que vous ouvrez. Je ne partage avec eux aucune autre information vous concernant.

## Ce que je ne fais pas

- Je n’affiche pas de publicité et n’utilise pas d’identifiants publicitaires.
- Je ne vends pas vos données et ne les partage pas à des fins marketing.
- Je ne demande pas l’accès à vos contacts, à l’appareil photo ni à la localisation. Le micro est utilisé uniquement pour le mode Réciter et seulement avec votre autorisation.

## Conservation et suppression

Les données sur mon serveur sont conservées tant que vous avez un compte. Vous pouvez supprimer votre compte dans votre profil : vos données sur le serveur (données synchronisées, statut Premium, compteurs) et le compte lui-même seront supprimés. Les données stockées uniquement sur votre appareil sont supprimées lorsque vous désinstallez l’application.

## Modifications

Si cette politique change, la nouvelle version apparaîtra dans l’application et la date en haut sera mise à jour.

## Contact

Questions sur vos données : [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Voir aussi les [Conditions d’utilisation](terms).
