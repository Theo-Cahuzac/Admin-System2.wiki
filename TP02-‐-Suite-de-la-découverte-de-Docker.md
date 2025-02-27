# TP2 : Suite de la découverte de Docker

Noms des auteurs :  Théo Cahuzac, Thomas Girbroux
Date de réalisation : 1ère modif : 14-02; dernière modif : ...

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 
```
# Créer un volume nommé
docker volume create mon_volume

# Lister les volumes
docker volume ls

# Inspecter un volume
docker volume inspect mon_volume

# Monter un volume dans un container
docker run -v mon_volume:/chemin/dans/container ...

# Bind Mount (montage direct d'un répertoire hôte)
docker run -v /chemin/hôte:/chemin/container ...
```
Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

Volumes nommés : Gérés par Docker, stockés dans `/var/lib/docker/volumes/.` Idéaux pour la persistance des données sans dépendance au système de fichiers hôte.

Bind Mounts : Lient directement un répertoire de l'hôte au container. Utiles pour le développement (partage de code/configurations).

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 

- docker inspect web-volume => 172.17.0.2 /// docker inspect web-volume2 => 172.17.0.3
- depuis le docker : ifconfig / ip addr : web-volume = 172.17.0.2 // web-volume2 = 172.17.0.3
- Pour les deux, à chaque fois deux interfaces = eth0 et Lo (loopback)

2. Les containers peuvent-ils se joindre via ```ping``` ? 
Oui à première vu ils sont tout les deux dans le même réseau virtuelle = 172.17.0.0

3. Les containers ont-ils accès à Internet ? 
Oui ils peuvent pinger www.google.com

4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ? 
L'avantage est que il ne nécessite pas de configuration supplémentaire, tout est déjà fait par défaut. Le gros inconvénient c'est le manque de sécurité si par exemple un contenair oublié est toujours actif et à une publication de port c'est dangereux (cas expliqué dans le cours). Car par défaut tout les contenair dont le réseau n'est pas spécifié vont dans ce réseau par défaut

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?
Non ils ne peuvent pas communiquer avec les deux autres mais il peut ping www.google.com (donc aller sur internet)

2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 
La différence majeure est dans la résolution DNS. La ou dans le réseau par défaut les container ne peuvent se contacter que grâce à leurs addresse ip. Dans les réseaux bridge personnalisé ils peuvent se contacter par leurs nom grâce à la résolution dns. De plus c'est "plus sécurisé" car il faut explicitement dire quel container on veut dans quel réseau bridge personnalisé. Et le changement facile d'un container d'un réseau à un autre.

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 
Ma première observation est la grande facilité que c'est pour créer des container et volumes avec cette techniques plutôt que manuellement. Pour la mise en place rapide de petits serveurs c'est super utile.

---

![Capture d’écran du 2025-02-22 06-39-59](https://github.com/user-attachments/assets/33956dde-0929-49dc-a89e-e23e9d1b4de1)

---

Comme dit plus tôt on a bien le réseau privé avec la config dns.

---

![Capture d’écran du 2025-02-22 06-39-30](https://github.com/user-attachments/assets/2d6b5d11-4b3d-465b-be1c-1c8e5645c0b9)

---

docker-compose down ne fonctionnais pas

2. Documentez les commandes importantes. 

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

Voici mon fichier docker-compose.yaml

---

![Screenshot from 2025-02-27 15-02-24](https://github.com/user-attachments/assets/bc1fd3a0-61b9-48f8-aa0f-43ac344a3223)

---

Avec le screenshot suivant nous pouvons voir que le containerA, containerB et containerC sont bien créée et démarré. avec la commande docker-compose up -d (sans le -d elle s'arrête peu de temps après)

Ensuite avec docker volume ls on voit les deux volumes "volume1" et "volume2". On peut aussi voir mes tentatives raté comme "recap_volume1"

Et enfin la commande docker network ls qui montre les réseaux et pareil que juste avant. J'ai des tentatives raté et les bon réseaux : Réseau1 et Réseau2.

---

![Screenshot from 2025-02-27 15-00-33](https://github.com/user-attachments/assets/66651833-eff8-4d6a-aff7-7935c8902ba9)

---

les autres commandes et screenshots : 


---

![Screenshot from 2025-02-27 15-04-40](https://github.com/user-attachments/assets/2438d6c6-0d41-4e34-ba53-91c8d2b19915)

---

![Screenshot from 2025-02-27 15-04-56](https://github.com/user-attachments/assets/7a4f6638-6d37-4dfc-bfe5-4e518327658d)
=> les deux réseaux


---


![Screenshot from 2025-02-27 15-05-33](https://github.com/user-attachments/assets/91482c83-15ac-4d2a-bef2-d18182ad8d5e)

---

![Screenshot from 2025-02-27 15-05-44](https://github.com/user-attachments/assets/8d46357b-897c-44bc-88ff-3d3039c99b4d)
=> les deux volumes

---

Pour répondre à la question, mon infrastructure n'était pas conforme à ce que je m'attendais mais maintenant elle l'est.





### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 

Dans cet exemple, Docker gère deux conteneurs : un web et une base de données. Pour le conteneur web, un bind mount est utilisé pour relier le dossier src de l'hôte avec le dossier /app du conteneur.

Pour la base de données, elle a un volume extérieur au conteneur, mais géré par Docker, qui sert de fichier où sont stockées les données.

Le choix du bind mount est logique pour le serveur web, car il sert certainement à voir en temps réel les modifications apportées par le développeur sur le site. Tandis que pour la base de données, il faut un stockage persistant au cas où le conteneur tombe ou est supprimé.

La spécificité du conteneur web est qu'il a son port 80 mappé au port 3000 de l'hôte, en plus du bind mount que l'on a évoqué.

Le conteneur DB, lui, utilise MySQL (d'après le nom du dossier), mais surtout, il n'est pas "connecté" à Internet, tandis que le conteneur web l'est (avec le mappage de port). Chacun des deux est connecté au réseau "net".

Donc, pour être clair : le serveur web peut accéder à Internet via le port 80 et peut faire des requêtes à la base de données grâce au réseau "net", tandis que personne d'autre de l'extérieur ne peut accéder à la base de données.

**Disclamer **: texte corrigé par chatgp (pour les fautes d'orthographes seulement, je lui ai demandé de ne pas changer mes phrases et de garder le tout le plus original possible)


3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

Déjà en faisait docker ps on peut voir que les deux container tournent correctement : 

---

![Screenshot from 2025-02-27 15-29-54](https://github.com/user-attachments/assets/5b07f447-0970-43a5-8be4-625082755a84)

--- 

### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 
