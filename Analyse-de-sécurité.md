# Analyse de Sécurité des Services Docker, DNS, Web et Mail

---

## **Introduction**
Cette analyse de sécurité vise à évaluer les risques associés aux services déployés (Docker, DNS, Web, Mail) lors des TP3 à TP7, et à proposer des contre-mesures adaptées. Elle suit la méthodologie du cours, intégrant l’identification des biens, l’évaluation des risques, et la planification de la gestion des incidents.

---

## **1. Schéma Réseau**
![schéma-réseau](https://github.com/user-attachments/assets/7d70c855-2896-4f25-8a1a-9e9e030b65e9)

*Description* :  
Notre machine hôte qui est le VPS est à l'adresse ip publique 54.36.183.38.
Dans notre vps nous avons plusieurs containeurs docker qui gère chacun un service. Pour améliorer la sécurité de nos services, nous avons décidé de séparé les différents containeurs en plusieurs sous-réseau. Bien sûr si un containeurs dépend d'un autre il sera dans le même réseau.
Dans un premier temps, nous avons les containeurs DNS et MAIL qui sont dans le réseau "principal" : 172.20.0.0/16. 
Dans le réseau  172.24.0.0/16 nous avons le containeurs web et le backend (php) pour gérer les site web. Nous pouvons remarquer que dans chacun de ces deux réseau, il y à une connectivité vers l'extérieur. Les ports 53 (DNS), 143, 465, 587, 993 (Mail) pour le réseau 172.20.0.0/16. Et les ports 442 et 80 pour le réseau 172.24.0.0/16. 
A l'opposé de ça nous avons un réseau spécialement fait pour être isolé de l'extérieur, le réseau 172.22.0.0/16 qui contient la db et aussi le backend (php)

Pour ce qui est des ports non mappé nous avons le 3306 de la db et le port 80 du backend (php).
Pour ce qui est des ports fermé nous avons le 22 (ssh), 


---

## **2. Identification des Biens à Protéger**

Tout d'abord, le bien physique à protégé est le serveur OVH qui héberge notre vps (et à la limite notre pc avec les clés ssh pour y accèder mais c'est pas le plus important).

Ensuite, les biens numériques a protéger sont les données. Toutes les données des utilisateurs qui se trouvent dans la base de donnée, dans des fichiers, des logs. Ainsi que les contenus des boites mails, des fichiers et des logs de la partie mail. Ces données peuvent aller de mot de passe à des données personnelle comme l'adresse, les numéros de téléphone, etc.

En plus des biens numériques, nous avons aussi les différents services comme le DNS qui si il est en panne empêche d'accèder au autres services, le site web, le service mail. Des biens qui si ils tombent en pannes handicape le business.

Dernier bien à protéger est la réputation. La réputation d'une entreprise peut être très vite affecté par des pannes ou des mauvais service. La confiance du client est très importante.

