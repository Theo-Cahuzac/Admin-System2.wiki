# TP5 : Configuration du service web public

## Mise en place de l'environnement de travail

### Infrastructure
- **Container1** (`web1.domain.tld` - IP Publique: `X.X.X.X`): 
  - Héberge le service web principal (Nginx)
  - Conteneurs Docker pour les applications
  - Reverse Proxy pour les services internes
- **Container2** (`db1.domain.tld` - IP Privée: `Y.Y.Y.Y`): 
  - Base de données MySQL/PostgreSQL
  - Accès restreint au réseau interne

### Organisation des fichiers de configuration
- **Sur GitHub**:
  - Répertoire `infra/web` contenant :
    - Fichiers de configuration Nginx (`*.conf`)
    - Scripts de déploiement (`deploy.sh`)
    - Fichiers Docker Compose
  - Structure :
    ```
    web/
    ├── nginx/
    │   ├── sites-available/
    │   └── sites-enabled/
    ├── docker/
    │   └── compose.yml
    └── scripts/
    ```
- **Sur le VPS**:
  - Configuration Nginx dans `/etc/nginx/`
  - Déploiement des sites web dans `/var/www/`
  - Utilisation de liens symboliques pour activer les sites :
    ```bash
    ln -s /etc/nginx/sites-available/mon-site /etc/nginx/sites-enabled/
    ```

---

## 1. Configuration de base d'un serveur web

### Configuration du premier site
Fichier `/etc/nginx/nginx.conf

---

![Capture d'écran 2025-03-24 150329](https://github.com/user-attachments/assets/3e9dbbf8-785f-49e3-b9e2-858acbfdb709)

---


- le Virtual Hosting

---
![Capture d'écran 2025-03-24 150334](https://github.com/user-attachments/assets/3a087c30-8c9a-4e20-8cd9-5406d1b27dab)

---

- la configuration des logs. 

---


Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   

---

![Capture d'écran 2025-03-24 145347](https://github.com/user-attachments/assets/79fb818d-4cc1-4d47-9291-ac5a1eabc127)
![Capture d'écran 2025-03-24 145354](https://github.com/user-attachments/assets/8b644a3a-84c9-4239-9173-a31e1a79d172)

---


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  





