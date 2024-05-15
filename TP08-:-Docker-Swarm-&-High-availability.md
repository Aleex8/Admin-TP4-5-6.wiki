TP08

## **Introduction :**
* Swarm : 
> Le mode Swarm de docker est un outil qu'on appelle 'Orchestrateur'. Il permet la gestion et la coordination de plusieurs systèmes informatiques, applications et/ou services qui enchainent des tâches multiples afin d'exécuter des workflows ou des processus plus larges. L'orchestration est à différencier de l'automatisation qui elle prend en charge les tâches techniques alors que de son côté, l'orchestrateur prend en charge les workflows composés de nombreuses tâches techniques. Docker Swarm est donc un processus d'automatisation de la mise en réseau et de la gestion des conteneurs afin de pouvoir déployer des applications à grande échelle.

> Il permet une haute disponibilité en utilisant un cluster d'hôtes Docker fonctionnant en mode Swarm. Certains de ces hosts (appelés nodes) vont agir soit en tant que manager afin de gérer le cluster et d'autres vont agir en tant que workers qui reçoivent simplement les ordres à exécuter. Cette configuration assure une résilience accrue et la possibilité d'appliquer des mises à jour incrémentielles sans temps d'arrêt ce qui est un point extrêmement important dans un environnement de production.

***

## Éléments clés de notre cluster Swarm :

`tpuser@lucman:~$ docker node ls`

| ID                        | HOSTNAME | STATUS | AVAILABILITY | MANAGER STATUS | ENGINE VERSION |
|---------------------------|----------|--------|--------------|----------------|----------------|
| vsfsgculw3eb7btdel821k5zv | alexman  | Ready  | Active       | Reachable      | 25.0.3         |
| u9y7gnstqtnazd1tna7hkkag0 | bruman   | Ready  | Active       | Reachable      | 25.0.3         |
| idr1tnagitebisgbmlw3y7n9v | lucman   | Ready  | Active       | Leader         | 26.1.0         |

***

`tpuser@lucman:~$ docker info`

![swarm](https://github.com/Aleex8/Admin-TP4-5-6/assets/116179598/2131721e-8be4-49b6-9426-e33143a69caf)

`tpuser@lucman:~$ docker service ls`

| ID            | NAME          | MODE        | REPLICAS | IMAGE                        | PORTS           |
|---------------|---------------|-------------|----------|------------------------------|-----------------|
| z370sb4x16bs  | woody_api     | replicated  | 1/1      | insanytil/woody_api:1       |                 |
| tu4b5tnr1nbs  | woody_db      | replicated  | 1/1      | insanytil/woody_database:1  | *:3306->3306/tcp|
| s2wlnu784n0h  | woody_front   | replicated  | 1/1      | insanytil/woody_front:1     |                 |
| esk3l67beo33  | woody_redis   | replicated  | 1/1      | redis:latest                 | *:6379->6379/tcp|
| ks2gqpmacv8p  | woody_reverse | replicated  | 1/1      | insanytil/woody_rp:1        | *:80->80/tcp    |

## Commandes essentielles : 

* `docker service scale <votre_service>=X` permet d'augmenter / diminuer le nombre de replica pour un service
> Si on lançe la commande `docker service scale woody_front=3` cela changerai alors le nombre de service woody-front à 3 replica. Cependant il faudra mettre à jour notre image si on veut que pour la prochaine fois que nous lançons le service celui-ci soit créer 3 fois (3 replica) nous pouvons réaliser ceci grâce à la commande `docker service update --image=<votre_nouvelle_image> <votre_service>`

## Analyse :
Nous pouvons remarquer que la communication de  gestion du cluster s'effectue sur le port 2377 (TCP),
que la communication entre les nodes s'effectue au niveau du port 7946 (TCP/UDP)
et que le trafic d'un network overlay s'effectue au niveau du port 4789 (TCP)

Ces ports doivent donc être ouverts sur chaque nodes pour assurer le bon fonctionnement des services mis en place, imaginons qu'un service créé sur un node ait besoin d'utiliser un service situé sur un autre node, si ces ports ne sont pas ouverts cela ne sera pas possible et empêchera donc le service voire même l'application toute entière de fonctionner correctement

