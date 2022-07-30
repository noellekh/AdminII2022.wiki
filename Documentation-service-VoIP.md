# Organisation des configurations

Les fichiers de configuration du service Mail se trouve [ici](https://github.com/noellekh/AdminII2022/tree/main/VoIP).

Ils sont organisés de la manière suivante;

* le [Dockerfile](https://github.com/noellekh/AdminII2022/blob/main/VoIP/Dockerfile) reprend les commande pour la création de l'image docker d'Astéries ainsi que les volumes et désigne les fichiers dans les quels se trouvent les configurations.

* dans le dossier [conf](https://github.com/noellekh/AdminII2022/tree/main/VoIP/conf) se trouvent les fichiers de configuration d'Astéries qui sont;

   - [sip.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/sip.conf): configuration      globale d'Astéries

   - [users.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/users.conf): configuration des utilisateurs

   - [extensions.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/extensions.conf): configuration du Dialplan

   - [voicemail.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/voicemail.conf): configuration des messagerie vocales.


# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

## Procédure en cas d'ajout d'un nouvel utilisateur

## Procédure en cas de départ d'un employé

## Procédure en cas d'ajout d'une nouvelle page web

# Toubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

* Logs : Fichiers /X/Y/logs.log
* Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
* Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.

## Erreurs fréquentes
