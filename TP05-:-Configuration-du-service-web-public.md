# TP05

## Configuration du fichier nginx.conf du container 'WEB'


[nignx.conf](https://github.com/Aleex8/Admin-TP4-5-6/blob/master/web/config/nginx.conf)



## Configuration du fichier named.conf du container 'DNS'


[named.conf](https://github.com/Aleex8/Admin-TP4-5-6/blob/master/tp4/config/named.conf)


## Configuration du fichier de zone du container 'DNS' nommé 'l1-9.zone'


[fichier de zone](https://github.com/Aleex8/Admin-TP4-5-6/blob/master/tp4/config/l1-9.zone)

## docker-compose

[docker-compose.yaml](https://github.com/Aleex8/Admin-TP4-5-6/blob/master/docker-compose.yml)

### Explications du docker-compose

* Le docker compose permet de lancer les 4 containers : DNS, WEB, PHP, MARIADB
* le docker compose met en réseau les containers : DNS, WEB, PHP, MARIADB (cependant je ne suis pas sur que ce soit utile de mettre le container DNS en réseau avec les autres à vérifier)
* build : permet de créer une image à partir d'un Dockerfile 
* le volume du container MARIADB permet d'exécuter le fichier woodytoys.sql dès la création de la db
* le :RO des volumes /home/tpuser/web/html:/var/www/html/www:ro des containers WEB et PHP indique que les fichiers sont en read only


***


## DIG Section & Answers

### dig @localhost www.l1-9.ephec-ti.be
```
tpuser@vps-baf4dcab:~$ dig @localhost www.l1-9.ephec-ti.be

; <<>> DiG 9.11.5-P4-5.1+deb10u10-Debian <<>> @localhost www.l1-9.ephec-ti.be
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31342
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: f045fec4e539baaa010000006612b6956166eddbf2d8a5f3 (good)
;; QUESTION SECTION:
;www.l1-9.ephec-ti.be.          IN      A

;; ANSWER SECTION:
www.l1-9.ephec-ti.be.   86400   IN      A       54.37.12.15

;; Query time: 0 msec
;; SERVER: ::1#53(::1)
;; WHEN: Sun Apr 07 15:07:01 UTC 2024
;; MSG SIZE  rcvd: 93

```

### dig @localhost home.l1-9.ephec-ti.be 
```
tpuser@vps-baf4dcab:~$ dig @localhost home.l1-9.ephec-ti.be

; <<>> DiG 9.11.5-P4-5.1+deb10u10-Debian <<>> @localhost home.l1-9.ephec-ti.be
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 40938
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ff2a282c115038e8010000006612b70a73b6cbef1a8fd2ee (good)
;; QUESTION SECTION:
;home.l1-9.ephec-ti.be.         IN      A

;; ANSWER SECTION:
home.l1-9.ephec-ti.be.  86400   IN      CNAME   l1-9.ephec-ti.be.

;; AUTHORITY SECTION:
l1-9.ephec-ti.be.       86400   IN      SOA     ns.l1-9.ephec-ti.be. admin.l1-9.ephec-ti.be. 2024040409 14400 3600 604800 86400

;; Query time: 0 msec
;; SERVER: ::1#53(::1)
;; WHEN: Sun Apr 07 15:08:58 UTC 2024
;; MSG SIZE  rcvd: 137
```