---
## **3. Vulnérabilités et Menaces (Triade CIA)**
| Service   | CIA Aspect    | Vulnérabilités | Menaces | Atténuations (le cas échéant) |
|-----------|--------------|----------------|---------|-------------------------------|
| **VPS**   | **Confidentialité** | - Login root<br>- Mot de passe faible -Port SSH exposée| - Accès root<br>- Bruteforce SSH<br>- Cassage mot de passe<br>- Vol de données |-Changement du port actif pour le ssh <br>- Utilisation firewall/fail2ban |
|           | **Intégrité**       | - Comptes à haut privilèges<br>- Système non mis à jour<br> | - Modification fichiers config<br>- Manipulation données | - Implentation d'un compte a moindre privilege |
|           | **Disponibilité**    | - Perte des donner lors d'un crash <br>- SPOF<br>- Surconsommation ressources | - Crash système<br>- DDoS/DoS<br>- Suppression fichiers critiques | - Implementations de Backups <br> - Réplication (Docker Swarm)|
| **DNS**   | **Confidentialité** | - Requêtes non chiffrées<br>- Logs non protégés | - Interception trafic<br>- DNS tunneling<br>- Profilage | - DNS over TLS/HTTPS |
|           | **Intégrité**       | - Droits mal configurés<br>- Cache non protégé<br> | - Cache poisoning<br>- MITM<br>- DNS Spoofing | -Docker Swarm<br> - Implementation du DNSSEC |
|           | **Disponibilité**    | - Pas de limite de requêtest | - DDoS/DoS<br>- Flood récursif<br>- Crash | - Limitation du débit via iptable |
| **Web**   | **Confidentialité** | - Erreurs système exposées<br>- Variables DB exposées<br>- HTTP non chiffré | - Fuite infos sensibles<br>- Interception données<br>- Accès DB non autorisé | - Isolation Docker<br>- Variables d'environnement<br>- Permissions minimales DB<br>- HTTPS forcé |
|           | **Intégrité**       | - XSS Stocké (printf non échappé)<br>- Pas de validation données | - Injection code<br>- Actions non autorisées<br>- Corruption fichiers | - Pas de formulaires modifiables<br>- DB en lecture seule<br>- Conteneurisation |
|           | **Disponibilité**    | - Architecture monolithique<br>- Pas de rate limiting<br>- Certificats manuels<br>- Dépendance DB unique | - DDoS<br>- Expiration certificats<br>- Panne DB | - Volumes Docker<br>- Isolation processus<br>- Supervision manuelle |
| **Mail**  | **Confidentialité** | - Message en claire <br>- Authentification en clair<br>- Mails stockés en clair<br>- Logs non chiffrés | - Interception emails/identifiants<br>- Fuite mails<br>- Usurpation | - Chiffrement avec TLS|
|           | **Intégrité**       | - Accès root<br> - Spam | - Modification mails<br>- Phishing| - Implementation d'un antispam <br> - Utilisateur a moindre permision |
|           | **Disponibilité**    | - perte de donnés <br>- Pas de limite utilisateurs/IP<br>- Gestion ressources absente | - DoS<br>- Spam massif<br>- Saturation mémoire<br>- Blacklisting | -  Quotas IP <br> - Monitoring des files d’attente (Exim/ Postfix)<br> - Limitation des connexions SMTP pour éviter le DoS.|
---

## **4. Analyse des Risques**  

Pour garantir la sécurité selon la triade CIA (Confidentialité, Intégrité, Disponibilité) pour chaque service, nous avons analysé les risques en fonction de leur impact et de leur probabilité.

Dans cette analyse, nous avons réparti les risques en quatre catégories : une pour le service web, une autre pour le service DNS, une pour le mail et la dernière pour tout ce qui concerne le VPS. Il est donc possible qu’un risque appartienne à plusieurs catégories, mais nous avons estimé que cette organisation rendait l’analyse plus claire.

| **Service**  | **Menace**                          | **Impact**       | **Probabilité**   | **Risque**        | **Contre-Mesures**                          |
|--------------|-------------------------------------|------------------|-------------------|-------------------|---------------------------------------------|
| **Web**      | Injection SQL                       | Très élevé       | Élevée            | Très élevé        | Requêtes paramétrées                        |
|              | XSS (Cross-Site Scripting)          | Très élevé       | faible            | Très élevé        | Nettoyage des entrées utilisateur           |
|              | Exposition de données sensibles     | Très élevé       | Élevée            | Très élevé        | HTTPS, éviter données en clair (`.env`, git)|
|              | Expiration certificats              | Élevé            |  Élevé            | Élevé             | Supervision manuelle 
| **DNS**      | Cache Poisoning                     | Élevé            | Moyenne           | Élevé             | Activation de DNSSEC                        |
|              | Interception DNS (MITM)             | Élevé            | Moyenne           | Élevé             | DNS Spoofing
|              | DNS tunneling                       | Élevé            | Moyenne           | Élevé             | DNS over TLS (DoT)    
| **Mail**     | Spoofing d'emails                   | Élevé            | Moyenne           | Élevé             | SPF/DKIM/DMARC                              |
|              | Sniffing d'emails                   | Moyen            | Moyenne           | Moyen             | TLS/STARTTLS                                |
|              | Spams                               | Élevé            | Très élevée       | Moyen             | Filtre anti-spam (SpamAssassin)             |
| **VPS**      | Crash de service (SPOF)             | Très élevé       | Élevée            | Élevé             | Réplication (Docker Swarm), Implementation de backup|
|              | DDoS                                | Élevé            | Moyenne           | Élevé             | Limitation de débit (iptables)              |
|              | Bruteforce SSH                      | Élevé            | Moyenne           | Élevé             | Fail2ban, changement de port SSH            |
|              | Attaque utilisant l'accès root      | Très élevé       | Moyenne           | Élevé             |  Utilisateur a moindre permision   

