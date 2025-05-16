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
|           | **Disponibilité**    | - Perte des donner lors d'un crash- Pas de monitoring<br>- SPOF<br>- Surconsommation ressources | - Crash système<br>- DDoS/DoS<br>- Suppression fichiers critiques | - Implementations de Backups |
| **DNS**   | **Confidentialité** | - Requêtes non chiffrées<br>- Logs non protégés | - Interception trafic<br>- DNS tunneling<br>- Profilage | - DNS over TLS/HTTPS |
|           | **Intégrité**       | - Droits mal configurés<br>- Pas de DNSSEC<br>- Cache non protégé<br>- Mises à jour DNS non restreintes | - Cache poisoning<br>- MITM<br>- DNS Spoofing | -Docker Swarm |
|           | **Disponibilité**    | - Pas de limite de requêtest | - DDoS/DoS<br>- Flood récursif<br>- Crash | - Limitation du débit via iptable |
| **Web**   | **Confidentialité** | - Erreurs système exposées<br>- Variables DB exposées<br>- HTTP non chiffré | - Fuite infos sensibles<br>- Interception données<br>- Accès DB non autorisé | - Isolation Docker<br>- Variables d'environnement<br>- Permissions minimales DB<br>- HTTPS forcé |
|           | **Intégrité**       | - XSS Stocké (printf non échappé)<br>- Pas de validation données | - Injection code<br>- Actions non autorisées<br>- Corruption fichiers | - Pas de formulaires modifiables<br>- DB en lecture seule<br>- Conteneurisation |
|           | **Disponibilité**    | - Architecture monolithique<br>- Pas de rate limiting<br>- Certificats manuels<br>- Dépendance DB unique | - DDoS<br>- Expiration certificats<br>- Panne DB | - Volumes Docker<br>- Isolation processus<br>- Supervision manuelle |
| **Mail**  | **Confidentialité** | - Message en claire <br>- Authentification en clair<br>- Mails stockés en clair<br>- Logs non chiffrés | - Interception emails/identifiants<br>- Fuite mails<br>- Usurpation | Chiffrement avec TLs|
|           | **Intégrité**       | - Accès root<br> - Spam | - Modification mails<br>- Phishing| - Implementation d'un antispam |
|           | **Disponibilité**    | - perte de donnés <br>- Pas de limite utilisateurs/IP<br>- Gestion ressources absente | - DoS<br>- Spam massif<br>- Saturation mémoire<br>- Blacklisting | -  Quotas IP <br> - Monitoring des files d’attente (Exim/ Postfix)<br> - Limitation des connexions SMTP pour éviter le DoS.|
---

## **4. Analyse des Risques**  
Pour garantir la sécurité selon la triade CIA (Confidentialité, Intégrité, Disponibilité) pour chaque service, nous avons analysé les risques en fonction leur impacts et leur probabilité.

Dans cette analyse, nous avons réparti les risques en quatres catégories: Une pour le service web, une autre pour le service DNS, une pour mail et la dernière pour tout ce qui concerne le VPS. Il est donc possible qu'un risque appartienne à plusieurs catégories mais nous avons estimé que cette organisation rendait l'analyse plus claire.

En premier nous avons les menaces lié au service web. En effet, la partie web est très vulnérable dès le moment où elle est mise en ligne : attaque XSS (cross site scripting), injection SQL, exposition de données sensible en clair (mdp et identifiant directement dans le code, mdp et id dans l'en-tête http).
Leurs probabilité est élevée, l'impact est très élevé et le risque est aussi très élevé. Les contre mesures sont relativement simple : la plus basique contre les injections SQL est d'implémenter des requêtes paramétrées. Pour le XSS c'est aussi très simple, nettoyer systématiquement les entrées utilisateurs.
Et enfin, l'exposition des données en clair peut être empêcher en évitant de mettre en clair des données sensibles dans du code ou de commit avec git par exemple des fichier .env contenant des variables importantes. Quant au http la solution est simple, utiliser HTTPS.

Pour la suite nous avons tout ce qui concerne le DNS donc le cache poisoning et l'interception DNS (MITM). Leurs risques est élevée, ma probabilité est Moyenne et l'impact est élevée aussi car le cache poisoning peut mener à du vol d'information confidentielle d'un ou plusieurs utilisateurs.
Pour se protéger du cache poisoning : Activer DNSSEC. Quand à l'interception DNS il faut activer DNS over TLS pour chiffrer tout ce qui est envoyé.

Ensuite nous avons le service mail qui contient aussi son lot de menace, à commencé par le sniffing d'emails qui consiste à intercepter, capturer et lire les paquets mail. Ensuite il y à le spoofing d'email ou les données sont ont été modifié par un attaquant lors de la transmission. Enfin, les courrier indésirable que tout le monde connait. Le spoofing d'email à un risque élevée pour une probabilité moyenne mais un impact élevé. le sniffing à un risque moyen, un impact moyen et une probabilité moyenne. Les spams ont un risque moyen, impact élevé et probabilité très élevé.
Pour se protéger de tout ça : mise en place de SPF/DKIM/DMARC pour le spoofing, pour le sniffing : utiliser le chiffrement TLS/STARTTLS et enfin pour les spam : filtre anti-spam spamAssassin.

Nous voilà dans la dernière catégorie, celle du VPS.
Les trois menaces majeurs sont : Le crash de service (SPOF) avec un risque élevé, un impact très élevé et une probabilité élevé.
Le DDOS du VPS qui lui est moins probable (probabilité moyenne), à un impact élevé et un risque élevé.
Le Bruteforce ssh pour accèder au vps : probabilité moyenne, risque élevé, impact, élevé.
La contre mesure pour le crash de service est d'avoir une réplication avec docker swarm; pour le ddos c'est la limitation du débit avec iptables. Et pour le Bruteforce ssh, déjà fermer le port 22 et mettre l'accès ssh sur un autre port mais c'est facilement trouvable avec nmap. Donc activer fail2ban.


---

## **5. Contre-Mesures**
Pour lutter contre ces risques, nous utilisons les contre-mesures suivantes.

### **VPS**
| N° | Contre-Mesure | N du risque assosié |
|----|---------------|---------------------|
| 1  | Modification du port de connexion SSH (différent du port par défaut) | 1 |
| 2  | Désactivation du root login et password login | 1 |
| 3  | Mise en place d'un firewall iptables (autorisation de ports spécifiques) | 1, 2 |
| 4  | Utilisation de fail2ban | 1 |
| 5  | Création de comptes à faibles privilèges | 1 |
| 6  | Sécurisation/désactivation des comptes à haut privilège | 1 |
| 7  | Mises à jour système régulières | 1 |
| 8  | Mise en place de logs pour le suivi des actions sensibles | 1 |
| 9 | Implémentation de sauvegardes | 9 |
| 10 | Éviter les SPOF (Docker Swarm pour les futurs services) | 2, 10 |


### **DNS**
| N° | Contre-Mesure | N du risque assosié |
|----|---------------|---------------------| 
| 1  | Activation de DNSSEC et limitation des transferts de zone | 8, 10|
| 2  | Utilisation de DNS over TLS/HTTPS | 9 |
| 3  | Restriction d'accès au port 53 via firewall | 8 |
| 4 | Déploiement d'un serveur DNS secondaire (anti-SPOF) | 10 |

### **Web**
| N° | Contre-Mesure | N du risque assosié |
|----|---------------|---------------------|
| 1  | HTTPS via Let's Encrypt + validation des inputs | 3, 5, 6|
| 2  | Utilisation de versions fixes des services dans les conteneurs | 3, 6|
| 3  | Configuration d'un utilisateur DB avec permissions minimales (lecture seule) | 5 |

### **Mail**
| N° | Contre-Mesure | N du risque assosié |
|----|---------------|---------------------|
| 1  | Configuration de SpamAssassin (anti-spam) | (ajouté analyse de risque)|
| 2  | Utilisation de TLS (mode implicite) | 6 |
| 3  | Limitation des tentatives de login avec fail2ban |(ajouté analyse de risque) |
| 4  | Configuration de SPF/DKIM/DMARC | 6 |
| 5  | Création d'un compte à faibles privilèges | (ajouté analyse de risque) |
| 6  | Activation des logs | 6 |
| 7  | Sauvegardes régulières | 10 |
### Validations:

**DKIM**

![433132482-552efccc-6e0f-418a-b173-53263369ccf1](https://github.com/user-attachments/assets/d878e3f7-baa6-428d-860b-fb2e0f6d901f)

**Anti-Spam**

![433122109-a917f322-47f8-481c-a3eb-28b2c1cf306d](https://github.com/user-attachments/assets/cee07fa4-d4d2-4fa9-a1c5-c69f124ea33a)


## **6. Risques Résiduels et Gestion des Incidents**  
- **Risques Résiduels** : Zero-days sur Nginx/Postfix.  
- **Plan de Reprise (RTO/RPO)** :  
### **RTO** (2 h)
Pour garantir un redémarrage en moins de deux heures, on a automatiser le déploiement via la commande docker compose up, ce qui permet de redémarrer rapidement tous les services. De plus, la priorisation des sauvegardes cryptées assure la confidentialité et l'intégrité des données critiques dès la première minute du redéploiement. Cependant, le temps de redémarrage du VPS peut varier en fonction du fournisseur (OVH).   - **RPO** : 24h (sauvegardes quotidiennes chiffrées).  
### **RPO** : (24h) 
- (sauvegardes quotidiennes chiffrées).
- **Détection** : Monitoring avec Prometheus/Grafana.  
- **Réaction** : Playbook d’incident (isolement du conteneur compromis).  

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