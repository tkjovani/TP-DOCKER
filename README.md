# Déploiement d'une stack WordPress, MySQL et phpMyAdmin avec Docker

> **Travail pratique -- Docker \| Niveaux Novice, Engineer et
> Architect**\
> Environnement : Windows, WSL2 et Ubuntu\
> Dépôt GitHub : https://github.com/tkjovani/TP-DOCKER

------------------------------------------------------------------------

## 1. Présentation du projet

Ce projet consiste à déployer une application WordPress reposant sur une
base de données MySQL, puis à faire évoluer progressivement
l'infrastructure avec les fonctionnalités de Docker.

Le travail est organisé en trois niveaux :

-   **Novice :** création manuelle du réseau, des volumes et des
    conteneurs avec `docker run`, puis vérification de la persistance
    des données.
-   **Engineer :** création d'une image WordPress personnalisée,
    externalisation des variables d'environnement, contrôle de santé et
    limitation de la mémoire.
-   **Architect :** orchestration de l'ensemble des services avec Docker
    Compose et ajout de phpMyAdmin.

L'objectif est également de conserver des preuves des manipulations,
d'expliquer les erreurs rencontrées et de versionner les fichiers du
projet sur GitHub.

## 2. Environnement et technologies

  Élément                 Utilisation
  ----------------------- ------------------------------------------
  Windows + WSL2 Ubuntu   Environnement de travail
  Docker                  Création et exécution des conteneurs
  Docker Compose v2       Orchestration multi-conteneurs
  WordPress               Application web
  MySQL 8.0               Base de données
  phpMyAdmin              Administration de MySQL
  Git et GitHub           Gestion de versions et partage du projet

### Prérequis

-   Docker doit être installé et démarré.
-   Ubuntu doit être accessible depuis WSL2.
-   Les commandes `docker --version` et `docker compose version` doivent
    fonctionner.
-   Les ports locaux `3000` et `8081` doivent être disponibles.

Vérification :

``` bash
docker --version
docker compose version
docker ps
```

## 3. Architecture finale

L'infrastructure finale contient trois services connectés à un réseau
Docker privé :

  Service           Image                    Accès depuis Windows
  ----------------- ------------------------ ------------------------
  Base de données   `mysql:8.0`              Non publiée sur l'hôte
  WordPress         `custom-wordpress:1.0`   http://localhost:3000
  phpMyAdmin        `phpmyadmin:latest`      http://localhost:8081

### Réseau et persistance

-   `wp-network` : réseau Docker de type `bridge` utilisé par les
    services.
-   `mysql_data` : volume nommé qui conserve les données MySQL.
-   `wp_data` : volume nommé qui conserve les fichiers WordPress.

MySQL n'a pas de port publié sur la machine hôte. WordPress et
phpMyAdmin communiquent avec la base de données à travers le réseau
Docker.

## 4. Niveau 1 -- Novice : déploiement en ligne de commande

### 4.1 Création du réseau

``` bash
docker network create wp-network
docker network ls
```

Un réseau personnalisé permet aux conteneurs qui y sont connectés de
communiquer entre eux en utilisant leur nom.

### 4.2 Démarrage de MySQL

``` bash
docker run -d \
  --name mysql-db \
  --network wp-network \
  -v mysql_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=RootPassword123! \
  -e MYSQL_DATABASE=wordpress_db \
  -e MYSQL_USER=jovanie \
  -e MYSQL_PASSWORD=root \
  mysql:8.0

docker ps
```

Le volume `mysql_data` conserve les données de la base même si le
conteneur est supprimé. Les identifiants ci-dessus correspondent aux
valeurs utilisées pendant les manipulations initiales du TP ; ils sont
fournis ici comme exemple de laboratoire et ne doivent pas être
réutilisés en production.

### 4.3 Démarrage de WordPress

``` bash
docker run -d \
  --name wordpress-app \
  --network wp-network \
  -p 3000:80 \
  -v wp_data:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql-db:3306 \
  -e WORDPRESS_DB_NAME=wordpress_db \
  -e WORDPRESS_DB_USER=jovanie \
  -e WORDPRESS_DB_PASSWORD=root \
  wordpress:latest

docker ps
docker volume ls
```

WordPress est accessible depuis le navigateur à l'adresse
http://localhost:3000.

### 4.4 Installation et publication d'un article

L'installation initiale est réalisée depuis l'interface web de
WordPress. Un article de test intitulé **« Mon premier article sous
Docker »** est ensuite publié.

Cette publication permet de vérifier que le contenu du site est bien
enregistré dans la base de données.

### 4.5 Vérification de la persistance

Arrêt et suppression des conteneurs :

``` bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
docker ps -a
```

Les volumes ne sont volontairement pas supprimés. Les deux conteneurs
sont ensuite recréés avec les mêmes volumes et les mêmes paramètres de
connexion :

``` bash
docker run -d \
  --name mysql-db \
  --network wp-network \
  -v mysql_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=RootPassword123! \
  -e MYSQL_DATABASE=wordpress_db \
  -e MYSQL_USER=jovanie \
  -e MYSQL_PASSWORD=root \
  mysql:8.0

docker run -d \
  --name wordpress-app \
  --network wp-network \
  -p 3000:80 \
  -v wp_data:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql-db:3306 \
  -e WORDPRESS_DB_NAME=wordpress_db \
  -e WORDPRESS_DB_USER=jovanie \
  -e WORDPRESS_DB_PASSWORD=root \
  wordpress:latest
```

Après le redémarrage, l'accès à http://localhost:3000 permet de vérifier
que le site et l'article sont toujours présents. Cela démontre que les
données stockées dans les volumes ont été conservées malgré la
suppression des conteneurs.

## 5. Niveau 2 -- Engineer : image personnalisée et configuration

### 5.1 Externalisation des variables d'environnement

Les paramètres de connexion sont regroupés dans un fichier `.env`. Ce
fichier contient des informations sensibles et ne doit pas être envoyé
sur GitHub.

Exemple de structure utilisée pendant le TP :

``` dotenv
MYSQL_ROOT_PASSWORD=VOTRE_MOT_DE_PASSE_ROOT
MYSQL_DATABASE=wordpress_db
MYSQL_USER=jovanie
MYSQL_PASSWORD=VOTRE_MOT_DE_PASSE
WORDPRESS_DB_HOST=mysql-db:3306
WORDPRESS_DB_NAME=wordpress_db
WORDPRESS_DB_USER=jovanie
WORDPRESS_DB_PASSWORD=VOTRE_MOT_DE_PASSE
```

Le fichier `.gitignore` contient :

``` gitignore
.env
```

Un fichier `.env.example` est fourni dans le dépôt afin de présenter les
variables nécessaires sans publier les vrais secrets.

### 5.2 Création du Dockerfile

Le Dockerfile part de l'image officielle WordPress et ajoute un contrôle
de santé HTTP :

``` dockerfile
FROM wordpress:latest

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

Construction de l'image :

``` bash
docker build -t custom-wordpress:1.0 .
docker images
```

Le contrôle `HEALTHCHECK` permet à Docker d'évaluer périodiquement si le
service web répond correctement.

### 5.3 Démarrage avec fichier d'environnement et limite mémoire

``` bash
docker run -d \
  --name mysql-db \
  --network wp-network \
  --restart unless-stopped \
  --env-file .env \
  -v mysql_data:/var/lib/mysql \
  mysql:8.0

docker run -d \
  --name wordpress-app \
  --network wp-network \
  --restart unless-stopped \
  --memory="512m" \
  --env-file .env \
  -p 3000:80 \
  -v wp_data:/var/www/html \
  custom-wordpress:1.0
```

Vérifications :

``` bash
docker ps
docker stats --no-stream
```

La configuration impose une limite mémoire de 512 Mo au conteneur
WordPress. Le statut de santé doit être vérifié dans la colonne `STATUS`
de `docker ps` après le délai de démarrage.

### 5.4 Inspection du réseau

``` bash
docker network inspect wp-network
```

La sortie permet de vérifier que les conteneurs sont connectés au réseau
et d'observer leurs adresses IP internes.

## 6. Niveau 3 -- Architect : orchestration avec Docker Compose

Le fichier `docker-compose.yml` décrit les trois services, les volumes,
le réseau, les contrôles de santé et les ports publiés.

### 6.1 Fichier docker-compose.yml

``` yaml
services:
  db:
    image: mysql:8.0
    container_name: mysql-db
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - wp-network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p$$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 5

  wordpress:
    build: .
    image: custom-wordpress:1.0
    container_name: wordpress-app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "3000:80"
    env_file:
      - .env
    volumes:
      - wp_data:/var/www/html
    deploy:
      resources:
        limits:
          memory: 512M
    networks:
      - wp-network

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin-app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
    networks:
      - wp-network

volumes:
  mysql_data:
  wp_data:

networks:
  wp-network:
    driver: bridge
```

### 6.2 Démarrage et vérification de la stack

``` bash
docker compose up -d --build
docker compose ps
```

Le service WordPress et phpMyAdmin attendent que le service `db` soit
déclaré sain par son `healthcheck`. Aucun port MySQL n'est publié sur
l'hôte.

### 6.3 Vérification de phpMyAdmin

Ouvrir http://localhost:8081, puis se connecter avec l'utilisateur MySQL
défini dans `.env`. La base `wordpress_db` et ses tables doivent être
visibles.

### 6.4 Vérification de WordPress

Ouvrir http://localhost:3000 et vérifier que le site fonctionne et que
l'article publié précédemment est toujours présent.

### 6.5 Arrêt de l'infrastructure

``` bash
docker compose down
```

Cette commande arrête et supprime les conteneurs ainsi que le réseau
créé par Compose. Les volumes nommés sont conservés, car l'option `-v`
n'est pas utilisée.

## 7. Erreur rencontrée et résolution

### Erreur : impossible d'établir la connexion à la base de données

**Symptôme :** lors du premier accès à WordPress, le navigateur affiche
le message indiquant une erreur de connexion à la base de données.

**Cause identifiée :** les identifiants utilisateur définis dans les
deux conteneurs ne correspondaient pas. MySQL avait été initialisé avec
`MYSQL_USER=jovanie`, tandis que WordPress tentait de se connecter avec
`WORDPRESS_DB_USER=jovanie1`. L'utilisateur demandé par WordPress
n'existait donc pas dans MySQL.

**Correction appliquée :** le conteneur WordPress a été supprimé puis
recréé avec le même nom d'utilisateur que celui déclaré dans MySQL
(`jovanie`) et le mot de passe correspondant.

``` bash
docker stop wordpress-app
docker rm wordpress-app

docker run -d \
  --name wordpress-app \
  --network wp-network \
  -p 3000:80 \
  -v wp_data:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql-db:3306 \
  -e WORDPRESS_DB_NAME=wordpress_db \
  -e WORDPRESS_DB_USER=jovanie \
  -e WORDPRESS_DB_PASSWORD=root \
  wordpress:latest
```

**Résultat :** WordPress a ensuite pu communiquer avec MySQL et
l'assistant d'installation s'est affiché.

Cette erreur illustre l'importance de vérifier la cohérence des
variables de connexion entre les services.

## 8. Structure du dépôt

La structure attendue du projet est la suivante :

``` text
TP-DOCKER/
├── README.md
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
└── screenshots/
    ├── image01.png
    ├── image02.png
    ├── ...
    └── image28.png
