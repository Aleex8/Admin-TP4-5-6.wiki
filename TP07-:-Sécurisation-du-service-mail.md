# TP07 : Sécurisation du service mail
## 1. Mise en place du service mail
### 1.1. Configuration au niveau du DNS
Nous avons commencé par mettre en place le serveur mail dans notre config de zone.\
<img width="465" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/4fa01c96-b6bb-4eae-bd0f-7d216942042e">\
La 1re ligne indique le nom de notre serveur mail `mail.l1-9.ephec-ti.be.`\
La 2e ligne indique, à l'aide de l'IP `54.37.12.15`, la machine qui tient le rôle de serveur mail.

### 1.2. Récupération des fichiers du serveur mail
Nous avons commencés par récupérer les fichiers `compose.yaml` et `mailserver.env` pour le container mail.\
Ensuite, nous avec ajuster notre fichier `docker-compose.yml` en prenant bien soin d'indiquer le FQDN notre correspondant à notre serveur MX , `mail.l1-9.ephec-ti.be`, pour le hostname et en parcourant les ports et les volumes.
<img width="806" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/7feaa26c-bf32-4beb-a9cf-ccf87b06ae7a">\
Et enfin, nous avons modifiés le fichier `mailserver.env` en donnant la valeur "letsencrypt" à la variable SSL_TYPE pour utiliser les certificats générés par certbot.\
<img width="1110" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/f4976065-8104-4e9d-a58c-ca0ef782a7ef">

### 1.3. Certificats TLS
Nous avons modifié notre fichier `docker-compose.yml` en y ajoutant un volume qui met les certificats à disposition du serveur mail.
<img width="435" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/3cb11b37-8273-48f1-a684-c1356dd518dd">

### 1.4. Démarrage et test du serveur
Une fois avoir configuré le service mail, il faut le tester pour voir s'il fonctionne bien. Pour le tester nous avons installés Thunderbird comme logiciel client mail pour envoyer des mails et en recevoir, et nous le testons en envoyant des mail entre les deux comptes créés de notre domaine. Nous allons aussi tester les mails entrants (d'un autre domaine vers votre domaine) et sortants (vers un mail externe).

Mail entre les deux comptes de notre domaine (`tpuser@l1-9.ephec-ti.be`, `tpusertwo@l1-9.ephec-ti.be`) => ça fonctionne bien
<img width="1164" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/4ff7fe2b-2424-4128-acb2-7b0e7377ef50">

Mail entrant (d'un autre domaine vers notre domaine) => ça fonctionne bien
 <img width="1131" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/f81e508b-75b2-4108-9478-b1539c252cb3">

Mail sortant (de notre domaine vers l'extérieur) => ça fonctionne bien
<img width="1168" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/536b1f5d-142d-4d38-a13d-428cfa8344d6">

Afin de vérifier plus en détail les envois de mail, nous vérifions les logs pour identifier les différentes étapes :
 - Soumission
<img width="792" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/b17b6e71-25d4-45c2-aa35-5beb11c12c78">
`postfix/smtpd`nous indique que le serveur mail a bine accepté et reçu le mail.

 - Établissement de connexion TLS
<img width="1143" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/d74cbe16-b7af-4e33-9cb5-a77d9d5f4e7e">
`Anonymous TLS connection established` nous indique que le serveur de messagerie établit une connexion TLS

 - Placement dans la mailbox
<img width="1145" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/970f731d-e963-4d8e-8ab6-3365c0c6de89">


## 2. Sécurisation du service mail
### 2.1. Analyse du chiffrement TLS
