# Bug Report: Fichiers PHP affichés en texte brut sur HTTPS
Descriptif du Bug
Résultat attendu: Les fichiers PHP doivent être exécutés et retourner du HTML généré.

Résultat obtenu: 

![Screenshot 2025-04-13 142048](https://github.com/user-attachments/assets/3c240d4d-7bc7-436d-89ab-6c62837f8902)

Contexte: Problème sur le serveur Nginx avec le virtual host HTTPS (port 443).

Configurations:

Fichier Nginx: nginx.conf

Certificats Let's Encrypt utilisés

Étapes de Reproduction
Accéder à https://www.l2-9.ephec-ti.be/products.php

Observer l'affichage du code PHP au lieu du contenu généré.

# Analyse du Problème
## Symptôme 1 - Logs PHP
docker logs nginx_container | grep "GET /products.php"

![Screenshot 2025-04-13 142048](https://github.com/user-attachments/assets/668a6728-3101-4cff-9b2b-8a0fd8da078a)

Indique que Nginx a acheminé avec succès la requête, mais ne confirme pas l'exécution de PHP.
## Symptôme 2 - PHP-FPM Connectivity

## Symptome 3 - Analyse du configuration nginx
Résultat attendu : Inclut le bloc location~* \.php$ sous le serveur HTTPS.
docker exec web nginx -T | grep "server_name www.l2-9.ephec-ti.be" -A 10

Explication du Problème
Cause Racine
Le bloc de configuration Nginx pour le port 443 manquait la section critique permettant de router les requêtes PHP vers le service PHP-FPM:

### Configuration INCORRECTE avant correction
server {
    listen 443 ssl;
    server_name www.l1-3.ephec-ti.be;
    root /var/www/html/www;
    # Aucun traitement PHP!
}
Conséquence
Sans cette configuration, Nginx traite les fichiers .php comme des fichiers statiques classiques et les renvoie directement au client sans exécution.

Correction du Bug
Étapes de Correction
Ajouter la directive location pour PHP dans le bloc HTTPS:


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
Recharger Nginx:


nginx -s reload
Validation
Procédure
Accéder à https://www.l1-3.ephec-ti.be/test.php (doit afficher la sortie de phpinfo()).

Vérifier les logs Nginx pour confirmer le traitement PHP.

Résultats
Test PHP via HTTPS:

<!-- Affichage normal de phpinfo() -->
<table><tr><td>PHP Version 8.2.5</td></tr>...</table>

Run HTML
Logs Nginx:

