# TP3 : Sécurisation des VPS

Noms des auteurs :  Théo Cahuzac, Thomas Girbroux
Date de réalisation : 26/02/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation
=> sudo apt update  + sudo apt upgrade


- [x] Modifier le port d'écoute SSH par défaut.  
=> sudo nano /etc/ssh/sshd_config et on modifie la ligne suivante : "#Port 22"
Il faut mettre un port assez haut pour être sur qu'il ne soit pas utilisé par un autre programme. Et enlever le "#", ça donne "port 64141". Ensuite on redémarre le service avec "sudo systemctl restart ssh" pour que le changement soit actif.


- [x] Créer un utilisateur avec des droits restreints
=> Tout d'abord "sudo adduser normal_user", on entre ensuite son mot de passe et les info facultative (je les ai passé ça sert à rien). Pour vérifier ses groups : 'groups username'. Et on l'ajoute au groupe docker avec "sudo useradd -aG docker normal_user"
Et pour switcher à ce compte : "sudo su normal_user"


- [x] Désactiver l'accès SSH de l'utilisateur ```root```
=> dans sshd_config, modifier la ligne "PermitRootLogin yes" en mettant "PermitRootLogin no" et redémarrer le service avec "sudo systemctl restart ssh"



- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
=> "sudo apt-get install iptables" pour installer iptables. 
"sudo iptables -A INPUT -p tcp --dport 80 -j " -> pour autoriser le traffic web HTTP (port 80).
![Capture d'écran 2025-02-26 092043](https://github.com/user-attachments/assets/fe490e57-6e75-4f97-9b8f-67f1da7910c9)
J'ai enlever la règle pour bloquer tout les autres ports ("sudo iptables -A INPUT -j DROP') car j'ai un problème que je doite encore regler qui est que mon vps ne peux pas accèder à dockerhub et internet en général. a

- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
=> tout d'abord : "sudo apt install fail2ban". Il faut créer un fichier de configuration local en copiant le fichier jail : "sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local" ensuite aller dans le fichier et ne changer que les lignes suivantes : 

[sshd]
enabled = true
port = 64141 #port ssh par défaut modifié donc on le spécifie
filter = sshd
maxretry = 3 #le nbr d'essaies max avant de ban l'ip
findtime = 5m #durée pendant laquel maxretry est comptabilisé
bantime  = 10m #durée du bannissement

D'après ovh. 
Puis redémarer le service : "sudo systemctl restart fail2ban"



## 2. Mise en place de l'authentification SSH par clé
Indiquez si cette étape est mise en place, et documentez vos commandes.  
aller dand C:\user\theo\.ssh puis entrer la commande "ssh-keygen -t ed25519 -a 100 " (-t pour spécifier la méthode et d'après ovh l'Ed25519 est l'un des plus sûr donc je l'ai choisit). ensuite ça propose de le sauver dans un fichier, j'ai dit non.
![Capture d'écran 2025-02-26 100116](https://github.com/user-attachments/assets/512bddff-7d9c-4c0f-9daa-fcf3a8d34327)
(c'est normalement mieux de le faire et d'avoir une clé ssh par serveur).
Et il propose de mettre un mot de passe sur la clé, je l'ai fait.

Il est important de garder la clé privé caché et bien protégé. 


Après l'avoir créer je vais afficher la clé publique : "more id_rsa.pub" le copier et le coller dans le fichier "/home/debian/.ssh/authorized_keys" pour ensuite pouvoir me connecter par clé ssh. Pour completer le processus il faut aller dans "etc/ssh/sshd_config" pour modifier les lignes comme ci-dessous : 
![Capture d'écran 2025-02-26 100838](https://github.com/user-attachments/assets/47017210-7e30-4e50-be2a-f115df5c573a)

Et désactiver la connexion via mot de passe : 

![Capture d'écran 2025-02-26 101141](https://github.com/user-attachments/assets/d6860170-c10a-4840-bc6d-7f7b8ecfac0e)

Toujours dans le "etc/ssh/sshd_config"


## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé.

vps : 54.36.183.38 
Port : 80

![Capture d'écran 2025-03-03 114835](https://github.com/user-attachments/assets/032f3ee2-83dd-4cf4-a199-3eeda890f270)


