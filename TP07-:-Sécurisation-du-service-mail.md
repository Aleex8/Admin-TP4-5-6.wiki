# TP07 : Sécurisation du service mail
## 1. Mise en place du service mail
### 1.1. Configuration au niveau du DNS
Nous avons commencé par mettre en place le serveur mail dans notre config de zone.\
<img width="465" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/4fa01c96-b6bb-4eae-bd0f-7d216942042e">\
La 1ère ligne indique le nom de notre serveur mail `mail.l1-9.ephec-ti.be.`\
La 2ème ligne indique, à l'aide de l'IP `54.37.12.15`, la machine qui tient le rôle de serveur mail.

### 1.2. Récupération des fichiers du serveur mail
Nous avons commencés par récupérer les fichiers `compose.yaml` et `mailserver.env` pour le container mail.\
Ensuite, nous avons ajuster notre fichier `docker-compose.yml` en prenant bien soin d'indiquer le FQDN correspondant à notre serveur MX , `mail.l1-9.ephec-ti.be`, pour le `hostname` et en parcourant les ports et les volumes.

<img width="806" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/7feaa26c-bf32-4beb-a9cf-ccf87b06ae7a">\
Et enfin, nous avons modifiés le fichier `mailserver.env` en donnant la valeur "letsencrypt" à la variable `SSL_TYPE` pour utiliser les certificats générés par certbot.

<img width="1110" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/f4976065-8104-4e9d-a58c-ca0ef782a7ef">

### 1.3. Certificats TLS
Nous avons modifié notre fichier `docker-compose.yml` en y ajoutant un volume qui met les certificats à disposition du serveur mail.

<img width="435" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/3cb11b37-8273-48f1-a684-c1356dd518dd">

### 1.4. Démarrage et test du serveur
Une fois avoir configuré le service mail, il faut le tester pour voir s'il fonctionne bien. Pour le tester nous avons installés Thunderbird comme logiciel client mail pour envoyer des mails et en recevoir, et nous le testons en envoyant des mails entre les deux comptes créés de notre domaine. Nous allons aussi tester les mails entrants (d'un autre domaine vers notre domaine) et sortants (vers un mail externe).

Mail entre les deux comptes de notre domaine (`tpuser@l1-9.ephec-ti.be`, `tpusertwo@l1-9.ephec-ti.be`) => ça fonctionne bien.

<img width="1164" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/4ff7fe2b-2424-4128-acb2-7b0e7377ef50">



Mail entrant (d'un autre domaine vers notre domaine) => ça fonctionne bien !
<img width="1131" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/f81e508b-75b2-4108-9478-b1539c252cb3">


Mail sortant (de notre domaine vers l'extérieur) => ça fonctionne bien !
<img width="1168" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/536b1f5d-142d-4d38-a13d-428cfa8344d6">


Afin de vérifier plus en détail les envois de mail, nous vérifions les logs pour identifier les différentes étapes :
 - Soumission
<img width="792" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/b17b6e71-25d4-45c2-aa35-5beb11c12c78">

`postfix/smtpd` nous indique que le serveur mail a bien accepté et reçu le mail.

 - Établissement de connexion TLS
<img width="1143" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/d74cbe16-b7af-4e33-9cb5-a77d9d5f4e7e">
`Anonymous TLS connection established` nous indique que le serveur de messagerie établit une connexion TLS.

 - Placement dans la mailbox
<img width="1145" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/970f731d-e963-4d8e-8ab6-3365c0c6de89">


## 2. Sécurisation du service mail
### 2.1. Analyse du chiffrement TLS

### 2.2. Authentification du domaine
#### 2.2.1. L’alignement des records MX-PTR-A
Nous pouvons voir que Le Reverse DNS du serveur mail correspond au Forward DNS (record A) du MX du sous-domaine.
<img width="1044" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/9fd5ada6-02f1-4ea0-951c-5a74d442a552">

#### 2.2.2. SPF
SPF est correctement configuré pour le sous-domaine : \
<img width="372" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/8dd47aa7-607d-423f-b210-9f3c96d8f728">\
Le service mail passe bien les tests MXTools et DKIM validator pour SPF.\
![image](https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/d9555c05-92e5-4aca-a25e-ea19df5e83c6)
<img width="470" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/9c72e26e-142d-43e7-902d-82f433a65223">



#### 2.2.3. DKIM
Le serveur mail contient un RR DKIM valide par n'importe quel autre client.
<img width="1022" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/9a3e08d7-639b-44b5-b552-867b1c628728">\
Le service mail passe bien les tests DKIM Validator.\
<img width="472" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/894a79cd-320e-43ba-8e38-d383ff3fb16f">

#### 2.2.4 DMARC
Nous avons configuré une politique cohérente et correcte pour le sous-domaine.
<img width="1203" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/59a1b7f9-da58-4b61-b333-564f3b3dda13">
Le service mail passe bien les tests sur MXTools.
<img width="889" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/cdedc530-ed7a-456c-b9e8-766cc87c755a">

### 2.3. Filtrage du spam
SpamAssassin a bien été activé et le service mail passe bien les tests de DKIM validator pour les spams.
<img width="1172" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/df259bab-e464-41e7-98c8-d6452f75a603">
<img width="463" alt="image" src="https://github.com/Aleex8/Admin-TP4-5-6/assets/146028413/84e95bd8-e8df-46a2-9f80-155ba40bafde">






