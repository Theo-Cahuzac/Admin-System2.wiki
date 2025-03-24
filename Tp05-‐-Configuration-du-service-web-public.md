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
Fichier `/etc/nginx/sites-available/mon-site.conf` :
```nginx
server {
    listen 80;
    server_name web1.domain.tld;

    root /var/www/mon-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/mon-site-access.log;
    error_log /var/log/nginx/mon-site-error.log;
}
'''
```


- le Virtual Hosting
- la configuration des logs. 

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  





