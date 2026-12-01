# Installation et prise en main

## Prérequis

- Python 3 et `pip`
- Git et GitHub CLI (`gh`)

## Installation de l'environnement

```bash
python -m venv .venv
# Windows (Git Bash) :
source .venv/Scripts/activate
# Linux / macOS :
source .venv/bin/activate

pip install -e ".[dev]"
```

## Identité Git et hooks partagés

```bash
git config user.name "Prénom Nom"
git config user.email "adresse-verifiee@exemple.com"
git config core.hooksPath .githooks
```

## Vérifications

```bash
python -m gestion_notes donnees/exemple.csv
pytest
ruff check .
```
