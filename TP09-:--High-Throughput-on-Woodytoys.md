# TP9 :  High Throughput on Woodytoys

# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build` ne convient pas dans le contexte Docker Swarm. 

Car comme le suggère la commande "build", elle construit l'image sur la machine hôte. alors que dans le cas d'un swarm il ne construit pas l'image mais ne fait que la déployer sur tout les noeuds

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

Le client web (depuis internet) envoie des requêtes HTTP via le navigateur c'est pas lui directement avec ses petites mains. Si la requête concerne un élément statique, la requête sera redirigé par nginx. Ce qui réduit la charge sur le backend

A l'inverse si c'est une requête pour autre chose, ca va aller vers le backend (flask) qui va aller chercher en DB ce qu'il faut.
Puis avec ces données récupéré de la db, les données font le chemin inverse vers le client web.



<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 

nano docker-compose => modifier les "build: <nom>" en "image: <nom>".
Ensuite, "docker stack deploy -c docker-compose.yml mystac" pour déployer et vérifier que tout fonctionne bien. 
Ensuite, modifier le fichier build_push.sh pour mettre mon nom de compte github à la place de celui existant pour ensuite lancer le script et que build + push les images sur docker hub.
Et on modifie le docker-compose pour avoir les nom en accord avec ceux des images sur docker hub.

Et enfin on exécute la commande "docker stack deploy -c docker-compose.yml mystack"

![Capture d'écran 2025-05-19 212106](https://github.com/user-attachments/assets/8c517c43-2bcd-4b81-b227-0de59128c223)

![Capture d'écran 2025-05-19 212317](https://github.com/user-attachments/assets/5b17f5c6-0fa9-49f8-a818-5f3a972328ee)


- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
SI on va sur la page avec F12 et l'onglet network on peut voir que le chargement de l'image prend 16 secondes et donc ralenti le site.

![Capture d'écran 2025-05-19 192231](https://github.com/user-attachments/assets/f746920a-c069-4aab-8f35-626abca78237)

Avec la commande time wget -r 

- Documentez votre campagne de mesure

Nous avons utilisé la commande time wget -r et la console web. Tout d'abord avec seulement 1 réplica, puis après avec 2 puis 3 réplicas et à part faire lagger plus les vps ça na pas aidé pour le chargement de la page.

![Capture d'écran 2025-05-22 183226](https://github.com/user-attachments/assets/69ec012d-581e-4ab9-9988-e30a4e6aa3ad)




GROS DISCLAMER : 
Après avoir deployé avec "docker stack deploy -c docker-compose.yml mystack" et pendant longtemps. Le temps de chargement était bcp trop élevé (erreur 504 timeout) : 
Après bcp de temps, il s'avère que la cause était mon vps. Quoi exactement avec mon vps ? Je ne sais pas mais je vais trouver.


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

=> non, l'augmentation du nombre de réplica n'augmente pas la lenteur du site. Ca peux aider si plusieurs utilisateurs veulent y accèder en même temps mais ca reste très limité étant donné que chaque reverse proxy et autres ont leurs limite et avec 3 réplicas, la limite sera 3 utilisateurs simultané

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

Les healthchecks sont intéressant car ils permettent de vérifier si un conteneur est "sain" ou pas. Ca évite d'avoir des services indisponible sans que docker ne réagisse. (car quand un conteneur est "unhealthy" il est redémarré)

Pour la contrainte sur la database, ca va permettre de controller sur quel noeud la db sera déployer et donc allouer un noeud quasi entièrement (ou enrièrement) à la db pour de meilleurs performance

La mise en cache des infos est aussi une bonne stratégie et on la vois juste après.

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
Tout d'abord nous ajoutons redis dans le docker-compose.yml :
![Capture d'écran 2025-05-22 195019](https://github.com/user-attachments/assets/e3360ab4-873a-4398-8f0e-088f43bffab3)

Nous avons ensuite adapter une fonction du fichier main.py pour si il y à un élément en cache avec le nom "%heavy_{name}%" alors ca va le chercher en cache: 
![Capture d'écran 2025-05-22 194940](https://github.com/user-attachments/assets/97a6c96f-8998-4372-becb-8532f4a4818a)


- Documentez les mesures de performances obtenues après cette modification. 
Avant, le test prenait 5 secondes : 
![Capture d'écran 2025-05-22 194907](https://github.com/user-attachments/assets/504534a9-acb6-400e-b029-87841e2ce316)

Après il est quasi instantané : 
![Capture d'écran 2025-05-22 195333](https://github.com/user-attachments/assets/5748cc6e-32f5-401e-8246-4eb224b9d2c9)


- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

OUI de quelques secondes. Car le l'api n'a plus besoin d'intérroger la base de donnée qui est lente. 

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
Aller sur le site : https://gcore.com/docs/cdn/cdn-resource-options/general/create-and-set-a-custom-domain-for-the-content-delivery-via-cdn
suivre les étapes jusqu'à ce que le site donne un code que l'on doit mettre dans notre dossier de zone pour le dns.
ça va rediriger les requêtes de "cdn.l2-9.ephec-ti.be" (pour nous) vers le serveur cdn.
Après ça il faut modifier le html dans le front pour que l'image ne se charge plus depuis notre serveur mais bien depuis le cdn.
Enfin, il faut tout rebuild et remonter et c'est bon.

- Documentez les mesures de performances obtenues après cette modification. 
C'était un peu fourbe de mettre une balise en commentaire alors que c'est la balise juste au dessus qu'il fallait modifier. 
On passe  de 16 secondes à + ou - 1.20 secondes : 
![Capture d'écran 2025-05-22 211504](https://github.com/user-attachments/assets/afd77303-ceef-4827-ac1b-0e4691955326)

- Analysez les résultats obtenus.  
Les résultats sont criant, le faite d'utiliser des CDN pour stocker les données statiques plutôt que de les garder en db est bien plus rapide. On passe d"une vitesse max de 300KB à une vitesse bien supérieur (dépend de la connection internet de chacun).

En plus d'améliorer la vitesse de téléchargement des fichiers, ça aide à réduire la charge des vps (db et api) qui n'ont plus besoin de faire transiter ces données.

# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)

Ce que l'on à déjà mis en place, c'est à dire un service redis pour les données déjà envoyé. Avec un CDN idéalement.
Ensuite comme sur l'image avoir plusieurs base de données avec une architexture "Master-Slave", dans ce cas la : un Master qui gère toutes les opérations d'écriture ainsi qu'un ou plusieurs Slaves qi sont des copies synchronisées avec le Master (les Slaves ne gère que les opérations de lecture). 
Idéalement le Master (et éventuellement les Slaves) seront sur des machines avec un meilleurs capacité cpu et mémoire. Ainsi qu'une bande passante élevé.

Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />