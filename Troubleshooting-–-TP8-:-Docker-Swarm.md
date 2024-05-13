# Rapport de dépannage – Problème d'ajout de worker et de manager
- Brugger Alexandre
- Vervaeren Lucien
- Detilleux Bruno
- Groupe : l1-9

## Outils / commandes
Ufw (« Uncomplicated FireWall »)
-	Machine/lien : VPS leader et VPS worker et/ou manager
-	Commande : **```ufw allow from [ip] to any port [port] proto tcp```** | **```ufw delete allow from [ip] to any port [port] proto tcp```** | **```ufw enable```** | **```ufw status```**
-	Explication fonctionnement des commandes : 
Toutes les commandes ufw sont des règles sur les connexions entrantes et sortantes de la machine fonctionnant comme un pare-feu.
	* **```ufw allow from [ip] to any port [port] proto tcp```** : cette commande-ci permet d’autoriser les connexions sur le port spécifié uniquement pour l’adresse ip spécifiée.
	* **```ufw delete allow from [ip] to any port [port] proto tcp```** : cette commande-ci permet de supprimer la règle permettant la connexion au port spécifié pour l’adresse ip spécifiée.
    * **```ufw enable```** : cette commande permet l’activation de ‘ufw’ car celui-ci n’est pas activé par défaut sur les appareils Ubuntu/Linux. Il permet également de mettre à jour les règles actives en activant les règles créent depuis la dernière « mise à jour ».
	* **```ufw status```** : cette commande permet de vérifier le statut actuel de l’outil ainsi qu’un résumé des règles misent en placent. (**```ufw status verbose```** permet une description détaillée de toutes les règles misent en application ainsi que la direction du trafic dans les règles)

Docker
-	Machine/lien : VPS leader et VPS worker et/ou manager
-	Commande : **```docker swarm init```** | **```docker swarm join --token [token] [ip]:[port]```** | **```docker swarm leave```** | **```docker swarm join-token manager```** | **```docker node ls```** | **```docker node remove [id du nœud]```**
-	Explication fonctionnement des commandes : 
La commande Docker couplée à des paramètres permet d’exécuter pas mal d’opérations sur les containers, images, réseaux virtuels et les volumes de ceux-ci.
	* **```docker swarm init```** : cette commande permet d’initialiser directement un environnement docker prêt à être employé par exemple avec Swarm. La commande créer tous les fichiers de base nécessaire.
	* **```docker swarm join --token [token] [ip]:[port]```** : cette commande permet de joindre un nœud (une machine) comme ‘worker’ ou ‘manager’ a un ‘swarm’.
	* **```docker swarm leave```** : cette commande va permettre de faire quitter la machine sur laquelle on l’exécute du ‘swarm’ auquel elle est liée.
	* **```docker swarm join-token manager```** : cette commande permet de générer un ‘token’ manager pour joindre une machine en tant que ‘manager’ (car par défaut les ‘tokens’ généré sont d’office des ‘tokens worker’)
	* **```docker node ls```** : cette commande permet de lister tous les nœuds faisant partie et étant géré par le ‘swarm’.
	* **```docker node remove [id du nœud]```** : cette dernière commande va permettre de supprimer un nœud existant.

***

## Collecte des symptômes
-	Dans la collecte des symptômes nous avions ceci comme problème lorsque l’on voulait ajouter le VPS de Bruno ou bien d’Alexandre au dans le cluster du VPS leader (celui de Lucien) :

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/0926a467-79c3-46a1-9918-1c7b9669d458)

-	Ensuite, après avoir ouvert le port 2377 du VPS de Lucien pour les adresses ip des 2 autres VPS nous avons réessayé les opérations et désormais nous obtenions ceci comme résultat : 

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/80cde238-f212-4358-b4c7-15a7b142bda0)

-	Mais les 2 VPS étaient alors ajoutés en tant que ‘worker’ et non en tant que  ‘manager’, et lorsque l’on générait une ‘token manager’ (comme ceci) :

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/46798db3-da79-473d-aa04-4e6c5fb9153e)

