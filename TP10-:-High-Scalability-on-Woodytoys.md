# TP10 : High Scalability on Woodytoys

## 1.Mise en place d'une architecture de microservices
Découper notre application Woodytoys en microservices permet d'améliorer à notre application de s'adapter à une augmentation ou une diminution de la demande en ressources de manière fluide et efficace (= scalabilité), ainsi que d'améliorer sa maintenabilité et sa flexibilité. Chacun des microservices gère une fonction spécifique et est indépendant. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Nous avons séparons notre application en 3 microservices:

- `api`
   - Elle gère les opérations sur les "computation".

- `api2`
   - Elle gère les opération sur les produits tels que l'ajout d'un produit et la récupération du dernier produit.

- `api3`
   - Elle gère les opération sur les commandes tel que l'ajout d'une commande et la récupération du status d'une commande.

Avoir mis en place une infrastructure pour notre application nous donnés des avantages tels que:

- **L'indépendance des microservices :** Les microservies fonctionnent de manière indépendantes, ce qui fait que chaque microservice peut être développé de manière de manière différents et avec une équipe différente. Cela permet une meilleures gestion des tâches ainsi qu'une meilleures organisation.

- **Flexibilité du déploiement :** Les microservices, étants développés et déployés de manières indépendants les uns des autres, ceci facilite grandement les mises à jours et le déploiement continu de l'application.

- **Scalabilité ciblée :** Chacun des miroservies est développé de manière indépendante, ce qui permet d'utiliser les ressources de manière plus précise et plus efficace.

- **Meilleure granularité :** Nous pouvons ajuster la capacité de chaque micro-service de manière précise, en fonction de la demande ou des besoins spécifiques, sans avoir à augmenter la capacité de l'ensemble du système.

- **Une meilleure résistance aux pannes globales de l'application :** Même si un microservice tombe en panne, les autres microservices continueront de fonctionner de manière indépendantes. 


## 2.Mise en place de la communication asyncrone
Nous avons mis en place RabbitMQ comme message broker afin d'établir une communication asyncrone entre les microservices. RabbitMQ fonctionne sur base de files d'attentes dans lesquelles les messages sont transportés depuis les *publishers* (les microservices qui envoient les messages) vers les consumers (les microservices qui reçoivent et lisent les messages).

Voici comment nous avons procédés pour mettre en place RabbitMQ dans notre application:

1. Configuration de la connexion à RabbitMQ
   - Dans le fichier `main.py`, nous avons importé la bibliothèque `pika `afin de configuré la connexion à RabbitMQ.
   - Nous avons déclaré l'hôte RabbitMQ et avons établis une connexion  RabbitMQ à l'aide de `pika.BlockingConnection`
   - Nous avons créer un canal `channel` afin de pouvoir interagir avec RabbitMQ
<img width="634" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/32377cef-6481-486f-bd84-99d82a4ab1d2">

2. Déclaration d'une file d'attente
   - Nous avons déclarés une file d'attente `order' dans RabbitMQ. Cette file d'attente servira de stockage pour les messages 
   relatifs aux commandes.
<img width="291" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/473c43ad-2c39-4986-8424-f2ad1ac5b31e">


3. Envoi d'un message à RabbitMQ
   - Une fois une nouvelle commande créée, nous envoyons un message contenant les détails de la commande RabbitMQ
   - Dans la fonction process_order(), nous validons`status = woody.make_heavy_validation(order)` et enregistrons la commande 
   `woody.save_order(order_id, status, order`.
   - Nous envoyons un message à RabbitMQ à l'aide de `channel.basic_publish()`. Le message est envoyé à la file d'attente `order` à 
   l'aide du paramètre `routing_key` sous forme d'une chaîne JSON. La chaine JSON contient l'ID et le status de la commande.
<img width="892" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/81ddc360-ef95-4b51-94a1-f97ca414efc0">

4. Fonction `Callback`
Voir code

