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
  - Structure :

```
web
├── db
│   └── woodytoys.sql
├── docker-compose.yml
├── html
│   ├── blog
│   │   └── index.html
│   └── www
│       ├── index.html
│       └── products.php
├── nginx.conf
└── php
    └── Dockerfile
```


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

```
#woodytoys.sql                              
USE woodytoys;

CREATE TABLE products (id mediumint(8) unsigned NOT NULL auto_increment,product_name varchar(255) default NULL,product_price varchar(255) default NULL,PRIMARY KEY (id)) AUTO_INCREMENT=1;

INSERT INTO products (product_name,product_price) VALUES ("Set de 100 cubes multicolores","50"),("Yoyo","10"),("Circuit de billes","75"),("Arc à flèches","20"),("Maison de poupées","150");
```

```
#products.php
<html>
<style>
   table,
   th,
  td {
     padding: 10px;
     border: 1px solid black;
     border-collapse: collapse;
  }
</style>

<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = getenv('MYSQL_DATABASE');
$dbuser = getenv('MYSQL_USER');
$dbpass = getenv('MYSQL_PASSWORD');
$dbhost = 'db';
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
?>

<table>
<tr>
 <th>Numéro de produit</th>
 <th>Descriptif</th>
 <th>Prix</th>
</tr>

<?
while ($row = mysqli_fetch_array($result)) {
  printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>", $row[0], $row[1],$row[2]);
}
?>

</table>
</body>
</html>
```
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
1 Disponibilité du Site :

> http://www.l2-9.ephec-ti.be

> http://www.l2-9.ephec-ti.be/products.php

![Capture](https://github.com/user-attachments/assets/d4b15821-5514-41e7-bfdc-0f50836309fc)
Connectivité Base de Données :

2. Test de connexion depuis le conteneur PHP vers MariaDB.

![Capture](https://github.com/user-attachments/assets/cafaaec9-c179-4183-9b72-fd13e714386b)
![Capture](https://github.com/user-attachments/assets/011292e1-9bb2-4557-8b91-f71923863c65)

3. Intégrité des Conteneurs :

`docker ps --format "table {{.Names}}\t{{.Status}}"`

![Capture](https://github.com/user-attachments/assets/7a982f18-ce77-44c7-9670-42803205663f)

```
#docker-compose.yml
networks:
  webphp_net:
  dbphp_net:

services:
  web:
    image: nginx:stable
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/var/www/html
      - ./certificate:/etc/certificate
    networks:
      - webphp_net
    container_name: web
    depends_on:
      - php

  php:
    build: ./php
    volumes:
      - ./html/www:/var/www/html/www
    networks:
      - webphp_net
     - dbphp_net
    env_file:
      - db.env
    container_name: php
    depends_on:
      - db

  db:
    image: mariadb:10.6
    env_file:
      - db.env
    volumes:
      - ./db:/docker-entrypoint-initdb.d
      - maria-db:/var/lib/mysql
      - ./my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    container_name: db
    networks:
      - dbphp_net

volumes:
  maria-db:
```

