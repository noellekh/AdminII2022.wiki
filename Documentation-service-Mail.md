# Organisation des configurations

Les fichiers de configuration du service Mail se trouve [ici](https://github.com/noellekh/AdminII2022/tree/main/MAIL).

Ils sont organisés de la manière suivante;

* [Dockerfile] pour l'installation du système ainsi que Postfix et Dovecot

* le répertoire [postfix](https://github.com/noellekh/AdminII2022/tree/main/MAIL/postfix) contient les fichiers de configuration de Postfix:
   - [main.cf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/postfix/main.cf) est le fichier qui contient les configurations de base de Postfix.
   - [master.cf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/postfix/master.cf) est le fichier de configuration des processus 
   - [mysql-virtual-mailbox-domains.cf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/postfix/mysql_virtual_domains_maps.cf) fichier de configuration de postfix pour MySQL contenant le nom de domaine
   - [mysql-virtual-mailbox-maps.cf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/postfix/mysql_virtual_mailbox_maps.cf) fichier de configuration de postfix pour MySQL contenant une requête pour obtenir les adresses mail.

* le répertoire [dovecot](https://github.com/noellekh/AdminII2022/tree/main/MAIL/dovecot) qui contient les fichiers de configuration de Dovecot:
   - [10-auth.conf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/10-auth.con) pour s'authentifier,
   - [10-mail.conf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/10-mail.conf) pour choisir les instructions de la boite mail,
   - [10-ssl.conf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/10-ssl.conf) contient les paramètres SSL
   - [10-master.conf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/10-master.conf) contient la configuration pour lier Postfix et Dovecot 
   - [dovecot.conf](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/dovecot.conf) fichier de configuration de base
   - [default.sieve](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/default.conf) fichier pour trier les courriers en SPAM
   - [dovecot-sql.conf.ext](https://github.com/noellekh/AdminII2022/blob/main/MAIL/dovecot/dovecot-sql.conf.ext) permet d'accéder à la base de données et de tirer les informations. 

[source](https://wiki.dovecot.org/BasicConfiguration)

## main.cf
>C'est dans ce fichier qu'on va pouvoir configurer les éléments de base comme:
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
```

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


[source](https://www.linode.com/docs/guides/email-with-postfix-dovecot-and-mysql/)


# Toubleshooting

## Procédures et collecte d'information

### Postfix

* pour vérifier que les mails sont envoyés dans la file d'attente locale et distante

```shell
tail -f /var/log/maillog|grep postfix
```

* pour vérifier que la connection SMTP est sur le port 25

```shell
netstat -ant | grep 25
```

* pour vérifier la liste d'attente

```shell
mailq
```

* pour vérifier le statut de Postfix

```shell
systemctl status postfix
```

* vérifier que le domaine existe

```shell
dig imap.nozakh.com
```

* pour vérifier les logs

```shell
tail -f /var/log/maillog|grep postfix
```

[source](https://ashraflinux.wordpress.com/useful-postfix-commands-to-troubleshooting-postfix-issue/)

### Dovecot

* pour vérifier le statut de Dovecot

```shell
service dovecot status
```

* pour vérifier les logs

```shell
tail /var/log/upstart/dovecot.log
```

* vérifier que le domaine existe

```shell
dig imap.nozakh.com
```

[source](http://www.troubleshooters.com/emailtech/imap_troubleshooting.htm)
## Erreurs fréquentes

Voici quelques erreurs fréquente pour le service mail:

* Erreur d'envoie

```shell
SMTP error from remote mail server after RCPT TO:<user2@domain2.com>:
host mx.server.com [xxx.xxx.xxx.xxx]: 550-Verification failed for <user1@domain1.com>
550-No Such User Here : Sender verify failed
```

cette erreur est due à une mauvaise configuration des paramètres des emails ou bien que le compte n'existe pas ou encore un problème de permission.

* Erreur de configuration

```shell
SMTP error from remote mail server after RCPT TO:<user@domain.com>:
host domain.com [xx.xx.xx.xx]: 550-Please turn on SMTP Authentication in your mail client.
550-(host.domain.com) [yy.yy.yy.yy]: __ is not permitted to relay through this server without authentication.
```

cette erreur est due à une mauvaise authentification ou une mauvaise configuration du domaine

* Erreur de connection au serveur

```shell
Code 2: Error Connecting with Server. If you have a firewall enabled please make sure that port 25 is open. If you have an Anti-Virus program running please make sure that it is configured NOT to check OUT BOUND email.
```

cette erreur ce produit après l'envoie de plusieurs mails avec succès, ceci est du à une limitation du serveur SMTP (vitesse d'envoie, débit de mail envoyé par heure ou par jour)

[source](https://bobcares.com/blog/smtp-error-from-remote-mail-server-after-rcpt-to/)

[source](https://group-mail.com/email-error-codes/code-2-error-connecting-with-server-if-you-have-a-firewall-enabled/)