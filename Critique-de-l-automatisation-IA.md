# Critique de l'automatisation IA

## Périmètre automatisé

L'automatisation mise en place utilise **GitHub Models** dans un workflow GitHub Actions (`triage-issues.yml`) afin de proposer un résumé, une suggestion de label et des pistes de vérification lors de l'ouverture d'une issue.

## Limites et risques

- **Hallucinations et faux positifs** : un modèle de langage peut mal interpréter une description ambiguë ou proposer un label inexact.
- **Dépendance externe et latence** : l'appel API peut échouer ou être limité en quota ; le workflow doit donc dégrader proprement sans bloquer l'équipe.
- **Sécurité et confidentialité** : éviter d'envoyer des secrets, tokens ou données sensibles dans les prompts.
- **Responsabilité humaine** : l'IA ne décide pas seule de la fermeture d'une issue ni de la validation d'une PR ; la revue humaine et les tests (`pytest`, `ruff check .`) restent indispensables.

## Bonnes pratiques retenues

- Garder l'IA au rôle d'**aide à la lecture et au triage**, jamais en décisionnaire final.
- Toujours vérifier les résultats générés et signaler l'usage de l'IA lorsque demandé dans les Pull Requests.
