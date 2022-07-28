# Besoins techniques

Traduction CdC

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

## Elément de configuration

- [ ] Installation
- [X] Configuration
