# Changelog

Toutes les modifications importantes du projet sont notées ici.
Format des versions : `vMAJEUR.MINEUR.CORRECTIF` (exemple : v1.0.0).

- *MAJEUR* : changement important qui casse la compatibilité
- *MINEUR* : nouvelle fonctionnalité
- *CORRECTIF* : correction de bug

## [Non publié]
### Ajouté
- README.md : documentation du projet
- CHANGELOG.md : historique des versions
- docs/architecture.md : schéma des pipelines et des branches
- Nouveau test dans le smoke test (POST /tasks)

## [v1.0.0]
### Ajouté
- API To-Do Flask : routes /health, /tasks (GET, POST), /tasks/<id>/done
- Script smoke_test.py qui affiche PASSED ou FAILED
- Dockerfile multi-stage (image légère python:slim)
- Pipeline 1 : Build & Smoke sur Pull Request vers dev
- Pipeline 2 : Build complet sur push dans dev
- Pipeline 3 : Build versionné sur tag vX.Y.Z
- Builds parallèles Python 3.12 et 3.13
- Archivage des artefacts : logs de build, résultats smoke, rapport de pipeline