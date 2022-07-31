# Identification des risques

## 1. Injection SQL

Cette défaillance a lieu lorsqu'un utilisateur malveillant insère ou injecte une requête via des entrées par exemple un simple formulaire à remplir du coté client. En remplissant les champs il peut insérer du texte sous forme de langage SQL. Ainsi, cet utilisateur peut lire ou modifier des données de la base de données.

## 2. Exposition de données sensibles

Les données sensibles sont stockés de manière visible ou sont disponible sur le réseau. Ils sont ainsi facilement accessible et un utilisateur malveillant peut en profiter pour les fuiter.

## 3. Mauvaise configuration de la sécurité

Lorsque les configurations sont laissées par défaut ou tout simplement une configuration non sécurisée il en résulte un risque de sécurité. Par exemple des autorisation faiblement configurées ou une gestion d'erreur qui expose la trace.

## 4. Script inter-sites

Aussi appelé attaque XSS. Cette attaque a lieu lorsqu'un utilisateur malveillant injecte un script via l'application Web et l'envoie à d'autres utilisateurs. Ce dernier ne sait pas que ce script ne fait pas partie de l'application et l'exécute. On peut donner ainsi accès à nos informations comme les jetons de sessions (web token) ou les cookies.

[source](https://fr.acervolima.com/les-10-principaux-risques-de-securite-dans-les-applications-web/)


* Contre-mesures contrant les risques identifiés

* Choix des contre-mesures et justification.

* Identification des risques résiduels (non-couverts par des contre-mesures)