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


