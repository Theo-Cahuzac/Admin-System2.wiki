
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

Sur le premier vps : `docker swarm init` => ça nous retourne une commande avec un token que l'on doit entrer dans l'autre vps, mais avant il faut bien débloquer les ports du pare feux sinon la commnication ne pourra pas s'établir. 

=> 
_# Port 2377 pour rejoindre le Swarm_
_sudo iptables -A INPUT -p tcp --dport 2377 -j ACCEPT_

_# Ports 7946 TCP/UDP pour la comm inter-nœuds_
_sudo iptables -A INPUT -p tcp --dport 7946 -j ACCEPT_
_sudo iptables -A INPUT -p udp --dport 7946 -j ACCEPT_

_# Port 4789 UDP pour le réseau overlay_
_sudo iptables -A INPUT -p udp --dport 4789 -j ACCEPT_

## Réponses aux questions

- Comment changer le type d'un node? 

=> docker node promote <node>

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?

=> docker node inspect <node> : utile pour voir les détails tel que le rôle, le statut, etc.

=> docker node rm <node> : pour vérifier si après la suppression d'un node, le service est toujours actif.


- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys