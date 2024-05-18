# Analyse de sécurité
## Introduction
Dans le cadre du cours “Administration Systèmes et Réseaux II, il nous est demandé de réaliser une Analyse de sécurité vue lors des cours théoriques sur les services mis en oeuvre lors de la réalisation des TP 3 à 7 à savoir : 
* **TP 3** : Sécurisation des VPS 
* **TP 4** : DNS public
* **TP 5** : Configuration du service web public
* **TP 6** : Sécurisation du service web public
* **TP 7** : Sécurisation du service mail

Celle-ci doit être réalisée à l’aide des 3 membres du groupe et suivre le canevas explicité dans le syllabus théorique (soit la partie 4.1). Elle sera également publiée sur le wiki du groupe, sur une page dédiée.

Ce rapport est présenté par le groupe 2TL1-9 dont le groupe est composé de 3 membres : 
- DETILLEUX Bruno
- VERVAEREN Lucien
- BRUGGER Alexandre


***

## Identification des biens
* **Virtual Private Server :** Ce serveur est la base de tous nos TPs, c'est la machine sur laquelle se repose tous nos autres services et serveurs.
* **Serveur DNS Bind9 (Internetsystemconssortium/bind9:9.18) :** Ce serveur est là pour faire les redirections de requêtes vers les machines appropriées pour y répondre.
* **Serveur Web Nginx :** Ce serveur est le moyen de communication de l'entreprise souhaitant établir un contact et un marché en ligne. Au dela d'une présence physique l'entreprise peut ainsi développer son marché au dela des frontière grâce à une visibilité sur internet.
* **Serveur PHP (PHP:8.3-fpm) :** Ce serveur permet un lien et un moyen de communication entre le serveur web et la base de données.
* **Base de données (MariaDB) :** La base de données est la partie la plus sensible de toute l'infrastructure car elle va contenir toutes les données des utilisateurs ainsi que des employés de l'entreprise et toutes des données sensibles. 
* **Serveur Mail :**  Ce serveur va permettre une communication directe entre les différents membres de l'entreprise et les différents secteurs la composant. Cela permet également un contact plus direct avec les clients.

Tous les biens étants représentés sur le schéma suivant :
 
![Schéma-réseau-VPS3](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/09f9238a-11d2-4704-9ca9-79d77d99278e)


Sur notre schéma, nous pouvons voir tous les ports ouverts et utilisés par tous les conteneurs, ainsi que tous les ports ouverts sur le VPS qui sont utilisés par les différents conteneurs tels que le DNS, le Web et le Mail. Nous avons trois réseaux différents car la base de données, étant notre bien le plus précieux, a besoin d'être mise à l'écart dans un réseau séparé afin de garantir un maximum de sécurité. Les services Web, DNS et Mail sont sur le réseau 192.168.128.0/24, les services Web et PHP sur le réseau 192.168.144.0/24 et les services PHP et DB sur le réseau 192.168.160.0/24.

Tous les ports de notre VPS sont de base fermés et seuls ceux utilisés par les services DNS, Web et Mail sont ouverts. Sur notre schéma, on peut clairement remarquer une architecture et une disposition en différentes zones, dont une exposée à l'extérieur, une zone/réseau tampon entre le Web et le PHP, et enfin une zone sécurisée et à l'écart étant notre base de données en lien avec le serveur PHP.


***

## Vulnérabilités et menaces
### VPS
Les plus grandes menaces sur notre VPS sont les droit qu’on donne aux administrateurs et les accès non autorisés depuis le réseau sur notre VPS.  Il est important de restreindre les droits donnés aux administrateurs afin d’éviter des petites erreurs qui pourraient causer des dommages au serveur. Et il faut faire attention aux personnes qui tentent d’accéder à notre VPS depuis un réseau sans avoir les autorisations. Pour cela il faut sécuriser l’accès au VPS.
Le VPS, lorsqu'il n'est pas configuré correctement, est vulnérable aux attaques de type "brute force". Lorsque le VPS n'est pas correctement configuré, il peut aussi être vulnérable aux attaques de type "brute force", c'est-à-dire que les attaquants tentent de trouver les identifiants (et même les clés de chiffrement) en essayant de manière excessive tous les mots de passe possibles.

