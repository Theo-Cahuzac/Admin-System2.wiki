Noms des auteurs :  Théo Cahuzac, Thomas Girbroux

Date de réalisation : 07/02/2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

docker vérifie si l'image est sur mon pc et si non, elle est téléchargé depuis docker hub et un container est ensuite crée depuis cette image. Tout ça se fait grace au docker daemon, ce'st lui qui supervise tout ce qui est relatif au docker (téléchargement d'image, démarrage/arret de container, etc.).

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? => _e2db618d26ab (un id généré automatiquement à sa création)_
2. Quel est son nom ? => _gifted_euclid (nom généré aléatoirement)_
3. Quel est son état ? => _Exited_
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  => _nom : hello-world et elle provient du docker hub_
5. Quelle commande le container a-t-il exécuté? _/hello_
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? =>
_Oui dans l'onglet containers_

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? =>
_un liste d'image téléchargé et présente sur mon pc. Ce qui est normal vu que quand je veux créer un container avec une image spécifique si je ne l'ai pas, docker daemon va s'occuper d'aller la télécharger depuis le docker hub (si je ne l'ai pas déjà sur mon pc)._

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
=> les deux output indique le nom, l'id, le tag, la taille, quand il à été crée. Cepandant sur l'application il y à d'autre choix assez utile comme un bouton pour lancer le container, un pour l'arrêter et un autre pour le supprimer.

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! => docker rm <nom_du_container>

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
=> interactive terminal, permet douvrir un terminal pour intéragir avec le contenair

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
=> exécute bash le shell de linux pour executer des commande dans le contenair.

3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
=> juste bash car le contenair à été créer pour ça, exécuter bash.

4. Avec quel utilisateur êtes-vous loggé? => root

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 
=> oui, ?

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
172.17.0.2
2.  Votre container a-t'il des **ports** ouverts?  
Non, c'est juste un contenair pour un bash donc pas besoin

### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
![Capture d’écran du 2025-02-07 05-47-56](https://github.com/user-attachments/assets/860848a1-df96-48ad-9914-2fc454887836)
comme on peut le voir, 0.0.0.0:80->80/tcp => signifie qu'il écoute sur le port 80 de la machine hote toute les add ip et qu'il les renvoie sur le port 80 du container. Donc que le port 80 de l'hote est mappé sur le port 80 du contaienr. et l'autre partie :::80->80/tcp est la même chose mais en IPV6


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 

### 4.1. Démarrer un serveur Web Apache

J'ai téléchargé httpd de apache avec la commande "docker run -d -p 80:80 --name web httpd"
-d pour daemon (donc fonctionne en arrière plan) et -p 80:80 pour le mappage du port 80 de la machine hote au port 80 du docker

une fois lancer le serveur fonctionne bien:
![Capture d’écran du 2025-02-12 05-28-15](https://github.com/user-attachments/assets/6ef23bea-5a43-4988-a62a-55e3ec427b4b)

maintenant pour créer un second virtual host sur le port 8080 j'ai créer un document httpd-vhosts.conf ou les deux virtual host sont dessus (80 et 8080) ensuite j'ai créée deux dir séparé pour chacun des sites avec chacun une page html.

Disclaimer : J'ai eu l'aide de chat gpt parce que ce n'est pas exactement la même chose qu'au 1er quadri donc j'était un peu perdu mais au final c'est très très similaire (normal c'est apache).


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
"docker run -d -p 53:53/udp --name bind9 ubuntu/bind9" => par défaut docker écoute avec le protocole tcp donc on doit préciser quel port on veut écouter "-p1053:53/udp".
J'ai eu un problème, c'est que le port 53 était déjà à l'écoute par un autre programme "systemd-resolv" donc j'ai mis le port 1053 à la place
![Screenshot from 2025-02-16 10-33-38](https://github.com/user-attachments/assets/24fe2cfa-6bbf-4e86-a1c9-bcbb7abce25b)


ensuite pour vérifié que c'était bon j'ai regardé l'addresse ip du container : "172.17.0.2" et j'ai fait un "dig @172.17.0.2 google.com"
![Screenshot from 2025-02-16 11-11-58](https://github.com/user-attachments/assets/a00b4f46-f1be-4166-b8b1-1b2d6f8c0eed)
![Screenshot from 2025-02-16 11-10-33](https://github.com/user-attachments/assets/1ede049f-4ab7-4b5e-bfa5-54090fc3974d)

![Capture d’écran du 2025-02-19 05-16-10](https://github.com/user-attachments/assets/a1eaca15-d59a-4f38-a713-a61db2056d7b)


2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 
Pour transformer le containeur en Résolver qui va forwarder la requêtes au 8.8.8.8 : 
![Screenshot from 2025-02-16 11-15-11](https://github.com/user-attachments/assets/96cd5bb0-818c-45a6-87d3-7adebd409e3b)
![Capture d’écran du 2025-02-19 05-40-08](https://github.com/user-attachments/assets/cfb896bb-6868-4d3d-a90a-1a0551242358)
Sur le screenshot j'ai fait un nslookup vers ephec.be et l'on voit que l'add de destination est bien 8.8.8.8



### 4.3. Container avec script Python
