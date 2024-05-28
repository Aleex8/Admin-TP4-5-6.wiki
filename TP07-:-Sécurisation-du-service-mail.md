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

