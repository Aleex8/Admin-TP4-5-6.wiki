# 1. Docker stack : Woodytoys sur Swarm

# 2. Mise en place d’une cache
Nous allons utiliser la stratégie "Cache-Aside" dans woodytoys, cette stratégie a pour but d'accélérer les performances et réduire les requêtes faites pour la lecture de données dans la db (cela permet donc de réduire la charge sur la base de données). 
## Avantages de la stratégie "Cache-Aside"
L'utilisation de la stratégie "Cache-Aside" présente plusieurs avantages :

* Une réduction de la charge sur la base de données : En mettant en cache les données fréquemment accédées, nous réduisons le nombre de requêtes directes à la base de données, ce qui allège la charge sur celle-ci.

* Amélioration des temps de réponse : Lorsque les données sont présentes dans la cache, nous pouvons les récupérer rapidement sans avoir à interroger la base de données, ce qui améliore considérablement les temps de réponse de l'application.

* Évolutivité et performance : En répartissant la charge entre le cache et la base de données, nous pouvons gérer un plus grand nombre de requêtes simultanées et améliorer les performances globales de l'application.


![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/a922cdbd-1ee0-4553-a247-38c11c523783)


Elle fonctionne comme ceci : Lors d'une requête de lecture est demandée par le serveur web, l'api va aller vérifié en amont si la donnée ne se trouve pas dans la cache, si elle s'y trouve alors elle ne prendra même pas la peine de faire une requête de lecture à la db. Cependant en cas de cache miss, l'api ira consulter la db et une fois la valeur récupérée elle ira l'inscrire dans la cache

Le temps de vie de la donnée dans la cache est de 60s. Il est essentiel de choisir une durée d'expiration appropriée en fonction de la fréquence de mise à jour des données et des besoins de l'application. Une durée trop courte entraînera des accès fréquents à la base de données, tandis qu'une durée trop longue risque de servir des données obsolètes.

## Pour l'exemple, nous l'avons introduite dans la requête de récupération du dernier produit

![code-cache](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/1d33f732-51ac-40f9-9bf0-083d997c3fbb)

Dans ce code, la fonction get_last_product() initie une demande de lecture dans la cache redis.
* si cette valeur existe dans la cache alors on renvoie directement la valeur.
* si cette valeur n'existe pas (renvoie null) alors on effectue une demande de lecture au niveau de la db et ensuite on l'écrit dans la cache pour un temps de vie de 60s.

## Résultat :
Voici l'image de la durée de la requête quand on s'adresse directement à la db : 

![before_cache](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/4240dacb-e24f-4f84-9507-0710fdf6bf1e)

Nous pouvons voir que la requête a été effectuée en SEULEMENT 15 petites secondes...

Alors que une fois la donnée dans la cache : 

![after-cache](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/a1a3a63e-fda2-4e5a-8e5a-8fe1d233509a)

La requête s'exécute en quelques millisecondes. La différence est très flagrante

# 3. CDN (Content Delivery Network)
 Dans le but d'améliorer les performances de notre site nous avons mis en place un CDN (plutôt nous faisons appel à un service de CDN).
Le CDN va servir dans le cadre de notre infrastructure à tout simplement fournir une copie de notre site statique aux serveurs de cette entreprise  répartit un peu partout géographiquement. Lorsqu'un client voudra obtenir la page cela va faire appel à notre DNS uniquement si la page web ne se trouve pas dans un serveur plus proche que le serveur hébergeur de base (nos VPS). Cela accélérera alors la procédure de fournissement de la page web au client permettant un affichage rapide du résultat et une répartition de charges.

Dans le cadre du cours nous avons été inciter à utiliser le service CDN de chez GCore (qui est gratuit). Ce CDN étant réputé pour être efficace et fiable.

## Configuration du service et intégration du système avec notre DNS
Afin de configurer GCore avec notre DNS nous avons suivis les instructions données sur le site, et les étapes à opérer au niveau de notre DNS furent les suivantes : 
- Ajouter dans notre fichier de zone de notre DNS la ligne suivante : 

   ```cdn.www.l1-9.ephec-ti.be. CNAME cl-glea58852f.gcdn.co.```
   > Nous avons dû indiquer le CNAME avec un chemin absolu car le chemin relatif ne fonctionnait pas dans notre cas.

- Ensuite nous avons du changer le chemin où aller chercher l'image afin qu'il puisse aller chercher celle hébergée sur les serveurs du CDN. Pour faire ceci nous avons modifier le chemin source de l'image dans le fichier HTML '**index.html**' comme ceci : 

  ```<img style="position: absolute ; top:0 ; left: 0; z-index: -100;" src="http://cdn.www.l1-9.ephec-ti.be/5mo.jpg" alt="image"/>```

## Résultats après avoir mis en place un CDN
Nous avons enfin des temps de chargement convenable tournant en dessous de la seconde comparé à avant où l'on tournait souvent aux alentours des 5 à 13 secondes de chargement. 

Voici donc le résultat obtenu au niveau des temps de chargement ainsi que de l'origine de l'image étant bien en provenance du CDN : 

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/7440f6b7-e697-423c-a049-a5e79a9858f0)

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/f1bfe89f-1626-4f7d-9aaa-e071b2e20e40)

Grâce à la mise en place de ceci cela nous permet d'avoir des améliorations tel que : 
- Un gain de temps au niveau du chargement de la page web au niveau des éléments et ressources statique
- Une diminution au niveau de la charge de travail de nos services sur nos VPS permettant ainsi plus de trafic qu'auparavant sans les surcharger
- Améliorer la disponibilité de notre site internet sans y changer la scalabilité

Voilà donc les atouts de la mise en place de moyen tel que celui-ci et l'impact positif que cela peut avoir sur un site non optimisé. 

# 4. Database : réplication de type `read - write`
Dans le cadre de la haute disponibilité les infrastructures sont plus souvent sollicitée en terme de lecture qu'en terme d'écriture. De ce fait les bases de données sont souvent l'élément en surcharge dans les infrastructures étant généralement plus "lente" que les autres services (car elles doivent lire et traiter de grandes quantités de données).

Pour remédier à ce genre de problèmes récurrent une technique souvent appliquée est la réplication des données des base de données en créant plusieurs instances de base de données. 

## Fonctionnement
Généralement il y a une base de données qui est la base de données `maitresse` où les opérations d'écriture et de lecture se feront, et il y a une ou plusieurs base de données `esclaves` qui vont être sollicitées en lecture.

La base de données maitresse va être la base de données mise à jour en première (traitant les données en écriture en priorité) et les base de données esclaves vont être des copies de la base de données maitresse.
> Les bases de données esclaves souvent sont réparties en 2 catégories : 
> - celles qui sont copiées en synchrone et donc vont copier les données dés qu'une modification est appliquée à la base de données maitresse
> - celles qui sont copiées en asynchrone et qui vont être sollicitée en lecture vont être des images de la base de données maitresse et seront "mises à jour" une fois de temps en temps (la récurrence étant définie par l'entreprise)

## Exemple
Pour expliciter un peu le concept nous pouvons imaginer une entreprise qui a beaucoup de client par jour se connectant au site web qui permet d'entrer de nouvelles données dans la base de données. Il y a des clients qui vont juste venir solliciter leurs données sans y écrire car exemple "ils sont déjà inscrit". La base de données devant traiter beaucoup de données est généralement plus lente et va donc passer un temps donné pour répondre à la requête d'un client. Pour éviter des temps de chargement trop long lorsque plusieurs clients font une requête en même temps (imaginons) un load balancer va répartir la charge en faisant appel à la base de données esclave qui traite les données en lecture.

Ainsi la charge va être répartie accélérant le nombre de requête auquel le système peut répondre. Nous avons alors une répartition de charge comme ce que veut le principe de haute disponibilité.

## Les avantages
Les majeurs atouts d'un système comme ça sont : 
- Pour le `synchrone` : 
    - Une répartition des charges accrue permettant à la DB maitre de traiter prioritairement les requêtes en quête d'écriture
    - La perte de données réduite en cas de défaillance de la base de données maitresse car celles-ci mettent à jour directement les informations

- Pour `l'asynchrone` : 
    - Une répartition des charges avec une latence ne ralentissant ainsi pas la base de données maitresse
    - Une récupération de backup sans risque d'erreur de lecture (car dans le système asynchrone si une défaillance se forme pendant qu'une réplication des données se fait il peut potentiellement y avoir des données corrompue sur les base de données esclaves copiant à ce moment là)

## Conclusion
Même si une mise en place comme celle présentée sur le schéma dans le cours pour l'exemple est une méthode qui permettrait une certaine redondance et donc une réduction de perte des données et une plus haute disponibilité que sans, ce type d'infrastructure serait meilleurs si il existait au minimum deux base de données maitresse (donc écriture et lecture) et deux voir trois bases de données esclaves (donc uniquement lecture) avec des systèmes différents de réplication des données (donc du synchrone et de l'asynchrone).