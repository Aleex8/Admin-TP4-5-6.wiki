# TP10 : High Scalability on Woodytoys

## 1.Mise en place d'une architecture de microservices
Découper notre application Woodytoys en microservices permet d'améliorer à notre application de s'adapter à une augmentation ou une diminution de la demande en ressources de manière fluide et efficace (= scalabilité), ainsi que d'améliorer sa maintenabilité et sa flexibilité. Chacun des microservices gère une fonction spécifique et est indépendant. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Nous avons séparons notre application en 3 microservices:

- `api`
   - Elle gère les opérations sur les "computation".

- `api1`
   - Elle gère les opération sur les produits tels que l'ajout d'un produit et la récupération du dernier produit.

- `api2`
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


Utiliser un message broker (RabbitMQ) nous donnes plusieurs avantages tels que : 
   - ** Séparation des microservices : ** Les microservices peuvent échanger des informations de manière asynchrons sans être 
   directement interdépendants. En envoyant un message à RabbitMQ, un microservice peut confier une tâche à un autre microservice 
   sans attendre de réponse immédiate.

   - ** Répartition de la charge de travail : ** Les microservices peuvent êter scalés individuellement en fonctions de la charge de travail. Plusieurs instances d'un même microservice peuvent traiter les messages d'une file d'attente RabbitMQ, permettant ainsi de répartir la charge de travail.

 - ** Résistant aux pannes : ** Si un microservice consommateur tombe en panne, les messages sont conservés dans la file d'attente RabbitMQ jusqu'à ce que le microservice soit de nouveau opérationnel pour les traiter. Cela permet d'éviter la perte de messages et garantit une reprise fluide du traitement.

## 3.Mise en place de l'API Gateway

