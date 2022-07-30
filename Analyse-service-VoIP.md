# Besoins techniques

## Cahier des charges

L'entreprise WoodyToys souhaite avoir un service de téléphonie IP avec un plan de numérotation pour chaque poste. De plus il faudra;

* Un service VoIP accessible depuis Internet avec une adresse de contact contact@woodytoys.be. 

* Les appels doivent arriver sur le poste de la secrétaire.

* Il faut garantir une communication entre les employés à l'intérieur comme à l'extérieur de l'entreprise.

* Les communications doivent être identifiées avec:

- les ouvrier qui ont un poste de telephone IP dans l'atelier et le hangar pour communiquer avec les autres départements internes,

- la secrétaire qui a un PC avec un softphone pour contacter tout le monde n'importe où,

- le service comptable composé de 2 bureaux avec un numéro commun pour joindre le comptable disponible, et un numéro spécifique par bureau. Ils peuvent communiquer avec l'extérieur et tout le monde à l'intérieur sauf le directeur,

- les commerciaux qui sont dans un même bureau ils peuvent joindre l'extérieur et tout le monde en interne sauf le directeur. Ils ont en plus un smartphone pour les déplacements,

- la direction avec un numéro qui peut joindre tout le monde en interne et en externe. On ne peut joindre directement ce numéro, il faut passer par la secrétaire.

Il faut de plus une boite vocale pour les employés. 

Pour la fusion des deux entreprise il faut:

* fusionner les deux plans d'adressage sans trop de changement

* configurer les serveurs pour que les deux sites puissent communiquer entre eux avec le nouveau plan d'adressage.

Pour finir il faut: 

* configurer la videoconference

* utiliser les téléphone ou passerelle SIP vers la téléphonie classique.

## Besoins Techniques

* Configurer un serveur VoIP 

* Etablir un plan d'adressage

* configurer les voicemails

* Configurer le SOA interne pour les appels extérieurs 

* Configurer les différents connexions des compartiments 

* Sécurisé avec un firewall

# Indentification et comparaison des solutions

## Descriptif des solutions possibles

[source](https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/)

<details>
<summary>Asterisk</summary>

C'est le leader du marché pour la VoIP open source et les solutions PBX. Il permet de faire de n'importe quel ordinateur un serveur de communication. Il a comme caractéristiques d'inclure les vidéoconférences , le renvoi d'appel, une messagerie vocales, des appels en attente etc. Il n'a pas besoin d'un logiciel additionnel.

[source 1](https://www.voip-info.org/asterisk/)
[source 2](https://www.mobileall.ma/asterisk/)
</details>

<details>
<summary>SIPFoundry</summary>
Logiciel de communication open source pour les entreprises. Il a comme fonctionnalité le partage de fichiers, un chat interne, des vidéoconférences, un partage d'écran, messagerie de groupe, etc. Il est basé sur le protocole SIP (Session Initiation Protocol qui est un protocole de gestion de session ouverte).

[source](https://www.logiciels.pro/logiciel-saas/sipfoundry/)
</details>

<details>
<summary>Kamailio</summary>
C'est un serveur SIP open source capable de gérer des milliers d'appels par seconde. Il supporte des transaction asynchrone TCP, UDP. Il assure également l'encryptage des communications via TLS. Il ne peut cependant pas réécouter des audio ou enregistrer des appels et ne possède pas de messagerie vocale. 

[source](https://open-source-guide.com/Solutions/Infrastructure/Voip-telephonie/Kamailio)
</details>

<details>
<summary>Elastix</summary>
C'est un logiciel libre qui offre les avantage de la téléphonie IP. Il possède une interface web qui facilite la gestion des communications. Il était basé sur Asteriks jusqu'en 2016, il rejoint ensuite 3CX. Son installation et configuration sont rapide. En effet on peut le configurer via une plateforme. Il dispose comme fonctionnalité les vidéoconférences, la messagerie vocale, messagerie instantanée, identification de l'appelant, etc.
</details>

## Comparatif

|Solutions  |GUI config | Chat   | Video  | +            | -             |
|-----------|-----------|--------|--------|--------------|---------------|
|Asterix    | oui       | oui    | oui    | documentation| complexe      |
|SIPFoundry | oui       | oui    | oui    | options      | payant        |
|Kamailio   | oui.      | non    | non    | encryptage   | options       |
|Elastix    |oui        | oui    | oui    | évolutif     | documentation |

## Choix, descriptif précis et justification de la solution

Le choix pour le service VoIP est **Asteriks** car c'est un logiciel assez complet et qui offre toutes les fonctionnalités nécessaires à l'entreprise; l'accessibilité depuis innternet, la communication entre les employé grace aux appels, la messagerie instantanée ou encore les vidéoconférences et la boite vocale. En effet  En plus d'être leader du marché, il est entièrement gratuit. Pour finir sa documentation nous fourni l'aide utile à surmonter sa complexité. 


# Dialpan

|Numéro SIP |Département |
|-----------|------------|
|100        |Direction   |
|101        |Secrétariat |
|200        |Comptabilité|
|201        |Comptable 1 |
|202        |Comptable 2 |
|300        |Commerciaux |
|401        |Atelier     |
|402        |Hangar      |
|500        |Voicemail   | 

## Elément de configuration

- [ ] Installation d'Astériks
- [ ] Configuration de base dans le fichier sip.conf
- [ ] Configuration des utilisateurs dans le fichier users.conf
- [ ] Configuration du Dialplan dans extensions.conf
- [ ] Configuration des messageries dans voicemail.conf
- [ ] Configurer le DNS (SOA externe)
- [ ] Gestion des communications entre les différents postes avec l'IP


