# Organisation des configurations

Les fichiers de configuration du service Mail se trouve [ici](https://github.com/noellekh/AdminII2022/tree/main/MAIL).

Ils sont organisés de la manière suivante;

* [Dockerfile] pour l'installation du système ainsi que Postfix et Dovecot
* [docker-compose.yml] pour la lancement des logiciels 
* le répertoire [postfix] contient les fichiers de configuration de Postfix:
   - [main.cf] est le fichier qui contient les configurations de base de Postfix.
   - [master.cf] est le fichier de configuration des processus 
   - [mysql-virtual-mailbox-domains.cf] fichier de configuration de postfix pour MySQL contenant le nom de domaine
   - [mysql-virtual-mailbox-maps.cf] fichier de configuration de postfix pour MySQL contenant une requête pour obtenir les adresses mail.

* le répertoire [dovecot] qui contient les fichiers de configuration de Dovecot:
   - [10-auth.conf] pour s'authentifier,
   - [10-mail.conf] pour choisir les instructions de la boite mail,
   - [10-ssl.conf] contient les paramètres SSL
   - [10-master.conf] contient la configuration pour lier Postfix et Dovecot 
   - [dovecot.conf] fichier de configuration de base
   - [default.sieve] fichier pour trier les courriers en SPAM
   - [dovecot-sql.conf.ext] permet d'accéder à la base de données et de tirer les informations. 

[source](https://wiki.dovecot.org/BasicConfiguration)


## Dockerfile

## docker-compose.yml

## main.cf

C'est dans ce fichier qu'on va pouvoir configurer les éléments de base comme:
* le nom d'hôte `myhostname = mail.nozazkh.com`,  

* les noms de domaine `mydomain = nozazkh.com`, 

* l'envoie de message avec `myorigin = $mydomain` pour définir l'adresse d'émission des messages postés localement,

* la réception de message avec `inet_interfaces = all` pour définir quel sont les adresse des machines qui peuvent recevoir du courrier et `mydestination = $myhostname, localhost.nozakh.com, localhost` pour définir une liste de domaine ou nom de machine qui seront la destination finale,

* le protocole utilisé pour délivrer les messages `default_transport = smtp`.

[source](https://mirabellug.org/docs/documentations/postfixfetchmail/x110.html)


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

