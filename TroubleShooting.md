# Bug Report: PHP Files Served as Raw Text Over HTTPS
Descriptif du Bug
Résultat attendu: Les fichiers PHP doivent être exécutés et retourner du HTML généré.

Résultat obtenu: Le code source PHP s'affiche en clair dans le navigateur.

Contexte: Problème sur le serveur Nginx avec le virtual host HTTPS (port 443).

Environnement Technique
Infrastructure:

Serveur Nginx (reverse proxy)

Conteneur PHP-FPM (service php:9000)

Configurations:

Fichier Nginx: nginx.conf

Certificats Let's Encrypt utilisés

Étapes de Reproduction
Accéder à https://www.l1-3.ephec-ti.be/fichier.php

Observer l'affichage du code PHP au lieu du contenu généré.

# Analyse du Problème
Symptôme 1 - Test HTTPS direct
Commande: Accès via curl https://www.l1-3.ephec-ti.be/test.php

Résultat:

html
Copy
<?php phpinfo(); ?>
Run HTML
Conclusion: Nginx ne traite pas les fichiers PHP en HTTPS.

Symptôme 2 - Vérification Configuration Nginx
Commande: nginx -T (sur le serveur)

Résultat: Le bloc server sur le port 443 ne contient pas de directive location pour les fichiers PHP.

Conclusion: La configuration PHP-FPM est manquante pour le vhost HTTPS.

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

