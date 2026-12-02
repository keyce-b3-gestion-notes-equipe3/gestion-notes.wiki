# Journal des incidents

## Incidents rencontrés et résolus

- **Dépôt wiki non trouvé au premier clone** : résolu en initialisant la page d'accueil du wiki sur GitHub avant de cloner en local.
- **Moyenne sur liste vide (`ZeroDivisionError`)** : résolu en levant une `ValueError` explicite et en affichant un avertissement dans la CLI.
- **Qualité du code** : contrôlée avec `pytest` et `ruff check .` avant chaque commit.

## Hotfix 1.0.1

- **Bug des ex aequo relevé en revue de la PR #27.** Le tri ne tenait compte ni de la casse ni des accents (« Zoé », « alice », « Émile »). Corrigé dans le hotfix 1.0.1, avec des tests pour le classement par moyenne et par nom.
- **Tag `v1.0.1` posé trop tôt.** Le tag avait été créé sur le commit de la v1.0.0, avant le correctif. Le garde-fou de `release.yml` a bloqué la release, car le tag ne correspondait pas à la version de `pyproject.toml` (1.0.0). Le tag a été supprimé, puis reposé sur le commit de fusion du hotfix.
- **Brouillon de release en double.** Une release `v1.0.1` en brouillon est restée après la publication. Elle a été supprimée après vérification que la release publiée contenait bien le wheel et le tarball.
- **PR de rapatriement vide.** La PR #44 (main vers develop) a été ouverte avant le vrai hotfix, sans aucun commit. Elle a été fusionnée sans contenu. Le rapatriement a ensuite été vérifié avec `git merge-base --is-ancestor main origin/develop`.
