# TP10 : High Scalability on Woodytoys

# 1. Micro-services

Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.  
- Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?

On a du ajouté des containers : api_produits et api etc.

```
project-root/
├── docker-compose.yml
├── reverse/
│   └── default.conf      # Your NGINX config file
├── services/
│   ├── api/              # General API
│   ├── api_produits/     # Product-related routes
│   └── database/
├── front/
```
docker-compose.yml

```
  api:
    image: TheoCahuzac/api:latest
    deploy:
      replicas: 1
    restart: always
    networks:
      - woody-net

  api_produits:
    image: TheoCahuzac/api:latest
    deploy:
      replicas: 1
    restart: always
    networks:
      - woody-net

  api_etc:
    image: TheoCahuzac/api:latest
    deploy:
      replicas: 1
    restart: always
    networks:
      - woody-net
```

- Qu'avez-vous changé dans votre configuration nginx? 

On a ajouté les routes corespondantes:

```

    location ~ ^/api/products/(.*) {
        limit_req zone=client_ip_1rps burst=5 nodelay;
        limit_req zone=apikey_200rps burst=20 nodelay;

        proxy_pass http://api_produits:5000/api/products/$1;
    }
```

# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma. 

```
┌───────────────┐        ┌──────────┐        ┌──────────┐
│ api           │──▶    │ RabbitMQ │──▶    │ worker   │
└──────┬────────┘        │ exchange │        └──────────┘
       │                 │  'orders'│
┌──────▼────────┐        └───────┬──┘
│ api_produits │                │       ┌───────────┐
└──────────────┘                ▼       │ autre_svc │
┌──────────────┐            ┌───────────┐└───────────┘
│ api_etc      │            │ cache     │
└──────────────┘            └───────────┘
```

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

On a ajouté ceci dans notre docker-compose:

```
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"
    networks:
      - woody-net
```

# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 

```
# Déclaration des zones de rate limiting
limit_req_zone $binary_remote_addr zone=client_ip_1rps:1m rate=1r/s;
limit_req_zone $http_apikey        zone=apikey_200rps:1m rate=200r/s;

```

 - Expliquez votre procédure de validation de votre API Gateway. 

```
thomasVPSTHOMAS:~$ for i in {1..10}; do curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost/api/ping;  sleep 0.1;  done
200
428
200
428
200
428
200
428
200
428
```
 