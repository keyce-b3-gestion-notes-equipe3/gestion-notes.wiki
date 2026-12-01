# Conventions de l'équipe

## Branches (GitFlow)

- `main` : versions publiées taguées `vX.Y.Z` (pas de push direct).
- `develop` : branche d'intégration (pas de push direct).
- `feature/<n°>-<sujet>` et `fix/<n°>-<sujet>` : créées depuis `develop`.
- `release/X.Y.Z` : préparation d'une version.
- `hotfix/X.Y.Z` : correctif en production, créé depuis `main`.

## Commits et Pull Requests

- Format des commits : `type(portée): description` (un commit = une modification logique).
- Nettoyer l'historique avant revue avec `git rebase -i develop` (pas de commits `wip` ou `correction typo`).
- Cibler `develop` et inclure `Closes #<numéro>` dans la PR, avec revue constructive et CI verte.
