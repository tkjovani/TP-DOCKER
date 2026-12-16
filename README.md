# Déploiement d'une stack WordPress, MySQL et phpMyAdmin avec Docker

**Travail pratique — Docker | Niveaux Novice, Engineer et Architect**  
**Environnement :** Windows, WSL2 et Ubuntu  
**Dépôt GitHub :** [https://github.com/tkjovani/TP-DOCKER](https://github.com/tkjovani/TP-DOCKER)

---

## 1. Présentation du projet

Ce projet consiste à déployer une application WordPress reposant sur une base de données MySQL, puis à faire évoluer progressivement l'infrastructure avec les fonctionnalités de Docker.

Le travail est organisé en trois niveaux :
* **Novice :** création manuelle du réseau, des volumes et des conteneurs avec `docker run`, puis vérification de la persistance des données.
* **Engineer :** création d'une image WordPress personnalisée, externalisation des variables d'environnement, contrôle de santé et limitation de la mémoire.
* **Architect :** orchestration de l'ensemble des services avec Docker Compose et ajout de phpMyAdmin.

L'objectif est également de conserver des preuves des manipulations, d'expliquer les erreurs rencontrées et de versionner les fichiers du projet sur GitHub.

---

## 2. Environnement et technologies

| Élément | Utilisation |
| :--- | :--- |
| **Windows + WSL2 Ubuntu** | Environnement de travail |
| **Docker** | Création et exécution des conteneurs |
| **Docker Compose v2** | Orchestration multi-conteneurs |
| **WordPress** | Application web |
| **MySQL 8.0** | Base de données |
| **phpMyAdmin** | Administration de MySQL |
| **Git et GitHub** | Gestion de versions et partage du projet |

### Prérequis
* Docker doit être installé et démarré.
* Ubuntu doit être accessible depuis WSL2.
* Les commandes `docker --version` et `docker compose version` doivent fonctionner.
* Les ports locaux `3000` et `8081` doivent être disponibles.

**Vérification :**
```bash
docker --version
docker compose version
docker ps