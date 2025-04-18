# Bug Report: Fichiers PHP affichés en texte brut sur HTTPS

Descriptif du Bug: Les fichiers PHP ne sont pas exécutés et retourne brut.

Résultat attendu: Les fichiers PHP doivent être exécutés et retourner du HTML généré.

Résultat obtenu: Les requêtes https renvoient des réponses brutes et ne sont pas exécutées.

![Screenshot 2025-04-13 142048](https://github.com/user-attachments/assets/3c240d4d-7bc7-436d-89ab-6c62837f8902)

## Étapes de Reproduction

Accéder à https://www.l2-9.ephec-ti.be/products.php
=> Vu que le problème est reglé, voici un screenshot qui simule çe à quoi ça ressemblais : 

---
![Capture d'écran 2025-04-18 112557](https://github.com/user-attachments/assets/fbfa4aba-3a26-48f9-bdfe-2dd06db14355)
--- 

Observer l'affichage du code PHP au lieu du contenu généré.

# Analyse du Problème
## Infrastructue:
```
Web
├── certificate
│   ├── nginx-selfsigned.crt
│   ├── nginx-selfsigned.csr
│   └── nginx-selfsigned.key
├── db
│   └── woodytoys.sql
├── docker-compose.yml
├── html
│   ├── blog
│   │   └── index.html
│   └── www
│       ├── index.html
│       └── products.php
├── my-resolve.cnf
├── nginx
│   ├── Dockerfile
│   ├── nginx.conf
│   └── nginx.conf.save
└── php
    └── Dockerfile
```
Config nginx:

```
events{}

http{

log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
'"$request" $body_bytes_sent';

access_log /dev/stdout log_per_virtualhost;

ssl_certificate /etc/letsencrypt/live/l2-9.ephec-ti.be/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/l2-9.ephec-ti.be/privkey.pem;

         server {
        listen 80;
        server_name www.vvandens.ephec-ti.be;
        index index.html;
        root /var/www/html/www/;
        location ~* \.php$ {
                fastcgi_pass php:9000;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                }
        }

        server {
            listen          80;
            server_name     blog.l2-9.ephec-ti.be;
            index           index.html;
            root            /var/www/html/blog/;
            return 301 https://$host$request_uri;
        }
        server {
        listen 443 ssl;
        server_name www.l1-3.ephec-ti.be;
        index index.html;
        root /var/www/html/www;
    }
}
```
**Logiciels utilisés**

* Debian GNU/Linux 12 (bookworm), Kernel Linux 6.1.0-31-cloud-amd64
* Docker v20.10.24+dfsg1, build 297e128
* Nginx (version stable)
* php:8.3-fpm

## Symptome
### Symptôme 1 - Logs PHP

docker logs nginx_container | grep "GET /products.php"

![Screenshot 2025-04-13 142048](https://github.com/user-attachments/assets/bf71ff55-2c39-45ce-93d4-f02cdde55059)

Ceci nous indique que:
* Nginx a acheminé avec succès la requête, mais ne confirme pas l'exécution de PHP.

### Symptôme 2 - PHP-FPM Connectivity

docker exec web curl -I http://php:9000

![Screenshot 2025-04-13 143713](https://github.com/user-attachments/assets/3ff57f4e-6e20-485d-b9d1-46ea7bdcf0cc)

Ceci nos indique que :

* Nginx peut atteindre PHP-FPM (puisque la connexion a été établie), mais...

* PHP-FPM a rejeté la requête parce qu'il attend le protocole FastCGI, et non le HTTP brut.

### Symptome 3 - Analyse du configuration nginx
Résultat attendu : Inclut le bloc location~* \.php$ sous le serveur HTTPS.

docker exec web nginx -T | grep "server_name www.l2-9.ephec-ti.be" -A 10

![Screenshot 2025-04-13 143100](https://github.com/user-attachments/assets/f94256eb-785d-4c0d-9a71-610f78ae67ad)

Ceci nos indique que : Dans la sortie de la configuration de Nginx, le bloc serveur HTTPS pour www.l2-9.ephec-ti.be ne contient pas le bloc location ~* \.php$

# Explication du Problème

### Cause Racine
Le bloc de configuration Nginx pour le port 443 manquait la section critique permettant de router les requêtes PHP vers le service PHP-FPM:

Configuration INCORRECTE avant correction
server {
    listen 443 ssl;
    server_name www.l1-3.ephec-ti.be;
    root /var/www/html/www;
    # Aucun traitement PHP!
}
### Conséquence
Sans cette configuration, Nginx traite les fichiers .php comme des fichiers statiques classiques et les renvoie directement au client sans exécution.

### Correction du Bug
Étapes de Correction
Ajouter la directive location pour PHP dans le bloc HTTPS:

```

server {
    listen 443 ssl;
    server_name www.l1-3.ephec-ti.be;
    root /var/www/html/www;
    
    location ~* \.php$ {
        fastcgi_pass php:9000;          # Communication avec PHP-FPM
        include fastcgi_params;         # Paramètres FastCGI standards
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}

```
# Validation

### Procédure

Accéder à https://www.l2-9.ephec-ti.be/products.php

Si l'on refait les mêmes commandes qui plus haut, nous pouvons voir des réponses différentes : 

---
![Capture d'écran 2025-04-13 163536](https://github.com/user-attachments/assets/3f70c205-96d6-4c36-aba2-2c0505dd8620)
![Capture d'écran 2025-04-13 163708](https://github.com/user-attachments/assets/d679a76a-50e0-46d5-bfee-aa70a7d518de)
---

=> 200 qui signifie que la requête GET vers le serveur à bien fonctionner

### Résultats

![Screenshot 2025-04-13 144538](https://github.com/user-attachments/assets/a441f171-b6ad-4db6-b29e-f25e35a61a17)

Nous constatons que le site parvient à accéder à la base de données et que l'erreur est résolue.