---

### **Légende** :
- **Impact** :  
  - **Très élevé** : Compromission majeure (données, réputation, financier).  
  - **Élevé** : Perturbation significative.  
  - **Moyen** : Impact limité ou contrôlable.  
- **Probabilité** :  
  - **Très élevée** : Menace courante et facile à exploiter.  
  - **Élevée** : Menace probable avec des vecteurs connus.  
  - **Moyenne** : Menace possible mais nécessite des conditions spécifiques.  
- **Risque** : Évaluation globale (Impact × Probabilité).  



---

## **5. Contre-Mesures**
Après avoir énuméré les risques, il est temps de trouver et d'appliquer des contre-mesures.
Comme pour le point précédent, nous avons séparé chaque contre-mesure en quatre catégories, chaque catégorie étant la même que dans le point précédent.

Pour le service web, l'utilisation de HTTPS avec Let's Encrypt au lieu d'HTTP. Nous avons aussi mis en place un utilisateur à moindres privilèges pour la lecture et la modification des données de la DB afin d'éviter les suppressions ou modifications sans autorisation.
Echappement des entrées utilisateurs (il y en à pas) contre le XSS, requêtes paramètré contre les injections SQL. Headers CSP.

Pour le service DNS, nous avons activé DNSSEC et limité le transfert de zone et les requêtes récursive. Bien sûr, nous avons mis en place DNS over TLS/HTTPS pour crypter les paquets DNS. En plus de tout cela, un DNS secondaire est mis en place pour éviter un SPOF.

Pour le service mail, nous avons configuré SpamAssassin pour le spam, utilisé TLS pour crypter les paquets mail, configuré SPF/DKIM/DMARC, et enfin limité les tentatives de connexion avec Fail2ban.

Et enfin, pour le VPS, nous avons mis en place la modification du port de connexion SSH (avec la fermeture du port 22 par défaut), la désactivation du root login et du password login ainsi que toute connexion avec un mot de passe, la mise en place d’un firewall iptables qui n’autorise que certains ports spécifiques, l’utilisation de Fail2ban, la désactivation de comptes à hauts privilèges, et bien sûr les mises à jour régulières.

En plus de toutes ces contre-mesures "spécifiques", nous avons aussi implémenté des mesures assez générales comme la sécurisation des logs, l’implémentation de sauvegardes régulières, l’évitement des SPOF avec Docker Swarm, et la création de comptes à faibles privilèges.


### Validations:
**DNSSEC**

