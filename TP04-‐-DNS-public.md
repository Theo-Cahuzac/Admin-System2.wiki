# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Théo Cahuzac Thomas Girboux
Date de réalisation : 03-03-2025

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  
  
![Capture d'écran 2025-03-04 114135](https://github.com/user-attachments/assets/aee3ea92-7158-4d65-9297-560cf06fc531)

**Votre repository Github et son Wiki**
```
Quelle structure allez-vous donner au repository et au wiki ?  
dns-project/
├── README.md
├── config/
│   ├── named.conf
│   └── zones/
├── docker/
│   └── Dockerfile
└── wiki/                   # Documentation détaillée
```
**Méthode de configuration**

Phase de test : Utilisez des bind mounts Docker pour mapper les fichiers de configuration et de zone.

Phase de production : Intégrez les configurations validées dans une image Docker personnalisée, tout en montant le fichier de zone via un bind mount pour les mises à jour futures.


Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 
`l2-7.ephec-ti.be`

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

- Il fonctionne bien mais c'est comme n'importe quel dns donc un peu inutile pour l'instant.

### 1.2.2. Configuration du mode autoritaire 

docker exec -it bin/sh
apk update
apk add nano

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

"allow-query-cache { none; };" => empêche la mise en cache
"recursion no;" => empêche la récursion

"allow-query { any; };" => accepte les requêtes de n'importe ou

"zone "l2-9.ephec-ti.be." {
  type master;"  => donne la zone et son type : master

- Pourquoi interdit-on la récursion ? 

Car le job de notre serveur dns est de répondre aux requêtes sur les noms de domaines qu'il gère et qu'il connait. Récursif veut dire que le serveur ira chercher lui-même la réponse en allant interroger d'autres serveur dns et ça c'est le job du résolveur.

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?

Non, le dns ne va servir que à rediriger les personnes vers le site web. Donc je doute que un dns inverse soit utile.


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

---

l2-9.zone : 
![Capture d'écran 2025-03-04 114326](https://github.com/user-attachments/assets/a5508198-6c1b-47d8-82fc-aebfd6dc879f)

---

named.conf : 
![Capture d'écran 2025-03-04 114351](https://github.com/user-attachments/assets/de3d0a3f-8478-483d-9aa6-25b6c776df76)


---


Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

named-checkconf et named-checkzone

dig @localhost www.google.com => REFUSED

dig @localhost www.l2-9.ephec-ti.be => NOERROR


- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

dig @localhost www.l2-9.ephec-ti.be => NOERROR
dig @localhost www.google.com => REFUSED

=> ça veut dire que le serveur dns est bien configurer, il accepte et répond aux requêtes concernant sa zone (l2-9.ephec-ti.be) et refuse les requêtes concernant d'autres zone que la sienne. Comme avec www.google.com.

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

---

On est dans le named.conf à ce moment là : ![Capture d'écran 2025-03-24 090503](https://github.com/user-attachments/assets/08bd7c11-4ffa-460a-b5bd-03caaf9592af)

On est dans le container à ce moment là : ![Capture d'écran 2025-03-24 090652](https://github.com/user-attachments/assets/2a475ca5-e2a3-4265-a496-6b06e1b58b91)

On est dans le named.log à ce moment là : ![Capture d'écran 2025-03-24 090712](https://github.com/user-attachments/assets/5cb0d216-3035-480c-9150-cb577d098d66)

---

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

--- 

![Capture d'écran 2025-03-23 122035](https://github.com/user-attachments/assets/7239d85e-85d0-4c1c-8e1d-5aa18a1b9ad5)

---

- Comment avez-vous validé votre image ? 

Pas encore vraiment valider car je n'ai pas mis avec quel utilisateur le bind va se lancer et donc c'est apparament une mauvaise pratique car par défaut il se lancera dans le container avec le root. Mais quand j'essaie de modifier ça avec la commande (et ses variantes) : "CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]" Ca ne fonctionne plus.
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

l2-9    IN    NS    ns.l2-9.ephec-ti.be. 

ns.l2-9 IN    A     54.36.183.38

- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

---


![Capture d'écran 2025-03-27 152353](https://github.com/user-attachments/assets/b3815eba-7055-40a8-8105-ebf5c3a39ee6)
![Capture d'écran 2025-03-27 152422](https://github.com/user-attachments/assets/2cf882fd-4497-4bd0-b0c7-22a4926425a7)

---
## Problèmes inconnus : 
--- 
![Capture d'écran 2025-04-04 091535](https://github.com/user-attachments/assets/104e6568-7ffa-4ea0-a066-1a754514520d)
![Capture d'écran 2025-04-04 091555](https://github.com/user-attachments/assets/7e61838f-ae43-41ab-b1ea-336abca37b9f)
---




- Expliquez avec vos mots ce que signifie chaque test
Système: si le serveur dns fonctionne
Basique:
Adresse:
Connectivité:
Cohérence:
DNSSEC: sert à vérifier le système de signatures numériques (mis en place et fonctionnelle).
Délégation: 
Serveur de nom:
Syntaxe:
Zone:

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 
DNSSEC : Ajout d'enregistrement NSEC



## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées

---

Ajout de "inline-signing yes;" et "dnssec-policy default" : 

![Capture d'écran 2025-03-24 091801](https://github.com/user-attachments/assets/93759b07-43dc-4282-acf0-c048af1b58f5)

---

- Après redémarrage de votre serveur, quels changements observez-vous? 
Plusieurs nouveaux fichiers est apparue. Dont l2-9.zone.signed qui contient les signatures pour mon fichier de zone.

--- 
Normalement dans les flag on devrait voir apparaitre le flag "ad" qui indique que le résolver confirme que les informations sont authentique.

![Capture d'écran 2025-03-24 092222](https://github.com/user-attachments/assets/69b3d48f-c1f9-4cc8-9e63-21c84302dc20)

---

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS

Aller dans le dossier ou il y a la ksk, avec dnssec-dsfromkey j'ajoute en option le nom de ma clé : 
- Reproduisez ici votre record DS. 
--- 
![Capture d'écran 2025-03-29 095935](https://github.com/user-attachments/assets/157abd05-b8bc-4c78-a4f2-9330a745c416)
--- 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

---
![Capture d'écran 2025-03-29 134001](https://github.com/user-attachments/assets/1b7febc9-5697-4a1a-893a-85bb56874322)
![Capture d'écran 2025-03-29 175209](https://github.com/user-attachments/assets/30638537-ceb0-45e2-92f2-7ef7a35d2336)
![Capture d'écran 2025-03-29 175252](https://github.com/user-attachments/assets/60804bfd-0ef4-4c64-997b-200c3ba0124a)
![Capture d'écran 2025-03-29 180255](https://github.com/user-attachments/assets/8f4bcacf-2723-4143-b3d2-888e8d9bf0d2)
---

J'ai eu beau faire tout ce que je pouvais, je n'ai pas réussi a avoir la zsk. Dans le cours il est mis d'utiliser inline-signing pour laisser bind gèrer les clés et avec cette config je n'avais que la clé zsk qui apparaissait et dans les dossier et avec la commande ci-dessus. 

Après j'ai créer les deux clées moi-même mais même problème : 
---
![Capture d'écran 2025-03-28 101111](https://github.com/user-attachments/assets/b5907d64-e214-4706-828e-a78dff7a1735)
![Capture d'écran 2025-03-28 101618](https://github.com/user-attachments/assets/8b9b1666-501b-4955-a91a-cb1628599f4b)
---

## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

### dnssec-validation : 
- dnssec-validation yes;  => active obligatoirement la validation DNSSEC
- dnssec-validation no;   => la désactive, le serveur ne vérifiera pas les signatures
- dnssec-validation auto;  => par défaut, vérifie si il peux

### allow-dnssec-fallback : 
- allow-dnssec-fallback yes;  => permet au résolveur de continuer a résoudre des requêtes même si la validation échoue
- allow-dnssec-fallback no; => l'inverse

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  
