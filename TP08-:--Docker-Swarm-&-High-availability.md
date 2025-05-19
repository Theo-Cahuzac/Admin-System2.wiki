
# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement. 

D'abord, créer le dockerfile
Dockerfile => 

`FROM nginx:1.25.4`

`COPY ./index.html /usr/share/nginx/html/`

Ensuite le index.html

J'ai build l'image avec cette commande :
`docker build -t theocahuzac/nginx:latest .`

Lancer l'image avec : 
`docker run -d --name testnginx -p 80:80 theocahuzac/nginx:latest`

ça fonctionne donc on push sur docker hub : 
`docker push theocahuzac/nginx:latest`

On va sur l'autre vps et on fait : `docker run -d --name testnginx -p 80:80 theocahuzac/nginx:latest` Et on remarque qu'il va bien le chercher sur docker hub.




# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

Sur le premier vps : `docker swarm init` => ça nous retourne une commande avec un token que l'on doit entrer dans l'autre vps, mais avant il faut bien débloquer les ports du pare feux sinon la communication ne pourra pas s'établir. 

_# Port 2377 pour rejoindre le Swarm_
_sudo iptables -A INPUT -p tcp --dport 2377 -j ACCEPT_

_# Ports 7946 TCP/UDP pour la comm inter-nœuds_
_sudo iptables -A INPUT -p tcp --dport 7946 -j ACCEPT_
_sudo iptables -A INPUT -p udp --dport 7946 -j ACCEPT_

_# Port 4789 UDP pour le réseau overlay_
_sudo iptables -A INPUT -p udp --dport 4789 -j ACCEPT_


Ensuite sur le manager : docker service create --name web -p 8080:80 --replicas 2 theocahuzac/nginx:latest

=> si on fait un dig
![Capture d'écran 2025-05-18 151909](https://github.com/user-attachments/assets/249bbc33-3b07-4a71-9b8c-2fe479292e41)


## Réponses aux questions

- Comment changer le type d'un node? 

=> docker node promote <node>

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?

=> docker node inspect <node> : utile pour voir les détails tel que le rôle, le statut, etc.

=> docker node rm <node> : pour vérifier si après la suppression d'un node, le service est toujours actif.


- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
=> le service est sur les deux nodes : 
![Capture d'écran 2025-05-18 155149](https://github.com/user-attachments/assets/38f9426f-eb5e-4def-8ddd-de95e1383c8e)


- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
=> OUI le 2377 ( et 7946 pour la communication inter-noeud)

- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

si on coupe un des noeuds l'autre prend le relais =>
![Capture d'écran 2025-05-18 154537](https://github.com/user-attachments/assets/41cf1698-c48d-452a-ad4e-72fd7ab8b529)

si il n'y à que un noeud et que celui-ci est stoppé, le service s'arrête et il n'y en à aucun autre pour reprendre sa place donc plus de service
# 3. DNS Round robin
Aller dans le fichier de zone, ajouter deux record de type A pour le service web : 

![Capture d'écran 2025-05-19 182451](https://github.com/user-attachments/assets/f605d5ef-33bd-47dd-a0a3-813d9cffcdcf)

![Capture d'écran 2025-05-18 151909](https://github.com/user-attachments/assets/db46b193-9433-4414-bf0b-385bca008d0c)

=> on fait un dig pour voir les addresses ip pour le service web et ca renvoie bien les deux
Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys