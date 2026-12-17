<div align="center">

# Todo CI/CD App

**Application React de gestion de tâches, conteneurisée avec Docker et livrée par un pipeline GitHub Actions avec versionnement automatique**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Jest](https://img.shields.io/badge/Tests-Jest_%2B_RTL-C21325?logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-alpine-009639?logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

<br>

<img src="docs/screenshots/liste-taches.jpg" alt="Liste de tâches avec une tâche terminée" width="100%">

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Installation et lancement](#installation-et-lancement)
- [Pipeline CI/CD](#pipeline-cicd)
- [Structure du projet](#structure-du-projet)
- [Auteur](#auteur)

---

## Présentation

Ce projet sert de support à une chaîne DevOps complète autour d’une petite application React : tests unitaires, build Docker multi-stage servi par Nginx, publication sur Docker Hub et numéro de version incrémenté à chaque push sur `main`.

---

## Aperçu

| Liste vide | Tâches en cours et terminées |
| :---: | :---: |
| <img src="docs/screenshots/accueil-vide.jpg" alt="Application sans tâche" width="100%"> | <img src="docs/screenshots/liste-taches.jpg" alt="Liste de trois tâches" width="100%"> |

---

## Fonctionnalités

- Ajout d’une tâche avec le bouton **Ajouter** ou la touche Entrée.
- Case à cocher pour marquer une tâche comme terminée (texte barré).
- Suppression d’une tâche.
- Compteur du total et des tâches terminées.
- 4 tests unitaires (affichage du titre, champ de saisie, ajout d’une tâche, message de liste vide).

---

## Stack technique

| Domaine | Outils |
| --- | --- |
| Application | React 19, Create React App (`react-scripts` 5) |
| Tests | Jest, React Testing Library |
| Conteneur | Docker multi-stage (Node 18 Alpine → Nginx Alpine), Docker Compose |
| CI/CD | GitHub Actions, Docker Buildx, Docker Hub |
| Déploiement local | Script PowerShell `deploy.ps1` |

---

## Installation et lancement

### Avec Node.js

**Prérequis :** Node.js 18 ou plus récent.

```bash
git clone https://github.com/JENNAH-IMAD/todo-cicd-app.git
cd todo-cicd-app
npm install
npm start
```

L’application est disponible sur **http://localhost:3000**.

Lancer les tests :

```bash
npm test -- --watchAll=false
```

### Avec Docker Compose

```bash
docker compose up -d --build
```

L’application est servie par Nginx sur **http://localhost:8060**. Pour l’arrêter : `docker compose down`.

### Depuis l’image Docker Hub

```bash
docker run -d -p 8060:80 --name todo-app bluekayn11/todocicd:latest
```

### Script PowerShell (Windows)

`deploy.ps1` nettoie les anciens conteneurs et images, récupère la version de `version.txt`, télécharge l’image correspondante et lance le conteneur sur le port 8060.

```powershell
./deploy.ps1
```

---

## Pipeline CI/CD

Le workflow `.github/workflows/ci-cd.yml` se déclenche sur chaque push ou pull request vers `main`, ou manuellement.

```mermaid
flowchart LR
    A[Push sur main] --> B[Tests Jest<br>+ couverture]
    B --> C[Version +1<br>version.txt]
    C --> D[Build Docker<br>Buildx]
    D --> E[Push Docker Hub<br>vN et latest]
    E --> F[Tag Git vN]
    F --> G[Résumé du déploiement]
```

| Job | Étapes |
| --- | --- |
| **Tests unitaires** | `npm ci`, `npm test` avec couverture, rapport publié en artefact |
| **Build Docker avec versioning** | Lecture et incrément de `version.txt`, commit du nouveau numéro, build et push de `bluekayn11/todocicd:vN` et `:latest`, création du tag Git `vN` |
| **Déploiement** | Affiche l’image publiée et la commande `docker run` à utiliser |

**Secrets à configurer** dans le dépôt : `DOCKER_USERNAME` et `DOCKER_PASSWORD` (jeton d’accès Docker Hub).

---

## Structure du projet

```text
todo-cicd-app/
├── .github/workflows/ci-cd.yml  # Pipeline tests → build → push → tag
├── public/                      # index.html, manifest
├── src/
│   ├── App.js                   # Composant principal de la liste
│   ├── App.css                  # Styles
│   └── App.test.js              # Tests unitaires
├── Dockerfile                   # Build Node puis service Nginx
├── docker-compose.yml           # Conteneur local sur le port 8060
├── deploy.ps1                   # Déploiement local versionné
└── version.txt                  # Numéro de version courant
```

---

## Auteur

**Imad Jennah** · [GitHub](https://github.com/JENNAH-IMAD) · [LinkedIn](https://www.linkedin.com/in/imad-jennah/)