### DNS
- ID Spoofing (ou usurpation d’identité) : La personne malveillante va s’insérer entre le client et son résolveur lors d’une requête afin de générer une fausse réponse (censé venir du résolveur mais ducoup qui vient de la personne malveillante) au client afin de le rediriger vers une ip malveillante. La personne malveillante peut faire cela en essayant de récupérer l’ID de l’en-tête des requêtes du client vers ce résolveur ou en la cherchant dans les requêtes faites au préalable par le client vers le résolveur. La personne malveillante utilisera cet ID comme en-tête de sa fausse réponse pour l’envoyer vers le client ciblé.

- Cache poisoning : La personne malveillante va insérer ses fausses réponses de requête dans la cache du résolveur afin que le résolveur utilise ses informations insérées pour répondre aux requête des clients. Cette attaque fait plus de dégats que l’IP Spoofing car elle touche plusieurs clients à la fois. Le résolveur va donner les fausse réponses, insérées par la personne malveillante dans la cache, à tous les clients qui lui font des requêtes.



### Web
Notre serveur web est exposé au danger de la confidentialité des données, dans une certaine mesure, il pourrait demander à l’utilisateur d’entrer des données sensibles telles que des mots de passe ou des données personnelles. Le serveur est aussi vulnérable à toutes sortes d'attaques telles qu’un mauvais contrôle d’accès, des mauvaises configurations de sécurité et une surveillance insuffisante de ce qui entre sur le serveur. C’est pour cette raison que le serveur web doit utiliser TLS et des certificats afin de chiffrer les échanges web, avoir des privilèges réduits et une infrastructure bien séparée en zones, ainsi que des logs bien configurés.

### Base de données
Notre base de données a besoin d’être sécurisée d’une manière simple mais efficace, qui est l’autorisation d’accès uniquement via un utilisateur avec des privilèges réduits au maximum afin de limiter les manipulations destructrices aux personnes tierces y ayant accès.

### Mail
Les menaces pesant sur les serveurs mail et les mails en général sont les suivantes : 

- **Intégrité des messages :** Il faut à tout prix que le message envoyé soit le même à l’arrivée. Les mails doivent garder leurs contenus intacts durant leur trajet.

- **Confidentialité :** Les mails peuvent parfois contenir des informations sensibles et importantes. Les serveurs mail et serveurs relais ne peuvent pas être en capacité de lire le contenu des mails. Le chiffrement est alors un moyen mis en place pour faire face à ce genre de menaces.

- **Disponibilité :** Les serveurs web peuvent être victimes d'attaques par déni de service ou de compromission. Ceux-ci peuvent être utilisés à des fins d'attaque tierce ou simplement dans le but que le serveur soit hors service pendant un moment.

- **Spam :** Le spam, souvent utilisé à des fins de publicité mais également de piratage, est un fléau. Cela remplit la mémoire des serveurs, demande des ressources plus qu’importantes et vole toute la bande passante.

***

## Analyse des risques (classé du plus haut risque au plus bas risque)

|Numéro|    Menace   | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ---- | ----------- | ----------- | ------ | -------------------- | ------------- |
|  #1  | Accès non-autorisé depuis le réseau | Moyenne | Fort | Élevé | Mise à jour du système, Changement du port SSH, Création d'un utilisateur avec droits restreints, Désactivation de l’accès SSH pour root, Configuration d’un pare-feu (iptables), Installation de Fail2Ban, Authentification par clé SSH |
|  #2  | Id Spoofing |   Moyenne   |  Fort  |         Élevé        |     DNSSEC, Configuration DNSSEC : inline-signing yes; dnssec-policy default;, DNS over HTTPS (DoH)    |
|  #3  | Cache poisonning | Moyenne | Fort  | Élevé                | DNSSEC, DNS over HTTPS (DoH)       |
|  #4  | Attaque Brute force | Moyen | Fort | Élevé | Utilisation de mots de passe forts, Installation de Fail2Ban, Configuration de pare-feu              |
|  #5  | Phishing         | Elevé | Moyen | Élevé | Activation des filtres anti-spam (SpamAssassin), Configuration de DMARC, DKIM, SPF, Utilisation de chiffrement de bout en bout (S/MIME, PGP)                    |
|  #6  | Spam             | Elevé | Faible | Moyen | Activation des filtres anti-spam (SpamAssassin), Configuration de DMARC, DKIM, SPF                    |
|  #7  | Injections requêtes SQL  | Moyen | Faible | Moyen  | Utilisation de requêtes SQL paramétrées, Isolation de la base de données, Configuration de pare-feu, Utilisation d’un serveur intermédiaire, Configuration d’un reverse proxy |


***

## Contre-mesures

### VPS
Pour sécuriser l’accès à notre VPS, nous avons commencé par mettre à jour le système d’exploitation et avons changé le port d’écoute SSH au port 53289. Ensuite, afin de restreindre les droits administrateur, nous avons créé un utilisateur. Nous avons aussi désactivé l’accès SSH de l’utilisateur root et avons configuré un pare-feu (iptables -L)  pour contrôler le trafic entre et sortant de notre serveur. Enfin, nous avons mis en place une sécurisation contre les attaques de type brute force en utilisant Fail2Ban, qui bloque les adresses IP tentant de pénétrer dans le système après un nombre maximal de tentatives de connexion ratées, limitant ainsi l'accès SSH pour un certain temps.
Pour finir, nous avons mis en place une authentification par clé SSH pour les administrateur. Pour faire cela,  nous avons chacun créé une paire de clés SSH dont nous avons copié la clé publique pour la mettre dans le fichier .ssh/authorized_keys du VPS de Lucien sur un utilisateur à moindre privilège afin de pouvoir tous s’y connecter sans mot de passe ou via l'aide de notre propre 'PassPhrase' et d’y travailler tous ensemble.
Afin de garantir un maximum de sécurité, nous avons fait également en sorte d’utiliser au minimum les images taguées :latest lors de la construction de nos containers dockers car dans la majorité des cas, pour chaque software, rien n’est parfaitement sécurisé et l’utilisation d’une version plus jeune n’ayant pas fait ses preuves pourrait éventuellement entraîner des risques non connu actuellement (failles zero-day). Le fait de travailler avec une version moins jeune permet donc de réduire cette possibilité en travaillant avec une version ayant fait ses preuves.
Attention à ne pas prendre des versions qui ont dû être mise à jour pour cause de faille et vulnérabilités.


### DNS
Pour contrer les attaques IP Spoofing et Cache Poisoning, on a mis en place un mécanisme permettant de vérifier l’authenticité des informations contenues dans une Record DNS (DNSSEC). Cette méthode fournit, pour chaque Resource Record de notre zone, une signature cryptographique afin de s’assurer que le contenu du ressource record n’a pas été modifié (à l’aide d’un hash contenu dans la signature cryptographique) et qu’elle provient bien de la zone indiquée (en chiffrant le hash avec la clé privé de la zone). Ces deux lignes nous permettent de faire tout ça : 
inline-signing yes;
dnssec-policy default;
La 1re ligne montre que les signatures sont stockées dans un fichier séparé du fichier de zone original, sous le nom l1-9.zone.signed. La seconde ligne indique que Bind utilise la politique par défaut pour le DNSSEC. Cette politique DNSSEC est un ensemble de paramètres utilisés pour sécuriser le DNS (algorithme cryptographique, type de clés, durées de vie de la clé,...).
Cette méthode DNSSEC permet de garantir l’authenticité et l’intégrité des échanges DNS, mais elle a une faille. Le DNSSEC ne garantit pas la confidentialité des échanges DNS ; le trafic DNS est échangé en clair. Pour résoudre cela, nous avons chiffré le trafic DNS en encapsulant les messages DNS dans des requêtes HTTP (qui sont elles-mêmes encapsulées dans du TLS). Ceci se nomme DNS over HTTP (DoH).

