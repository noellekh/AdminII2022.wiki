# Organisation des configurations

Les fichiers de configuration du service Mail se trouve [ici](https://github.com/noellekh/AdminII2022/tree/main/VoIP).

Ils sont organisés de la manière suivante;

* le [Dockerfile](https://github.com/noellekh/AdminII2022/blob/main/VoIP/Dockerfile) reprend les commande pour la création de l'image docker d'Astéries ainsi que les volumes et désigne les fichiers dans les quels se trouvent les configurations.

* dans le dossier [conf](https://github.com/noellekh/AdminII2022/tree/main/VoIP/conf) se trouvent les fichiers de configuration d'Astéries qui sont;

   - [sip.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/sip.conf): configuration      globale d'Astéries

   - [users.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/users.conf): configuration des utilisateurs

   - [extensions.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/extensions.conf): configuration du Dialplan

   - [voicemail.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/voicemail.conf): configuration des messagerie vocales.

[source](https://hotkey404.com/asterisk-tutorial-minimal-sip-users-peers-configuration/)

## sip.conf

>_Pour le technicien_ - Dans ce fichier on retrouve les configurations de base d'Asteriks. C'est ici qu'on peut définir le domaine, configurer le réseau, configurer la nat, définir le type d'appels, choisir les protocoles, choisir le port et choisir la langue. 

Les élément déjà configurés:

* choisir la langue `language=fr`

* Désigner le port (ici le port standard 5060) `bindport=5060`

* Configurer le réseau avec écoute des requêtes UDP pour toutes les interface en IPv4 `udpbindaddr=0.0.0.0`

* Définir les types d'appels, ici entrant et sortant `type = friend `



## users.conf
> _Pour le technicien_  - Dans ce fichier se trouvent les différents type d'utilisateurs de l'entreprise avec leur pseudo `username`, leur mot de passe `secret`, leur ID `Callerid`, le numéro de leur mailbox `mailbox` ainsi que leur contexte dans l'entreprise `context`. C'est ici qu'on peut **ajouter, supprimer et modifier** un utilisateur.

Element déjà configurés:

* Tous les utilisateurs peuvent passer et recevoir des appels `type=friend ` et possèdent un compte SIP `hassip=yes `

C'est dans ce fichier que les dialplan sont définis pour chaque utilisateur à savoir; 
   * le directeur
   * la secrétaire
   * le bureau des comptables et comptable 1 et 2
   * les commerciaux
   * l'atelier
   * le hangar
   * le voicemail

## extensions.conf
> _Pour le technicien_ - Dans ce fichier se trouvent les extensions des différents départements. C'est dans ce fichier qu'on gère les connexions des appels. On peut configurer les options suivantes; décrocher `extensions => xxx,1, Answer`, le dial vers le département `extensions => xxx,2, Dial(SIP/${context}, 30)`, la messagerie vocale `extensions => xxx,2, VOICEMAIL(xxx)`, et décrocher `extensions => xxx,4, Hangup`. 

Exemple d'éléments configuré:

pour le directeur qui peut joindre la secrétaire: 

```shell
[100]

exten => 101, 1, Answer
exten => 101, 2, Dial(SIP/secretariat,30)
exten => 101, 3, Voicemail(500)
exten => 101, 4, Hangup

```

La première ligne indique une réponse à l'appel. La deuxième: lorsqu'on compose le 101 et qu'il n'y a pas de réponse au bout de 20 on passe à l'étape d'après qui est la boite vocale (troisième ligne). Sinon on raccroche. 

## voicemail.conf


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