Utiliser un message broker (RabbitMQ) nous donnes plusieurs avantages tels que : 
   - **Séparation des microservices :** Les microservices peuvent échanger des informations de manière asynchrons sans être 
   directement interdépendants. En envoyant un message à RabbitMQ, un microservice peut confier une tâche à un autre microservice 
   sans attendre de réponse immédiate.

   - **Répartition de la charge de travail :** Les microservices peuvent êter scalés individuellement en fonctions de la charge de travail. Plusieurs instances d'un même microservice peuvent traiter les messages d'une file d'attente RabbitMQ, permettant ainsi de répartir la charge de travail.

 - **Résistant aux pannes :** Si un microservice consommateur tombe en panne, les messages sont conservés dans la file d'attente RabbitMQ jusqu'à ce que le microservice soit de nouveau opérationnel pour les traiter. Cela permet d'éviter la perte de messages et garantit une reprise fluide du traitement.

## 3.Mise en place de l'API Gateway
La mise en place d'une Api Gateway permet d'avoir une centralisation de toutes les requêtes des différents client afin de faire lui même les redirections vers les différents micro-services. Cela permet également de faire de l'authentification, de la surveillance du trafic et de la limitation des requêtes. 

Nous avons mis en place notre Api Gateway à l'aide de notre service Nginx '`reverse-proxy`' en modifiant le fichier de configuration de celui-ci comme ceci : 
```
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=1r/m;

server {
  listen 80;


  location ^~ /api/products {
    limit_req zone=api_limit burst=2 nodelay;
    proxy_pass http://api2:5000;
  }

  location /api/orders {
    limit_req zone=api_limit burst=2 nodelay;
    proxy_pass http://api3:5000;
  }

  location /api/misc {
    limit_req zone=api_limit burst=2 nodelay;
    proxy_pass http://api:5000;
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}
```
### Explication des lignes de la configuration
- `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=1r/m;`
    - **$binary_remote_addr** : Utilise l'adresse IP du client sous forme binaire pour identifier les requêtes.
    - **zone=api_limit:10m** : Définit une zone partagée nommée `api_limit` de 10 Mo pour stocker les données de limitation.
    - **rate=1r/m** : Limite le taux de requêtes à 1 requête par minute pour chaque adresse IP.
- `location ^~ /api/products { ... }`
    - **limit_req zone=api_limit burst=2 nodelay;**
    - **zone=api_limit** : Utilise la zone de limitation `api_limit` définie précédemment.
    - **burst=2** : Permet jusqu'à 2 requêtes supplémentaires en rafale au-delà de la limite définie.
    - **nodelay** : Traite immédiatement les requêtes en rafale sans délai.
- `location /api/orders { ... }`
    - **limit_req zone=api_limit burst=2 nodelay;**
    - Utilise les mêmes paramètres de limitation que pour `/api/products`.
- `location /api/misc { ... }`
    - **limit_req zone=api_limit burst=2 nodelay;**
    - Utilise les mêmes paramètres de limitation que pour les autres API.

### Démonstration du fonctionnement
<img width="960" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/126523b1-ad98-49b5-ab25-17b91d716418">

> Ici l'image démontre bien que l'Api Gateway fait bien son travail et limite le nombres de requêtes par minutes par client

1. Nous avons d'abord fais une requête en introduisant "blabla" et en cliquant sur le bouton "Heavy Computation"
2. Nous avons ensuite voulu faire une deuxième requête en demandant d'afficher le dernier produit en cliquant sur "Get Last product"
3. On peut bien remarquer que la deuxième demande a été refusée par l'Api car nous avons définis dans la configuration que chaque client (adresse IP)  n'a droit qu'à une requête par minute

### Conclusion
En conclusion on peut dire que les atouts de notre Api Gateway sont : 
- Un point d'entrée unique permettant un contrôle du trafic
- Un routage des demandes permettant d'autoriser ou non des requêtes de clients et de pouvoir appliquer des conditions sur les différentes requêtes
- Une limitation des débits de requêtes afin de faire de la répartition de charge et permettre ainsi d'éviter des "failover" de micro-services du à une surcharge
- Et pleins d'autres application que nos n'avons pas mis en place dans le cadre de ce TP
