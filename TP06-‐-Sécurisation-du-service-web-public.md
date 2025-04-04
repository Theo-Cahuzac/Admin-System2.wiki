# TP6 : Sécurisation du service web public

Noms des auteurs :  Théo Cahuzac Thomas Girboux
Date de réalisation : 27-03-25

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur. 
 
Pour ce qui est du VPS, le système est à jour, le port d'écoute ssh est modifié (64141), on a créer un utilisateur avec des droits restreint qui est celui qui lance les programmes (normalement). désactivation de connexion avec root Et configuration de pare-feu avec iptable (+ fail2ban).
On ne peut se connecter au vps que grâce à des clées ssh.
ports ouvert = 43 (dns), 80 (http), 443 (https), 64141 (pour ssh).

Pour ce qui est des containers 
Mis à jour, seul le container web est accessible depuis l'extérieur (port 80 et 443). sinon les containers sont dans un réseau personnalisé : web et php dans un réseau, php et la db dans un autre réseau.


# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  

Comme expliqué au dessus, nous avons créée deux réseaux distinct, un pour le web et  php et l'autre pour php et la db. pour éviter un accès direct de web sur la db.

Dans le docker-compose on ajoute une ligne : 

![Capture d'écran 2025-03-27 173433](https://github.com/user-attachments/assets/94d6530b-812f-448d-af29-180f095ca5d1)

Là c'est pour php mais dans db on mettra juste dbphp_net et pou le web on mettra juste webphp_net.


- Etablissez une procédure de validation de l'isolation de la base de données.  

--- 

![Capture d'écran 2025-03-27 174920](https://github.com/user-attachments/assets/894838e7-5b7a-430b-9dc5-e9f0280afee1)
![Capture d'écran 2025-03-27 174934](https://github.com/user-attachments/assets/0b1b9a79-25af-42c6-a1eb-77302b4c2ceb)

---

✅ web ↔ php → OK

✅ php ↔ db → OK

❌ web ↔ db → Pas d'accès (comme prévu)


## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées

De base on à un utilisateur bind avec des accès restreint pour s'occuper de tout les containers.
La on à ajouter un utilisateur restreint à la db

- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 
## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  
=> Un certificat auto-signé est comme évoqué par son nom, signé par le détenant du site lui même et non par une autorité supérieur. Donc ça peut tout a fait être un site malveillant. (pas de chaine de confiance).

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle. 

---
 

![Capture d'écran 2025-03-27 190924](https://github.com/user-attachments/assets/9a9addbf-af54-4180-a823-a037b968686f)

==> problème : 
![Capture d'écran 2025-03-27 191250](https://github.com/user-attachments/assets/5f1751f5-bffb-4de8-988c-4cba2f378f3a)


![Capture d'écran 2025-03-27 191121](https://github.com/user-attachments/assets/40647f93-0a2b-4c1a-a3af-bf86264d3041)
![Capture d'écran 2025-03-27 191136](https://github.com/user-attachments/assets/724214aa-9af6-4332-b548-08c9661c182f)

---


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 

![Capture d'écran 2025-04-03 205905](https://github.com/user-attachments/assets/6c9bc39c-16c7-40b0-9a59-852c75eb228d)
![Capture d'écran 2025-04-03 205942](https://github.com/user-attachments/assets/8e9ed47a-0b3c-4b13-a12f-4fc8b0f706e8)


	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
---

![Capture d'écran 2025-04-03 210858](https://github.com/user-attachments/assets/ecd6e1c7-f737-42d5-95ed-556623ea60fe)
---

en 3 partie

	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

=> stocker dans /etc/letsencrypt/live/www.l2-9.ephec-ti.be


>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 



## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

![Capture d'écran 2025-04-03 225259](https://github.com/user-attachments/assets/09b0f51a-7d77-4ae1-9880-749451f6a2ee)

![Capture d'écran 2025-04-04 084404](https://github.com/user-attachments/assets/020c7cdf-8699-4080-89ee-7cea24e2ca6d)


