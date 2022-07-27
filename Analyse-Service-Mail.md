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

### Postfix

### Sendmail

### SendGrid
[source](https://www.emailvendorselection.com/free-smtp-servers/)

</details>

<details>
<summary>
POP/IAMP
</summary>

### Courier Mail Server

### Cyrus

### Dovecot

</details>

<details>
<summary>
SMTP + POP/IAMP
</summary>

### AlternC

### BlueMind

### OBM

### Poste

</details>


## Comparatif

|Solutions|Prix par an| Taille | Backup | Autre|
|---------|-----------|--------|--------|------|
|A        |
|B        |

## Choix, descriptif précis et justification de la solution

## Elément de configuration

- [ ] Installation
- [X] Configuration

