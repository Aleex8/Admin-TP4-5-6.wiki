# Analyse de sécurité
## Identification des biens
* **Virtual Private Server :** Ce serveur est la base de tous nos TPs, c'est la machine sur laquelle se repose tous nos autres services et serveurs.
* **Serveur DNS Bind9 (Internetsystemconssortium/bind9:9.18) :** Ce serveur est là pour faire les redirections de requêtes vers les machines appropriées pour y répondre.
* **Serveur Web Nginx :** Ce serveur est le moyen de communication de l'entreprise souhaitant établir un contact et un marché en ligne. Au dela d'une présence physique l'entreprise peut ainsi développer son marché au dela des frontière grâce à une visibilité sur internet.
* **Serveur PHP (PHP:8.3-fpm) :** Ce serveur permet un lien et un moyen de communication entre le serveur web et la base de données.
* **Base de données (MariaDB) :** La base de données est la partie la plus sensible de toute l'infrastructure car elle va contenir toutes les données des utilisateurs ainsi que des employés de l'entreprise et toutes des données sensibles. 
* **Serveur Mail :**  Ce serveur va permettre une communication directe entre les différents membres de l'entreprise et les différents secteurs la composant. Cela permet également un contact plus direct avec les clients.

Tous les biens étants représentés sur le schéma suivant : 

## Vulnérabilités et menaces
### VPS
Les plus grandes menaces sur notre VPS sont les droit qu’on donne aux administrateurs et les accès non autorisés depuis le réseau sur notre VPS.  Il est important de restreindre les droits donnés aux administrateurs afin d’éviter des petites erreurs qui pourraient causer des dommages au serveur. Et il faut faire attention aux personnes qui tentent d’accéder à notre VPS depuis un réseau sans avoir les autorisations. Pour cela il faut sécuriser l’accès au VPS.

### DNS
- ID Spoofing (ou usurpation d’identité) : La personne malveillante va s’insérer entre le client et son résolveur lors d’une requête afin de générer une fausse réponse (censé venir du résolveur mais ducoup qui vient de la personne malveillante) au client afin de le rediriger vers une ip malveillante. La personne malveillante peut faire cela en essayant de récupérer l’ID de l’en-tête des requêtes du client vers ce résolveur ou en la cherchant dans les requêtes faites au préalable par le client vers le résolveur. La personne malveillante utilisera cet ID comme en-tête de sa fausse réponse pour l’envoyer vers le client ciblé.

- Cache poisoning : La personne malveillante va insérer ses fausses réponses de requête dans la cache du résolveur afin que le résolveur utilise ses informations insérées pour répondre aux requête des clients. Cette attaque fait plus de dégats que l’IP Spoofing car elle touche plusieurs clients à la fois. Le résolveur va donner les fausse réponses, insérées par la personne malveillante dans la cache, à tous les clients qui lui font des requêtes.



### Web

### Base de données

### Mail




## Analyse des risques

|    Menace   | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ----------- | ----------- | ------ | -------------------- | ------------- |
| Accèsnon-autorisé depuis le réseau | Moyenne | Fort | Élevé | Sécuriser des accès administrateur VPS |
| Id Spoofing |   Moyenne   |  Fort  |         Élevé        |     DNSSEC    |
| Cache poisonning | Moyenne | Fort | Élevé | DNSSEC |




## Contre-mesures

### VPS
Pour sécuriser l’accès à notre VPS, nous avons commencé par mettre à jour le système d’exploitation à l’aide des commandes sudo apt update et sudo apt upgrade, avons changé le port d’écoute SSH au port 53289. Ensuite, afin de restreindre les droits administrateur, nous avons créé un utilisateur. Nous avons aussi désactivé l’accès SSH de l’utilisateur root et avons configuré un pare-feu (iptables -L)  pour contrôler le trafic entre et sortant de notre serveur. Enfin, nous avons installé Fail2Ban, qui est un framework de prévention contre les intrusions dont le but est de bloquer les adresses IP depuis lesquelles des bots ou des attaquants tentent de pénétrer dans le système. Cela permet d’interdire la connexion ssh pendant un temps donné après un nombre maximum de tentatives de connexion ratées.
Pour finir, nous avons mis en place une authentification par clé SSH pour les administrateur. Pour faire cela,  nous avons chacun créé une paire de clés SSH dont nous avons copié la clé publique pour la mettre dans le fichier .ssh/authorized_keys du VPS de Lucien afin de pouvoir tous s’y connecter sans mot de passe et d’y travailler tous ensemble.

### DNS
Pour contrer les attaques IP Spoofing et Cache Poisoning, on a mis en place un mécanisme permettant de vérifier l’authenticité des informations contenues dans une Record DNS (DNSSEC). Cette méthode fournit, pour chaque Resource Record de notre zone, une signature cryptographique afin de s’assurer que le contenu du ressource record n’a pas été modifié (à l’aide d’un hash contenu dans la signature cryptographique) et qu’elle provient bien de la zone indiquée (en chiffrant le hash avec la clé privé de la zone). Ces deux lignes nous permettent de faire tout ça : 
inline-signing yes;
dnssec-policy default;
La 1re ligne montre que les signatures sont stockées dans un fichier séparé du fichier de zone original, sous le nom l1-9.zone.signed. La seconde ligne indique que Bind utilise la politique par défaut pour le DNSSEC. Cette politique DNSSEC est un ensemble de paramètres utilisés pour sécuriser le DNS (algorithme cryptographique, type de clés, durées de vie de la clé,...).

### Web

### Base de données

### Mail


## Gestion des risques résiduels et procédures de détection/réaction/récupération

## Amélioration continue

### Bibliographie