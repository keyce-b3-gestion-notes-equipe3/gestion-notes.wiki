# Journal des incidents

## Incidents rencontrés et résolus

- **Dépôt wiki non trouvé au premier clone** : résolu en initialisant la page d'accueil du wiki sur GitHub avant de cloner en local.
- **Moyenne sur liste vide (`ZeroDivisionError`)** : résolu en levant une `ValueError` explicite et en affichant un avertissement dans la CLI.
- **Qualité du code** : contrôlée avec `pytest` et `ruff check .` avant chaque commit.
