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

### Postfix

Pour mettre à jour Postfix il suffit de taper en ligne de commande dans le répertoire courant sur service mail;

```shell
$ sudo apt update
$ sudo apt-get install -y postfix postfix-mysql
```

### Dovecot

Pour mettre à jour Dovecot il suffit de taper en ligne de commande dans le répertoire courant sur service mail;

```shell
$ sudo apt-get install -y dovecot-core dovecot-imapd dovecot-mysql
$ sudo apt-get install -y dovecot-sieve dovecot-managesieved
``

### Base de données

Pour mettre à jour la base de données il suffit de taper en ligne de commande dans le répertoire courant sur service mail;

```shell
$ sudo apt update
$ sudo apt-get install mariadb-server -y
```

## Procédure pour ajouter un utilisateur

En ligne de commande du répertoire du service mail il suffit de taper;

```shell
 sudo doveadm pw -s SHA512-CRYPT -p "password" -r 5000

```
récupérer ensuite le mot de passe haché commençant par `$6`.

Se connecter ensuite à la base de donnée:

```shell
 sudo mysql -u root -p

```

Une fois connecté taper:

```shell
 INSERT INTO mailserver.virtual_users (domain_id, password , email) VALUES ('1', 'hash', 'user@example.com');
```

où mailserver.virtual_users est la table contenant les utilisateurs, hash est le mot de passe haché récupéré précédemment et user@example.com le nouvel utilisateur avec le nom de domaine.

## Procédure pour supprimer un. utilisateur

Se connecter à la base de donnée:

```shell
 sudo mysql -u root -p
```

taper ensuite

```shell
DELETE FROM mail server.virtual_users where email = 'user@example.com';
```


## Procédure pour ajouter/supprimer un domaine

Se connecter à la base de donnée;

```shell
 sudo mysql -u root -p
```

taper ensuite pour ajouter un domaine

```shell
INSERT INTO mailserver.virtual_domains (name) VALUES ('example.com');
```

ou pour supprimer

```shell
DELETE FROM mailserver.virtual_domains where name ='example.com';
```

# Toubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

* Logs : Fichiers /X/Y/logs.log
* Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
* Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.

## Erreurs fréquentes

