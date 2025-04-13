# TP7 : Sécurisation du service mail

Noms des auteurs :  Théo Cahuzac Thomas Girboux
Date de réalisation : 07/04/2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  

=> Pour l'instant nos services sont toujours sur le même vps
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  
- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

Nous avons d'abord ajouter les Resources Records nécéssaire :

C'est à dire, le MX et le A vers l'addresse ip du vps. 

--- 
![Capture d'écran 2025-04-13 100629](https://github.com/user-attachments/assets/d019e222-543e-442f-ae68-afd9166d7295)
--- 

on a entré ces commandes pour avoir le container avec le service mail. + 2 fichiers important : compose.yaml et mailserver.env
=>
`DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" `
`wget "${DMS_GITHUB_URL}/compose.yaml" `
`wget "${DMS_GITHUB_URL}/mailserver.env`"

ce qui nous donnes deux fichier : "compose.yaml" et "mailserver.env"

J'ai copier le contenu du compose.yaml et je l'ai coller dans un docker-compose.yml puis j'ai déplacer le compose.yaml vers un dossier "compose" pour avoir une "sauvegarde" au cas ou une erreur se produit.

dans le docker-compose.yml j'ai ajouté ces lignes : 
`- /etc/letsencrypt:/etc/letsencrypt,
     environment:
      SSL_TYPE: "letsencrypt"`

pour donner au service les clées letsencrypt et préciser qu'il doit les utiliser.


On fait ensuite un `docker-compose up --build`

Le service nous laisse 120 secondes pour entrer un user, on en rentre 2 et un alias avec le postmaster.
---
![Capture d'écran 2025-04-13 101742](https://github.com/user-attachments/assets/07b940af-69ab-4d76-9de7-4670620a1d2a)
![Capture d'écran 2025-04-13 101758](https://github.com/user-attachments/assets/f83939c7-2741-4ed6-9d32-e9e735b44e0b)
![Capture d'écran 2025-04-13 101911](https://github.com/user-attachments/assets/52b9de27-31d0-4774-a376-3d21122d6a07)
---

Tout d'abord on test voir si MXtoolbox sait reconnaitre notre service mail et la réponse est oui : 
--- 
![Screenshot from 2025-04-13 10-02-38](https://github.com/user-attachments/assets/3e30b23a-17f2-448b-b770-353652e15ff0)
--- 

Ensuite nous allons tester voir si le service fonctionne bien en se connectant à nos 2 boites mail via thunderbird. Et en envoyant des mails.

configuration des comptes mails
---
![Screenshot from 2025-04-13 09-49-42](https://github.com/user-attachments/assets/37036c93-22a5-4157-a132-14b225c22ed8)
---

Réception du 1 mail de user2, depuis user1 : 
---
![Screenshot from 2025-04-13 09-53-23](https://github.com/user-attachments/assets/1ba1ad11-2829-4670-ac82-d9a483194db9)

---

Réception du mail de user1 depuis user2 : 
---
![Screenshot from 2025-04-13 09-56-52](https://github.com/user-attachments/assets/2342f857-5eaa-4eeb-b649-dda44fa5be99)

---


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
2. Quel est le format de mailbox utilisé?  


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  