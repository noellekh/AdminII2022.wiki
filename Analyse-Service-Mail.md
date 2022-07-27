# Besoins techniques

Chaque employé de l'entreprise dispose d'une adresse électronique de la forme nom.prenom@woodytoys.be.
Il existe également des adresses génériques pour la secrétaire; contact@woodytoys.be et pour les commerciaux; b2b@woodytoys.be.

Les employés doivent pouvoir envoyer et recevoir des mails même depuis leur domicile.

Il faudra donc;

* un protocole SMTP pour le relais des emails,

* un protocole IMAP/POP pour le retrait des emails,

* Le DNS avec SOA externe pour la localisation des destinations,

* attribuer les adresses électroniques aux employés,

* Configurer les adresses génériques.

# Indentification et comparaison des solutions

## Descriptif des solutions possibles

<details>
<summary>
SMTP
</summary>


### Exim

Il permet de connecter la messagerie au système de billetterie LiveAgent. Il récupère des courriers de chaque compte de messagerie et les organise intelligemment. Le service de ticketing permet d'avoir un suivi des conversations. Il a comme avantage aussi d'avoir des adresses IP supplémentaires ainsi que des domaines. Son inconvénient est qu'il est assez complexe surtout pour maintenir ou administrer après le déploiement. 

[source](https://www.liquidweb.com/kb/exim-vs-postfix/)
 
### Postfix

Alternative plus facile et plus sécurisé de Sendmail. Il est le serveur de courriel par défaut de UNIX et Mac OS. Il permet d'éviter les spams sans scanner les contenus de message. Sont inconvénient est qu'il prend beaucoup mémoire lorsqu'il utilise par exemple les filtres. 

[source configuration](https://doc.ubuntu-fr.org/postfix)

### Sendmail

C'est un logiciel d'envoi de courriers électroniques gratuit. On peur l'utiliser en mode graphique ou en ligne de commande. En mode graphique on peut facilement indiquer les adresses d'expédition et de destination. On peut également désigner des groupes de l'ActiveDirectory et joindre des fichiers. En mode ligne de commande on peut en plus automatiser les envoies grace à des scripts. 

[source](https://www.lesnumeriques.com/telecharger/sendmail-24350)

### SendGrid

C'est une plateforme qui offre un service SMTP gratuit. Il permet d'envoyer des emails sans devoir posséder notre propre serveur mail. Des applications comme Uber, Spotify, Airbnb l'utilisent. Il a l'avantage d'avoir comme fonctionnalité la validation des adresses. On peut envoyer jusqu'à 100 mails par jour gratuitement. Au delà, le service devient payant (89,95$ par mois).

[source](https://www.emailvendorselection.com/free-smtp-servers/)

</details>

<details>
<summary>
POP/IAMP
</summary>

### Cyrus

C'est un serveur de messagerie IMAP. Il a la caractéristique d'être à la fois un serveur mail, serveur de contacts et de calendrier. Il sait gérer un nombre important de courriers à la fois. Il est assez robuste, rapide et sécurisé. 

[source](https://www.cyrusimap.org)

### Dovecot

C'est un serveur de réception de courriers IMAP et POP3. La sécurité est son point fort. Il inclut également un MDA (Mail Delivery Agent). Il prend comme système d'exploitation GNU/Linux.

[source](https://doc.ubuntu-fr.org/dovecot)

</details>

<details>
<summary>
SMTP + POP/IAMP
</summary>

### Courier Mail Server

C'est un agent de transfère de mail (MTA). Il utilise les protocoles SMTP, POP et IAMP. Ce dernier est son composant le plus connu. Il a comme avantage la sécurité des données, la sauvegarde de la boite mail. Courier Mail Server est payant et son prix peut changer selon les options. 

[source](https://www.logiciels.pro/logiciel-saas/courier-mail-server/)


</details>


## Comparatif

|Solutions          |SMTP       | POP    | IAMP   | +                | - | OS|
|-------------------|-----------|--------|--------|------            |---|---|
|Postfix            | oui       | non    | non    |simple, 
                                                  | complet, sécurisé|
|SendMail           |
|SendGrid           |
|Cyrus              |
|Dovecot            |
|Courier Mail Server|
## Choix, descriptif précis et justification de la solution

## Elément de configuration

- [ ] Installation
- [X] Configuration