![image](https://github.com/user-attachments/assets/3c140b60-c2c8-4e28-a7d3-3e79edb28313)

**HTTPS**

![image](https://github.com/user-attachments/assets/ee522ac4-ab46-4ac3-8c24-34447576cf9f)

**mail TLS**

![image](https://github.com/user-attachments/assets/876d657e-b081-4013-8ae3-f70bb6ead936)

**DKIM**

![433132482-552efccc-6e0f-418a-b173-53263369ccf1](https://github.com/user-attachments/assets/d878e3f7-baa6-428d-860b-fb2e0f6d901f)

**Anti-Spam**

![433122109-a917f322-47f8-481c-a3eb-28b2c1cf306d](https://github.com/user-attachments/assets/cee07fa4-d4d2-4fa9-a1c5-c69f124ea33a)

**VPS**

![image](https://github.com/user-attachments/assets/f6067961-fe4c-4e9a-9e9c-6f5fd4ecb3e6)



Après réflexion, les photo vont prendre beaucoup trop de place dans la page et donc nous invitons le ou les professeurs à regarder nos wiki qui contiennent plein de photo de nos services sécurisé.

https://github.com/Theo-Cahuzac/Admin-System2/wiki/TP03-%E2%80%90-S%C3%A9curisation-des-VPS

https://github.com/Theo-Cahuzac/Admin-System2/wiki/TP04-%E2%80%90-DNS-public

https://github.com/Theo-Cahuzac/Admin-System2/wiki/TP06-%E2%80%90-S%C3%A9curisation-du-service-web-public

https://github.com/Theo-Cahuzac/Admin-System2/wiki/TP07-:-S%C3%A9curisation-du-service-mail

## **6. Risques Résiduels et Gestion des Incidents**  

### **Risques Résiduels** : 

Même avec toutes les mesures en place, il subsiste un risque résiduel de vulnérabilités de type « zero-day » affectant Nginx, mariadb et le reste de nos services : jusqu'à ce qu'un correctif officiel soit publié, un attaquant pourrait exploiter une faille précédemment inconnue pour contourner nos protections et compromettre la disponibilité ou l'intégrité de nos services web et de messagerie. Nous devons donc garder un œil constant sur les bulletins de sécurité et a preparer des plans RTO et RPO.

### **Plan de Reprise (RTO/RPO)** : 
 
#### **RTO** (2 h)

Pour garantir un redémarrage en moins de deux heures, on a automatiser le déploiement via la commande docker compose up et des fichiers docker compose, ce qui permet de redémarrer rapidement tous les services. De plus, la priorisation des sauvegardes cryptées assure la confidentialité et l'intégrité des données critiques dès la première minute du redéploiement. Cependant, le temps de redémarrage du VPS peut varier en fonction du fournisseur (OVH).

#### **RPO** : (24h) 

Pour garantir un RPO de 24 heures, nous effectuerons des sauvegardes cryptées de la base de données. Les sauvegardes de la base de données mariadb sont déjà stockées pendant 30 jours de facon cryptée. Nous mettrons en place un service de monitoring pour savoir si nous avons été attaqués. En cas d'attaque, nous analyserons les logs afin d'identifier la source et la méthode de celle-ci. Une fois l'attaque analysée,  appliquer des correctifs ou durcir la configuration pour nous défendre contre celle-ci, puis nous redémarrerons les services conformément au plan RTO.

---

## **7. Annexe I.A.** 
Nous avons demandé à l'ia de nous donner quelques exemples de risques auxquels un site pourrait être confronté et nous avons comparé ces risques aux vulnérabilités potentielles de notre site ainsi qu'à la protection offerte par notre configuration de sécurité actuelle.

![Deepseek](https://github.com/user-attachments/assets/9f9d998f-b689-4977-b683-12bcec6cc4b0)

SQL Injection (SQLi) – Attackers inject malicious SQL queries to manipulate the database.

* Notre site n'utilise pas la base de données pour stocker des informations créées par l'utilisateur, nous ne faisons que récupérer des informations prédéfinies.
On utilise aussi un utilisateur a permission minimales pour empecher ceci.

Cross-Site Scripting (XSS) – Malicious scripts are injected into web pages viewed by users.

* Cela peut s'appliquer à notre code php si un pirate obtient un accès non autorisé à notre base de données. Ce risque est plus fort si l'injection sql est possible.

Cross-Site Request Forgery (CSRF) – Unauthorized commands are sent from a trusted user.

* Comme pour l'injection sql, notre site n'utilise pas la base de données pour stocker des informations créées par l'utilisateur, nous ne sommes donc pas vulnérables.

Broken Authentication – Weak login systems allowing brute force or session hijacking.

* Notre code ne gère pas du tout l'authentification, il n'y a donc pas de risque.

Sensitive Data Exposure – Poor encryption leading to leaked passwords or personal data.

* Ce risque est bon car il s'agit d'une menace très réelle. Heureusement, nous utilisons https pour nous en protéger.

Nous avons fait de même pour certain risque et vunerabilités, mais par souci de concision, nous n'énumérerons pas toutes les analyses dans l'annexe.

De plus j'ai demandé à chatgpt de corriger seulement les fautes d'orthographes et de grammaire. Voici le lien de la conversation : https://chatgpt.com/share/6827669f-a7e0-800a-b90e-182dcadd798f
 