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
![Capture d’écran du 2025-02-22 06-39-59](https://github.com/user-attachments/assets/33956dde-0929-49dc-a89e-e23e9d1b4de1)

Comme dit plus tôt on a bien le réseau privé avec la config dns.
![Capture d’écran du 2025-02-22 06-39-30](https://github.com/user-attachments/assets/2d6b5d11-4b3d-465b-be1c-1c8e5645c0b9)


docker-compose down ne fonctionnais pas

2. Documentez les commandes importantes. 

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

Oui il y à bien 3 container (A, B et C) avec 2 volumes et 2 réseaux

### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 
