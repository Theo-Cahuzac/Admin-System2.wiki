# Analyse de Sécurité des Services Docker, DNS, Web et Mail

---

## **Introduction**
Cette analyse de sécurité vise à évaluer les risques associés aux services déployés (Docker, DNS, Web, Mail) lors des TP3 à TP7, et à proposer des contre-mesures adaptées. Elle suit la méthodologie du cours, intégrant l’identification des biens, l’évaluation des risques, et la planification de la gestion des incidents.

---

## **1. Schéma Réseau**
![IMG_0056](https://github.com/user-attachments/assets/d9074c3d-d915-419a-a660-c8b23c5cc3ff)
*Description* :  
- **Hôte Docker (VPS)** : Adresse IP publique `X.X.X.X`, OS Ubuntu 22.04.  
  - **Conteneurs** :  
    - **DNS (Bind9)** : IP `172.17.0.2`, port 53 (TCP/UDP).  
    - **Web (Nginx)** : IP `172.17.0.3`, ports 80/443.  
    - **Mail (Postfix/Dovecot)** : IP `172.17.0.4`, ports 25 (SMTP), 587 (Submission), 993 (IMAPS).  
- **Réseau** : Bridge Docker (`172.17.0.0/24`), accès public via VPS.  

---

## **2. Identification des Biens à Protéger**
| **Catégorie**       | **Biens**                          | **Description**                                  |  
|----------------------|-------------------------------------|--------------------------------------------------|  
| **Physiques**        | Serveur VPS                        | Héberge les conteneurs Docker.                   |  
| **Logiques**         | Données utilisateurs (Web)    | Bases de données, fichiers.              |  
| **Logiques**         | Données utilisateurs (mail)    | Les contenu des boites mails.              |  
| **Services**         | DNS, Web, Mail                     | Disponibilité des services critiques.            |  
| **Immatériels**      | Réputation de l’entreprise         | Confiance clients en cas de fuite de données.    |  

---
## **3. Vulnérabilités et Menaces (Triade CIA)**
| Service   | CIA Aspect    | Vulnérabilités | Menaces | Atténuations (le cas échéant) |
|-----------|--------------|----------------|---------|-------------------------------|
| **VPS**   | **Confidentialité** | - Login root<br>- Mot de passe faible<br>- Port SSH 22 ouvert<br>- Ports inactifs<br>- Pas de firewall/fail2ban | - Accès root<br>- Bruteforce SSH<br>- Cassage mot de passe<br>- Vol de données | - |
|           | **Intégrité**       | - Comptes à haut privilèges<br>- Pas de backup/logs<br>- Système non mis à jour<br>- Droits mal configurés | - Modification fichiers config<br>- Manipulation données | - |
|           | **Disponibilité**    | - Pas de backup<br>- Pas de monitoring<br>- SPOF<br>- Surconsommation ressources | - Crash système<br>- DDoS/DoS<br>- Suppression fichiers critiques | - |
| **DNS**   | **Confidentialité** | - Requêtes non chiffrées<br>- Récursivité activée<br>- Logs non protégés | - Interception trafic<br>- DNS tunneling<br>- Profilage | - |
|           | **Intégrité**       | - Droits mal configurés<br>- Pas de DNSSEC<br>- Cache non protégé<br>- Mises à jour DNS non restreintes | - Cache poisoning<br>- MITM<br>- DNS Spoofing | - |
|           | **Disponibilité**    | - Pas de serveur secondaire<br>- Pas de monitoring<br>- Pas de limite de requêtes<br>- Service tourne en root | - DDoS/DoS<br>- Flood récursif<br>- Crash | - |
| **Web**   | **Confidentialité** | - Erreurs système exposées<br>- Variables DB exposées<br>- HTTP non chiffré | - Fuite infos sensibles<br>- Interception données<br>- Accès DB non autorisé | - Isolation Docker<br>- Variables d'environnement<br>- Permissions minimales DB<br>- HTTPS forcé |
|           | **Intégrité**       | - XSS Stocké (printf non échappé)<br>- Pas de validation données | - Injection code<br>- Actions non autorisées<br>- Corruption fichiers | - Pas de formulaires modifiables<br>- DB en lecture seule<br>- Conteneurisation |
|           | **Disponibilité**    | - Architecture monolithique<br>- Pas de rate limiting<br>- Certificats manuels<br>- Dépendance DB unique | - DDoS<br>- Expiration certificats<br>- Panne DB | - Volumes Docker<br>- Isolation processus<br>- Supervision manuelle |
| **Mail**  | **Confidentialité** | - Pas de TLS<br>- Authentification en clair<br>- Mails stockés en clair<br>- Logs non chiffrés | - Interception emails/identifiants<br>- Fuite mails<br>- Usurpation | - |
|           | **Intégrité**       | - Accès root<br>- Permissions mal configurées<br>- Pas de SPF/DKIM<br>- Pas de anti-spam | - Modification mails<br>- Phishing<br>- Spam | - |
|           | **Disponibilité**    | - Pas de backup<br>- Pas de monitoring<br>- Pas de limite utilisateurs/IP<br>- Gestion ressources absente | - DoS<br>- Spam massif<br>- Saturation mémoire<br>- Blacklisting | - |
---

## **4. Analyse des Risques**  
| #  | Menace                          | Probabilité | Impact | Risque | Contre-Mesures Prioritaires      |  
|----|----------------------------------|-------------|--------|--------|-----------------------------------|  
| 1  | Exploitation du VPS   | Élevée      | Fort   | Élevé  | Restreindre l’accès TCP avec TLS. |  
| 2  | DDoS sur le VPS                    | Moyenne     | Fort   | Élevé  | Limitation du débit via iptables.    |  
| 3  |  Exposition aux données(Web)             | Élevée      | Fort   | Élevé  |  Utiliser HTTPS      |  
| 4  |  Injection Sql (Web)             | Moyenne     | Minime| Élevé  |  Utiliser un utilisateur avec des permissions minimales |  
| 5  |  XSS(Web)             | Moyenne +     | Fort   | Élevé  |  Sécuriser notre code php et notre base de données |  
| 6  | Spoofing d’emails               | Moyenne     | Moyen  | Moyen  | Mise en place de SPF/DKIM/DMARC. |  

---

## **5. Contre-Mesures**  

Voici une série d'étapes que nous envisageons, classées selon les services que nous avons utilisés. 

### **VPS**  
Tout ce qui à été mis en place dans le TP04 : 
- Modification du port de connection ssh (différent du port par défaut).
- Utilisation de ssh pour se connecté.
- Désactiver le rootlogin et le passwordlogin
- Mise en place du firewall iptable (qui n'autorise que certain ports)
- Utilisation de fail2ban.
- Création de compte a moindre privilèges
- Mot de passe ou désactiver les comptes a haut privilèges
- Mettre à jours régulièrement le système
- Mettre en place des logs pour garder une trace d'action sensible
- Mise en place de backup
- Eviter les SPOF (on utilisera dockerSwarm pour les futur services)
- Système de monitoring 

### **DNS**  
- Activer DNSSEC et limiter les transferts de zone. 
- Utiliser DNS over TLS ou DNS over HTTPS
- Désactiver la récursivité
- restreindre l'accès au port 53 avec le firewall
- Restreindre les permissions d'écriture sur les fichiers de configuration (l2-9.zone et named.conf)
- utiliser un serveur DNS secondaire pour éviter le SPOF
- implémenter une limite de requête par ip
- mettre en place du monitoring
- Mettre en place la validation strictes des réponses DNS
- Mise à jour régulière de bind 

### **Web**  
- HTTPS via Let’s Encrypt, validation des inputs.  
- Utiliser des versions fixes des services dans notre configuration de conteneur.
- Configuration d'un utilisateur avec les permissions minimales pour notre base de données afin d'empêcher les modifications ou les accès non autorisés.

### **Mail**  
- Configurer SpamAssassin pour les spams
- Utilisation de TLS (implicite)  
- Limitation des tentatives de login (fail2ban)
- Configuration de SPF, DKIM et DMARC
- Création d'un compte a moindre privilège
- Activation les logs
- Faire des backup régulier
- Faire les mises à jours régulièrement
- Limitation du nombre de login par ip
- Limiter le nombre d'email envoyé par heure

---

## **6. Risques Résiduels et Gestion des Incidents**  
- **Risques Résiduels** : Zero-days sur Nginx/Postfix.  
- **Plan de Reprise (RTO/RPO)** :  
  - **RTO** : 2h (redémarrage depuis backup).  
  - **RPO** : 24h (sauvegardes quotidiennes chiffrées).  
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

Nous avons fait de même pour chaque risque donné, mais par souci de concision, nous n'énumérerons pas toutes les analyses dans l'annexe.