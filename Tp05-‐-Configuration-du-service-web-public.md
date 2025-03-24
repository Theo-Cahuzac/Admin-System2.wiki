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
- le Virtual Hosting
- la configuration des logs. 

---
### Fichier /etc/nginx/nginx.conf. Avec le virtual hosting et la config pour les logs 

![Capture d'écran 2025-03-24 170901](https://github.com/user-attachments/assets/24bfc31d-7efa-43db-83bc-f4349d7c73d1)


---


Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   
Les deux sites sont accessibles et dans le même container grâce au virtual hosting.

Les logs sont bien configuré pour voir toutes les infos nécessaires au logs.

---

![Capture d'écran 2025-03-24 145347](https://github.com/user-attachments/assets/79fb818d-4cc1-4d47-9291-ac5a1eabc127)
![Capture d'écran 2025-03-24 145354](https://github.com/user-attachments/assets/8b644a3a-84c9-4239-9173-a31e1a79d172)
![Capture d'écran 2025-03-24 170654](https://github.com/user-attachments/assets/68565bc5-71a1-4b1d-912d-3b5e77954973)
---




# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  





