---
title: Politique de confidentialité — VPS Check
lang: fr
permalink: /politique-de-confidentialite/
---

# Politique de confidentialité — VPS Check

Dernière mise à jour : 29 décembre 2026

VPS Check est une application Android indépendante, **non officielle**, qui suit la disponibilité des VPS
d'OVHcloud et des serveurs Hetzner Cloud. Elle n'est affiliée à aucune de ces sociétés, ni approuvée ou sponsorisée
par elles.

**Éditeur** : Maketo593 — **Contact** : maketo593@gmail.com

## En résumé
- Pas de compte, pas de publicité, pas de statistiques d'usage, pas de pistage.
- Vos réglages (filtres, devise, langue, alertes) restent **sur votre téléphone**.
- Nous ne collectons **aucune donnée personnelle** et n'en stockons aucune sur nos serveurs.

## Données traitées

### Sur votre téléphone (stockage local)
Filtres de surveillance, devise et choix HT/TTC, langue, activation des alertes, dernier stock lu, et une liste
technique des alertes déjà affichées (anti-doublon, quelques minutes). Ces données ne quittent pas l'appareil et sont
supprimées à la désinstallation de l'application.

### Appels réseau de l'application
- **API publique d'OVHcloud** : l'application lit le stock et le catalogue de prix (sans authentification). OVHcloud
  voit, comme pour toute requête web, l'adresse IP de votre appareil. Voir la politique de confidentialité d'OVHcloud.
- **Firebase Realtime Database (Google)** : l'application y lit le stock et les prix Hetzner, publiés par notre
  serveur, même si vous n'activez pas les alertes. Elle n'y envoie rien vous concernant ; Google voit, comme pour toute
  requête web, l'adresse IP de votre appareil. Hetzner ne reçoit aucune requête de votre téléphone.
- **Firebase Cloud Messaging (Google)** : service utilisé pour recevoir les alertes (voir ci-dessous).

### Alertes de remise en stock
Quand vous activez les alertes, l'application s'abonne à un **sujet (topic) Firebase Cloud Messaging** commun à tous
les utilisateurs. Un serveur que nous exploitons vérifie le stock toutes les 1 à 2 minutes et publie les
changements sur ce sujet, **sans connaître les destinataires**.
- Le **serveur ne stocke ni identifiant d'appareil, ni jeton, ni adresse IP** d'utilisateur, et ne connaît pas vos
  filtres : ceux-ci sont appliqués sur votre téléphone.
- Pour acheminer les messages, Google (Firebase Cloud Messaging et Firebase Installations) attribue à l'application
  un identifiant d'installation et un jeton d'enregistrement, et traite votre adresse IP. Ce traitement est réalisé par
  Google, selon sa [politique de confidentialité](https://policies.google.com/privacy) et les conditions de Firebase.
- Les services d'analyse de Firebase sont **désactivés**. L'abonnement est retiré quand vous coupez les alertes.

### Autorisation de notification
Android 13 et plus demande l'autorisation d'afficher des notifications ; elle sert uniquement aux alertes.

## Ce que nous ne faisons pas
Nous ne vendons ni ne partageons de données, n'affichons pas de publicité, ne créons pas de profil et ne collectons
ni localisation, ni contacts, ni identifiant publicitaire.

## Conservation et suppression
Rien n'est conservé sur notre serveur. Pour supprimer les données du téléphone : coupez les alertes
(désabonnement), puis désinstallez l'application ou effacez ses données dans les réglages Android.

Cela n'efface pas l'identifiant d'installation que Google (Firebase) a attribué si vous avez activé les alertes.
Il ne contient ni votre nom ni votre adresse e-mail. Il est conservé et supprimé par Google selon ses
règles (voir sa politique de confidentialité, liée plus haut).

## Vos droits
Comme nous ne détenons aucune donnée personnelle vous concernant, il n'y a rien à consulter ou à effacer chez nous.
Pour toute question, ou pour exercer vos droits (RGPD) sur les données traitées par Google, voir sa politique, ou
écrivez-nous : maketo593@gmail.com.

## Enfants
L'application ne s'adresse pas spécifiquement aux enfants et ne collecte aucune donnée.

## Modifications
Toute modification sera publiée sur cette page avec une nouvelle date. Version anglaise : [Privacy policy]({{ '/privacy-policy/' | relative_url }}).