### Web
Les meilleurs moyens de contrer les potentielles menaces qui planent au-dessus d’un serveur web sont, par exemple, la mise en “quarantaine” du serveur en le mettant dans une zone DMZ (démilitarisée) afin de limiter les dégâts si jamais il y a une menace qui entre. La mise en place de pare-feu est une solution également des plus efficaces pour contrer toute attaque du type force brute. Enfin, la solution pour garder l’intégrité des données circulant est la mise en place de certificats et l’utilisation du protocole HTTPS étant chiffré par TLS.
Le protocole HTTPS avec chiffrement par TLS a pourtant une faille. Il est vulnérable aux attaques Drowns, qui consistent en des connexions SSL v2 afin d’espionner les accès TLS et en déduire la clé privée employée par le client cible qui se connecte avec les accès TLS.
Nous avons également mis en place une vérification des ports utilisés et nous utilisons des composants à jour. Le principe du moindre privilège est aussi appliqué dans ce cas, et SURTOUT dans ce cas. Pour terminer, nous surveillons (comme pour tous les autres services) les journaux afin de détecter si une personne malveillante n'aurait pas réussi à s'infiltrer dans notre réseau/infrastructure.


### Base de données
Afin de protéger la base de données, nous pouvons mettre en place un utilisateur qui a le moins de privilèges possible sur la base de données afin de limiter les dégâts possibles si celui-ci tombe entre de mauvaises mains. Nous mettons également notre base de données dans une zone séparée de tout autre service afin d’éviter des problèmes venant de l’extérieur du réseau. Un serveur intermédiaire va faire office de pont entre la base de données et les autres serveurs du réseau de l’entreprise.
Nous avons également mis en place une vérification des requêtes SQL envoyées à la base de données, ce qui permet d’accepter ou de rejeter certaines requêtes qui n'auraient pas le droit d’être exécutées avec l’utilisateur de base de données standard. Nous avons donc un système fonctionnant avec des requêtes paramétrées qui doivent être valides pour être traitées.
Si jamais la base de données est attaquée d’une quelconque manière, dans notre cas ce n'est pas grave car nous n'avons pas de données sensibles. Cependant, dans le cas d’une base de données contenant des données sensibles, il serait préférable d’avoir des sauvegardes régulières permettant de restaurer la base de données si celle-ci est supprimée par exemple. Il est également recommandé d'avoir un reverse proxy au niveau des serveurs web pour bloquer les requêtes non autorisées afin que les serveurs web ne fassent pas directement des requêtes à la base de données. Mal configurer le reverse proxy pourrait être dangereux et donner plusieurs failles donc il faut bien faire attention à bien configurer le reverse proxy. De plus, il est fortement recommandé d’avoir une bonne architecture séparant les différents services afin d’éviter que la base de données soit facilement accessible depuis l’extérieur.