-	et qu’on essayait de les ajouter nous obtenions ceci comme réponse : 

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/b67326b2-43e5-4908-9bd7-735727a45904)

***

## Analyse et explications du problème

Le port utilisé par Swarm pour établir des connexions avec les nœuds (machines) tels que les ‘workers’ et les ‘managers’ est le port 2377, mais celui-ci n’est pas ouvert par défaut. Lorsque nous voulons ajouter des machines à notre Swarm en tant que ‘workers’, il suffit d'ouvrir le port 2377 sur la machine ‘leader’. Cependant, pour que ces machines puissent rejoindre le Swarm en tant que ‘managers’, une configuration supplémentaire est nécessaire.

En effet, les ‘managers’ nécessitent une communication bidirectionnelle avec le ‘leader’ pour participer pleinement à la gestion du cluster. Par conséquent, outre l'ouverture du port 2377 sur la machine ‘leader’, il est essentiel de permettre les requêtes entrantes sur ce port en provenance de l'adresse IP du ‘leader’ vers les autres machines du Swarm. Cela garantit que les ‘managers’ peuvent établir une connexion sécurisée avec le ‘leader’ et participer activement à l'orchestration des conteneurs.

***

## Proposition de résolution
- Afin de résoudre le problème nous avons d’abord regardé quels ports étaient utilisé avec la commande suivante ‘ufw’ qui nous retournait ceci pour le VPS leader (et pareil pour les 2 autres VPS à part que les ports ssh sont différents sur chacun) :
<img width="454" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/7c38a85f-a3f3-4582-b05e-656801ada9b8">

- Nous avons donc ouvert le port 2377 sur le VPS de Lucien pour les 2 autres VPS comme ceci (avec leurs adresses ip respectives) :
<img width="454" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/5f2cd3a6-d306-4f1e-b05e-31c327559476">

- Après avoir donc fait ceci nous pouvions enfin ajouter les VPS de Bruno et Alexandre en tant que ‘worker’ mais on ne pouvait pas encore les ajouter en tant que ‘manager’ donc nous avons également ouvert les ports 2377 sur les 2 autres VPS (exemple ci-dessous avec le VPS de Bruno, mêmes opérations avec le VPS de Alexandre : 
<img width="454" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/778aa16f-374c-42d2-8c04-4b186fea33a5">

- Ensuite nous avons essayé d’ajouter les 2 VPS en tant que ‘manager’ dans le ‘swarm’ et cela a réussi (exemple avec le VPS de Bruno sur l’image ci-dessous) :
<img width="454" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/9e408dc1-182f-4664-8b6c-1043df31572c">

***

## Résultats attendus
![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/0668d5b8-2f86-4ca2-931d-8b540319d003)

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/7b2690b1-d340-4f3c-9890-a3d5834cf3dc)

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/4544b78b-4234-4243-9ef7-18676842e3bc)

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/dc1e21e6-9bf5-4a75-a5e0-0b4ee15de438)

![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/115705028/9d1274de-d88f-4a64-bd1c-8b989f8eb4ce)

*** 

## Conclusion
En conclusion le port 2377 doit être ouvert sur toutes machines composant le ‘swarm’ qui a des privilèges d’exécution et de gestion d’autres machines/nœuds (tel que les ‘managers’ qui gèrent les ‘workers’) ainsi que supervision et contrôle du cluster. Les communications entre ‘managers’ et entre ‘managers’ et ‘leader’ sont des communications bidirectionnelle nécessitant donc une opération supplémentaire au niveau de l’accès des ports.

La résolution de ce problème peut être trouvée très rapidement comme très lentement, si on ne se renseigne pas sur la documentation des softwares que nous utilisons, nous pouvons perdre beaucoup de temps à chercher et à tourner en rond. Il faut se mettre en tête que lorsque nous essayons de faire communiquer entre eux différents services / machines, il faut automatiquement bien s'assurer que les ports de communications nécessaires soient bien établis, actifs et paramétrés de la manière adéquate. Nous avons eu également un problème similaire lors de l'élaboration du tp9 où un problème de port empêchait la communication de nos services dans notre stack lorsqu'ils étaient déployés sur un nœud différent.
