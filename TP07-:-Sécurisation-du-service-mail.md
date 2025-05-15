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


Nous allons tester voir si le service fonctionne bien en se connectant à nos 2 boites mail via thunderbird. Et en envoyant des mails.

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

1)
les utilisateurs sont gèrer avec une db, si l'on se rend dans le container et dans le dossier /etc/dovecot : 
---
![Capture d'écran 2025-04-13 103201](https://github.com/user-attachments/assets/1f6d8ed6-dc0e-463b-b6a6-0f87376a59ad)
---

par exemple, dbuser contient les différents utilisateurs du service mail, avec le mots de passe chiffré. C'est utilisé par Dovecot pour l'authentification en IMAP.


2)
Pour ce qui est du format, le service utilise maildir. 

Ou chaque user à son propre répertoire avec ses fichiers (pas très différent des autres). 

---
![Capture d'écran 2025-04-13 104602](https://github.com/user-attachments/assets/dd5fe9a0-f696-4b42-92b2-a79eb23bcdef)
![Capture d'écran 2025-04-13 104317](https://github.com/user-attachments/assets/8b5bc661-acfc-46a0-97bb-24e511cb5b45)
---


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions
---
![Capture d'écran 2025-04-13 110356](https://github.com/user-attachments/assets/6759bda6-9272-4d22-b253-df91fb8b725d)
---

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

Pour l'instant que ce soit pour l'envoie ou la réception le port utilisé pour l'échange avec le vps est le 465 (SMPTS donc du TLS implicite)
=> trame 863
=> pas de SMTP en clair avec un EHLO ou autre.

---
![Capture d'écran 2025-04-13 111559](https://github.com/user-attachments/assets/1a8bc057-26f5-4256-82af-dbbcef5f87ce)
---

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

==>
---
![Capture d'écran 2025-04-13 114534](https://github.com/user-attachments/assets/e5986075-aeb7-4722-8a8f-15016ae5387c)
---

**SPF Record Published** : ok si il y à un enregistrement SPF publié dans le dns du domain ("l2-9.ephce-ti.be. IN TXT "v=spf1 mx -all" dans notre fichier de zone).

**SPF Record Deprecated** : Vérifie si on utilise une version obsolète et plus supporter. Si ok = pas obsolète.

**SPF Multiple Records** : Vérifie si on a pas trop d'enregistrement SPF (idéal est d'en avoir que un, au dela ça créer des erreurs).

**SPF Containes characters after ALL** : Vérifie si "all" est bien le dernier élément de SPF ("l2-9.ephce-ti.be. IN TXT "v=spf1 mx -all" => c'est le cas).

**SPF Syntax Check** : Vérifie si la syntaxe est correct, oui elle l'est.

**SPF Included Lookups** : Limite a 10 et on respecte cette limite. 

**SPF Recursive Loop** : est-ce que il y à une boucle récursive avec l'inclusion ("include"). Mais on ne fait pas d'inclusion donc non

**SPF Duplicate Include** : est-ce que il y à des inclusions en double, mais on a pas d'inclusion donc non => ok.

**SPF Type PTR Check** : Est-ce que il y a un mécanisme de type PTR, aucun c'est présent donc ok.

**SPF Void Lookups** : pas de recherche ni de réponses vide donc ok

**SPF MX Resource Records** : Enregistrements MX bien configuré => ok

**SPF Record Null Value** : Est-ce que les recherches dns renvoient des valeurs null, non => ok






les mail s'envoie bien mais sont toujours dans les spams.

---
![Capture d'écran 2025-04-13 114056](https://github.com/user-attachments/assets/a917f322-47f8-481c-a3eb-28b2c1cf306d)
---


### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

D'abord on se rend compte qu'on a de la chance car tout est déjà installer dans le container et on va pas devoir passer 4h a débuger tout. Ensuite on tape la commande : 
`docker exec -it mailserver setup config dkim` qui va créer les clées dans le container mais on peux y acceder depuis le vps via les volumes créer au tout début. 

=> 

--- 
![Capture d'écran 2025-04-13 140811](https://github.com/user-attachments/assets/75df46f0-733d-4848-8c62-6ccb6826bc90)

---

On copie tout ce qui à dans le fichier et on le colle dans le fichier de zone dns sans oublier d'incrémenter le serial number (ce que je fait souvent).

voilà ca fonctionne : 
---
![Capture d'écran 2025-04-13 140512](https://github.com/user-attachments/assets/a33876cd-c3e4-4974-ae8a-0f8d747cfb2d)

---



=> voilà l'en-tête d'un mail que je viens d'envoyer, et on peut voir la section "DKIM-Signature:..."
---
![Screenshot from 2025-04-13 14-33-16](https://github.com/user-attachments/assets/552efccc-6e0f-418a-b173-53263369ccf1)
---

Test MXToolBox : 
- DKIM Record Published : L'enregistrement DKIM est bien publié dans le dns au bon emplacement (l2-9._domainkey.ephec-ti.be).
- DKIM Syntax Check : l'enregistrement est avec la bonne syntaxe/bon format.
-DKIM Public Key Check : regarde si une Clé publique valide est présente. Elle est obligatoire pour que les serveurs de réception sachent vérifier les signatures ajoutées aux mails.

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  
Après avoir été sur le site :   https://dmarcguide.globalcyberalliance.org/   et remplie les paramètre souhaiter le site donne l'enregistrement à mettre dans le fichier de zone.
 
![Capture d'écran 2025-04-13 144606](https://github.com/user-attachments/assets/12f61d43-a677-4067-9213-93feb53f01cc)

![Capture d'écran 2025-04-17 154219](https://github.com/user-attachments/assets/55f21374-6a81-4a87-9f5d-ca4b0c766c40)

Les résultats : 
- DMARC Record Pusblished : si le Record est bien dans le fichier de zone dns.
- DMARC Syntax Check : regarde si la syntaxe est ok
- DMARC External Validation : si les addresses de rapports sont valides et acceptent de recevoir les rapports.
- DMARC Multiple Records : Ne renvoie que un seul enregistrement, c'est ce qu'il faut.
- DMARC Policy Not Enabled : Une politique est bien en place : la quarantaine est bien enable. 

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect


Normalement on met toutes les variables comme ci-dessous : 
![Capture d'écran 2025-04-18 091010](https://github.com/user-attachments/assets/3fb66e1a-c7c5-45ed-98fd-9d0da15393dd)

---

Problème, lorsqu'on envoie depuis une addresse mail outlook, ca le refuse catégoriquement. Mais depuis une addresse google, ca passe comme une lettre à la poste.
---

![Capture d'écran 2025-04-18 091316](https://github.com/user-attachments/assets/6e2d96b0-a3b3-4e21-91b1-68ca04242204)
![Capture d'écran 2025-04-18 091411](https://github.com/user-attachments/assets/617157b9-f574-428b-82c5-75c8f4bff5a2)

---


# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  