### Mail
Afin de sécuriser les services de messagerie, il est possible de mettre en place du chiffrement de bout en bout et du chiffrement de l’échange, ce qui est même recommandé. Par exemple, en utilisant des ports spécifiques, on peut forcer l’utilisation du chiffrement TLS. Il est également possible et même recommandé de mettre en place du chiffrement de bout en bout en utilisant S/MIME ou PGP. Ainsi, les serveurs eux-mêmes ne peuvent pas lire le contenu des e-mails échangés et stockés, seuls les clients peuvent les déchiffrer. 
La seule faille serait le cas où le client pourrait ouvrir un mail malveillant qui permettrait à l’attaquant de lire les données de l’e-mail.
Les filtres anti-spam sont aussi une façon de limiter le trafic indésirable et les intrusions, ou de mettre hors service certaines machines. On peut configurer le serveur pour qu'il ne soit pas en mode Open Relay, configurer le reverse DNS pour le serveur MX afin d’éviter de recevoir des e-mails provenant de machines zombies, publier les adresses IP autorisées pour un domaine avec SPF afin que les e-mails entrants ne provenant pas d’une adresse IP de la “White List” soient rejetés directement, signer tous les e-mails sortants avec DKIM pour permettre aux e-mails sortants de certifier qu'ils viennent bien de notre domaine, en utilisant une signature électronique basée sur le principe de cryptographie asymétrique, annoncer sa politique de gestion anti-spam avec DMARC, et vérifier la conformité d’un domaine mail afin d’indiquer aux serveurs mails ce qu’ils doivent faire avec un mail ne passant pas les tests de validation.
Nous tenons également à préciser que dans le cadre d'échanges de mails avec le réseau extérieur, il y a des e-mails entrants et des e-mails sortants n’utilisant pas les mêmes protocoles, et donc ayant chacun leurs failles d’une certaine façon. C’est pour cette raison que la mise en place de nombreuses “barrières” lors de l’envoi ou de la réception d’un e-mail est nécessaire.


***

## Gestion des risques résiduels et procédures de détection/réaction/récupération
* Établir et sécuriser des systèmes de surveillances de logs sur chaque serveur et les rediriger vers une même sortie, empêcher l’accès au log permet d’éviter que l’attaquant récolte des données importantes sur l’état des serveurs et leurs fonctionnement, de plus cela permettrait de centraliser les informations pour y avoir accès plus facilement et pouvoir les analyser de manière efficace.

* Il faudrait également établir un système d’alerte automatique afin d’être informé rapidement en cas d’attaque, de crash ou autre problème pouvant arriver afin de pouvoir réagir le plus rapidement possible.


* Prévoir des analyses de vulnérabilités de manière récurrente afin d’évaluer et identifier les possibles failles non connues actuellement dans notre système et de vérifier que les contres-mesures déjà mises en place soient toujours d’actualité

* Mettre en place un test de continuité qui sera effectué régulièrement afin d’évaluer notre capacité à récupérer rapidement après un incident (sécurité, perte de données, crash,...) et établir des plans en réponse aux incidents qui permettront également une récupération rapide et fonctionnelle.

* Dans notre cas la formation et la sensibilisation n’est pas de première ordre car tous les acteurs du système s’occupent du développement de celui-ci, nous sommes donc déjà conscients des risques, et des manœuvres recommandées ou non recommandées. Cependant il pourrait être intéressant de se renseigner d’avantage sur d’autres menaces éventuels et de se tenir à jour par rapport à celle déjà existantes 

## Maintenance à long terme
* L’objectif serait à terme de sécuriser au maximum nos serveurs en appliquant le principe de moindre privilège dès que l’occasion se présente (comme le fait de mettre en read-only les volumes des conteneurs monter sur un dossier sur le vps hôte)

* Ajouter une potentiel détection automatique d’intrusion ou de tentative d’attaque via les logs
avec un système d’alarme qui préviendrait alors l’administrateur via mail / notifications push etc etc

* Automatiser la mise à jour des conteneur en utilisant un script afin de mettre à jour les systèmes (ex chaque semaine exécuter un sudo apt update)

* Vérification automatique avec alerte si des ports non utilisés de base s’ouvrent sans raisons apparente


***


### Bibliographie
- Utilisation de ChatGPT pour la correction de l'orthographe et de certaines structures de phrase sans en changer le contenu ainsi que mise en forme en markdown.