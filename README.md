# DevOps To-Do API

## 1. Présentation du projet

Ce projet consiste à développer et déployer une API REST de gestion de tâches (To-Do) avec Flask et Docker.

Il s'inscrit dans le cadre d'un projet DevOps visant à appliquer les bonnes pratiques d'intégration et de déploiement d'applications.

## 2. Technologies utilisées

- **Python 3.12** : langage de programmation.
- **Flask** : développement de l'API REST.
- **Docker** : conteneurisation de l'application.
- **Git et GitHub** : gestion du code source et du versionnement.

## 3. Fonctionnalités de l'application

L'API permet de :

- Vérifier l'état de fonctionnement de l'application.
- Consulter la liste des tâches.
- Ajouter une nouvelle tâche.
- Marquer une tâche comme terminée.

## 4. Structure du projet

```text
devops-todo-api/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── smoke_test.py
├── .dockerignore
├── .gitignore
└── README.md
```

## 5. Installation et exécution locale

### Prérequis

- Python 3.12 ou supérieur compatible
- Git
- Docker (pour l'exécution conteneurisée)

### Installation

Cloner le dépôt :

```bash
git clone https://github.com/Fida140/devops-todo-api.git
cd devops-todo-api
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Lancer l'application :

```bash
python app.py
```

L'API sera accessible à l'adresse :

`http://localhost:5000`

## 6. Endpoints de l'API

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/health` | Vérifier l'état de l'application |
| GET | `/tasks` | Récupérer toutes les tâches |
| POST | `/tasks` | Ajouter une tâche |
| PUT | `/tasks/<task_id>/done` | Marquer une tâche comme terminée |

### Exemple de création d'une tâche

Requête :

```json
{
  "title": "Apprendre Docker"
}
```

## 7. Conteneurisation avec Docker

Construire l'image Docker :

```bash
docker build -t devops-todo-api .
```

Lancer le conteneur :

```bash
docker run -d -p 5000:5000 --name todo-api devops-todo-api
```

Vérifier le fonctionnement :

`http://localhost:5000/health`

## 8. Tests

Le projet contient un script `smoke_test.py` destiné aux tests de fonctionnement de l'API.

## 9. Gestion du code source

Le projet utilise Git pour le suivi des modifications et GitHub pour héberger le code source.

Les développements sont organisés à travers des branches dédiées afin de faciliter la collaboration et la gestion des fonctionnalités.

## 10. Auteur

**Fida140**