```

Les noms `image01.png` à `image28.png` sont des noms de référence
correspondant à l'extraction des images du document Word. Vérifier les
extensions et les noms réels dans `screenshots/` avant de publier le
dépôt. Si les fichiers ont d'autres noms, adapter les liens de la
galerie ci-dessous.

## 9. Captures d'écran et preuves

Les images ci-dessous sont référencées par leur nom de fichier. Il faut
vérifier leur correspondance avec les étapes du TP et remplacer les
légendes génériques par des descriptions précises si l'ordre des images
extraites du document Word est différent.

### Galerie des captures

  Preuve       Image
  ------------ ----------------------------------------
  Capture 01   ![Capture 01](screenshots/image01.png)
  Capture 02   ![Capture 02](screenshots/image02.png)
  Capture 03   ![Capture 03](screenshots/image03.png)
  Capture 04   ![Capture 04](screenshots/image04.png)
  Capture 05   ![Capture 05](screenshots/image05.png)
  Capture 06   ![Capture 06](screenshots/image06.png)
  Capture 07   ![Capture 07](screenshots/image07.png)
  Capture 08   ![Capture 08](screenshots/image08.png)
  Capture 09   ![Capture 09](screenshots/image09.png)
  Capture 10   ![Capture 10](screenshots/image10.png)
  Capture 11   ![Capture 11](screenshots/image11.png)
  Capture 12   ![Capture 12](screenshots/image12.png)
  Capture 13   ![Capture 13](screenshots/image13.png)
  Capture 14   ![Capture 14](screenshots/image14.png)
  Capture 15   ![Capture 15](screenshots/image15.png)
  Capture 16   ![Capture 16](screenshots/image16.png)
  Capture 17   ![Capture 17](screenshots/image17.png)
  Capture 18   ![Capture 18](screenshots/image18.png)
  Capture 19   ![Capture 19](screenshots/image19.png)
  Capture 20   ![Capture 20](screenshots/image20.png)
  Capture 21   ![Capture 21](screenshots/image21.png)
  Capture 22   ![Capture 22](screenshots/image22.png)
  Capture 23   ![Capture 23](screenshots/image23.png)
  Capture 24   ![Capture 24](screenshots/image24.png)
  Capture 25   ![Capture 25](screenshots/image25.png)
  Capture 26   ![Capture 26](screenshots/image26.png)
  Capture 27   ![Capture 27](screenshots/image27.png)
  Capture 28   ![Capture 28](screenshots/image28.png)

## 10. Préparation et publication sur GitHub

### Vérifier les fichiers avant le commit

Depuis le dossier du projet :

``` bash
cd ~/tp-docker-wordpress
git status
```

Vérifier que `.env` n'est pas ajouté au dépôt. Le fichier
`.env.example`, le Dockerfile, le fichier Compose, le README et les
captures doivent être présents.

Si le dépôt Git n'a pas encore été initialisé :

``` bash
git init
git branch -M main
git add .
git status
```

Puis créer le commit et configurer le dépôt distant :

``` bash
git commit -m "docs: documentation complète du TP Docker"
git remote add origin https://github.com/tkjovani/TP-DOCKER.git
git push -u origin main
```

Si `origin` existe déjà, ne pas refaire `git remote add origin`.
Vérifier l'adresse avec :

``` bash
git remote -v
```

Après le push, ouvrir le dépôt et contrôler que le README s'affiche
correctement et que les images de `screenshots/` sont visibles :

https://github.com/tkjovani/TP-DOCKER

### Contrôle de sécurité avant publication

-   Ne jamais publier le fichier `.env`.
-   Ne pas inclure de mots de passe réels dans le README, les captures
    ou les fichiers suivis par Git.
-   Vérifier les captures pour masquer les informations personnelles ou
    secrets qui pourraient y apparaître.
-   Vérifier que les noms des images dans le README correspondent
    exactement aux fichiers présents dans `screenshots/`.

## 11. Conclusion

Ce TP a permis de mettre en pratique plusieurs notions essentielles de
Docker : création de réseaux et de volumes, exécution de conteneurs,
persistance des données, construction d'une image personnalisée,
contrôle de santé, gestion des variables d'environnement, limitation des
ressources et orchestration avec Docker Compose.
