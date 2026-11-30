# Architecture du projet devops-todo-api

## 1. Architecture globale

```mermaid
flowchart LR
    DEV[Developpeur] -->|git push / Pull Request| GH[GitHub<br/>Fida140/devops-todo-api]
    GH -->|scan toutes les minutes| J[Jenkins<br/>localhost:8090]
    J -->|docker build| IMG[Image Docker<br/>devops-todo-api]
    IMG -->|docker run| C[Conteneur<br/>API Flask port 5000]
    J -->|python smoke_test.py| C
    J -->|archiveArtifacts| A[Artefacts<br/>logs, smoke, rapport]
```

## 2. Workflow des branches Git

```mermaid
flowchart LR
    F["feature/..."] -->|Pull Request + test Jenkins| D[dev]
    D -->|Pull Request| M["main (protegee)"]
    M -->|git tag vX.Y.Z| T[Version vX.Y.Z]
```

| Branche | Rôle |
|---|---|
| main | Version finale, protégée (modification uniquement par Pull Request) |
| dev | Branche de développement, reçoit les Pull Requests |
| feature/... | Une branche par fonctionnalité |

## 3. Les 3 pipelines Jenkins

| Pipeline | Déclencheur | Fichier |
|---|---|---|
| 1 – Build & Smoke | Ouverture d'une Pull Request vers dev | Jenkinsfile.pr |
| 2 – Build complet | Push sur la branche dev | Jenkinsfile.dev |
| 3 – Build versionné | Création d'un tag vX.Y.Z | Jenkinsfile.release |

## 4. Les stages de chaque pipeline

```mermaid
flowchart LR
    A[Checkout] --> B[Setup] --> C[Build] --> D["Run (Docker)"] --> E[Smoke Test] --> F[Archive Artifacts] --> G[Cleanup]
```

| Stage | Rôle |
|---|---|
| Checkout | Récupère le code depuis GitHub |
| Setup | Vérifie Python et Docker, prépare le dossier reports |
| Build | Construit l'image Docker (Dockerfile multi-stage) |
| Run (Docker) | Lance l'application dans un conteneur |
| Smoke Test | Vérifie que l'API répond : PASSED ou FAILED |
| Archive Artifacts | Archive les logs, les résultats smoke et le rapport |
| Cleanup | Supprime le conteneur et l'image de test |

## 5. Parallélisation par version de Python

```mermaid
flowchart LR
    S[Setup] --> P1[Build + Smoke<br/>Python 3.12]
    S --> P2[Build + Smoke<br/>Python 3.13]
    P1 --> N[Archive Artifacts]
    P2 --> N
```

Les deux builds s'exécutent *en même temps*. Cela vérifie que l'application fonctionne avec les deux versions de Python.