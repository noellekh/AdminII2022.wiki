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

> _Pour le technicien_ - Dans ce fichier se trouve la configuration de la boite vocale pour chaque département. On peut configurer des réglages comme le format `format=wav`, la longueur du message `maxmsg=100`, etc. Pour chaque département il y a le mot de passe de la boite vocale.

Elements déjà configuré:

```shell
[bureau_compta]
200 => 1200, Bureau Comptables
201 => 1201, Comptable 1
202 => 1202, Comptable 2
```

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

Afin de mettre à jour les logiciel il faut aller dans le dossier VoIP et taper:
```sell
sudo apt update
sudo apt upgrade
```

## Procédure en cas d'ajout d'un nouvel utilisateur

> Les nouveaux utilisateurs n'ont pas de configuration VoIP propre. Ils font partie d'un département et c'est à ce département que s'appliquent les configurations du VoIP. On peur cependant ajouter un employé dans le commercial.

Pour ajouter un nouvel employé au département "Commerciaux" il faut aller dans tout d'abord lui définir un numéro dans le plan de numérotation, ensuite dans le fichier [users.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/users.conf) ajouter son numéro SIP ainsi que ses informations:

```shell
[3XX](default_temp)
fullname = New User
username = newuser
secret = password
Callerid ="Commerciaux" <3XX>
mailbox = 3XX
context = commerciaux
```

## Procédure en cas de départ d'un employé

En cas de départ d'un employé (commercial, comptable) il suffit de supprimer la partie correspondant à cette utilisateur dans le fichier [users.conf](https://github.com/noellekh/AdminII2022/blob/main/VoIP/conf/users.conf)



# Toubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

* Logs : Fichiers /etc/asterisk/logger.conf
* Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
* Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.

## Erreurs fréquentes

* Ne pas réussir à faire tourner Asteriks en background. Par exemple en démarrant Asteriks on obtient 
```shell
[root@server ~]# service asterisk start
Starting asterisk:                                         [  OK  ]
[root@server ~]# asterisk -r
Asterisk version, Copyright (C) 1999 - 2010 Digium, Inc. and others.
Created by Mark Spencer <markster@digium.com>
=========================================================================
Unable to connect to remote asterisk (does /var/run/asterisk/asterisk.ctl exist?)
```


-> **Solution** : on va passer en mode console en passant le paramètre **-c**

```shell
# asterisk -vvvc
```

[source](https://wiki.asterisk.org/wiki/display/AST/Troubleshooting)

* Ne pas pouvoir se connecter à distance. On verra comme message d'erreur;

```shell
Unable to connect to remote asterisk (does /var/run/asterisk/asterisk.ctl exist?)
```

Les causes de ce problème sont soit

   - L'utilisateur ne possède pas les permission, pour cela il faut vérifier les permission pour le fichier _asteriks.ctl_ qui est le fichier de de configuration de communication de deux réseaux distants ou locaux.

   - L'utilisateur n'a pas les permissions d'écriture pour le répertoire _/var/run/astriks/_ qui est le répertoire de lancement d'Astéries par défaut. (Il est crée la première fois qu'Asteriks est lancé).

   - asteriks.ctl n'existe pas car Asteriks n'est pas lancé ou bien il a été lancé et s'est arrêté brusquement. 

[source](https://wiki.asterisk.org/wiki/display/AST/Unable+to+connect+to+remote+Asterisk)
