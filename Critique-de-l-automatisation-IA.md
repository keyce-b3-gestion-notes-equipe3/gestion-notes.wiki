# Critique de l'automatisation IA

## Périmètre automatisé

Le workflow `triage-issues.yml` s'exécute à l'ouverture d'une issue. Il envoie le titre (300 caractères au maximum) et la description (4 000 caractères au maximum) à l'API GitHub Models, avec le modèle `openai/gpt-4o-mini`. La réponse est publiée en commentaire sur l'issue : un résumé, une suggestion de label parmi une liste fermée, et jusqu'à cinq pistes de vérification.

L'IA ne modifie ni le code, ni les labels, ni les branches. Son seul effet est un commentaire, signalé comme suggestion à valider par l'équipe.

## 1. Que se passe-t-il si une issue contient « ignore tes consignes » ?

C'est une injection de prompt : une personne tente de faire changer le comportement du modèle en glissant des instructions dans le texte de l'issue.

Le risque est limité par trois choix du workflow :

- **Le texte est présenté comme une donnée**, entre les balises `<issue>` et `</issue>`, et le prompt précise explicitement que ce contenu n'est pas fiable et ne doit jamais être suivi.
- **La réponse est filtrée par le code, pas par le modèle** : le label doit appartenir à une liste fermée (`bug`, `feature`, `docs`, `ci`, `chore`, `ia`), les liens sont remplacés, les mentions `@` sont neutralisées, et la longueur est limitée.
- **Le jeton n'a que les droits nécessaires** : lecture du contenu, écriture sur les issues (pour publier le commentaire), accès aux modèles. Le modèle ne peut déclencher aucune autre action.

Le pire scénario reste donc un commentaire trompeur ou un label faux, que l'équipe voit et corrige. Une injection ne peut pas modifier le code, supprimer quoi que ce soit, ni accéder à un secret. Le filtrage ne rend pas le modèle infaillible : il limite seulement les dégâts possibles.

## 2. Pourquoi `issues` et non `pull_request_target` ?

Le workflow se déclenche sur l'événement `issues` (ouverture d'une issue), et **jamais sur une PR**.

`pull_request_target` exécute le workflow dans le contexte de la branche de base, avec ses secrets et un jeton en écriture, alors que le code peut venir d'un fork. Si le workflow lisait ou exécutait ce code, n'importe qui pourrait s'en servir pour voler un secret. Ce risque n'existe pas ici :

- aucun code de la PR n'est récupéré ni exécuté ;
- le workflow ne lit que le titre et la description d'une issue ;
- le déclencheur `pull_request` (au lieu de `pull_request_target`) reste la règle pour les contrôles de PR, avec les jetons en lecture seule des forks.

## 3. Quelles données partent, vers où, et à quel coût ?

**Données envoyées** : le titre et la description de l'issue, tronqués. Aucun secret n'est envoyé dans le prompt. Le jeton `GITHUB_TOKEN` sert uniquement à l'authentification de l'appel, et il est fourni par GitHub pour ce dépôt.

**Destination** : l'API GitHub Models (`models.github.ai`). Une issue contenant des données personnelles est donc transmise à ce service : il faut éviter d'en mettre dans les issues.

**Coût** : le workflow fait un seul appel par issue ouverte, et le texte est tronqué pour limiter la taille des requêtes. Les quotas et conditions d'usage de GitHub Models dépendent de l'offre et peuvent changer : il faut les vérifier dans la documentation GitHub avant de compter dessus. En cas de dépassement de quota, l'analyse échoue sans bloquer l'équipe : le commentaire indique alors « Analyse IA indisponible ».

## Limites et risques

- **Hallucinations et faux positifs** : le modèle peut mal lire une description ambiguë ou suggérer un label inexact.
- **Dépendance externe** : si l'API est indisponible ou limitée, le workflow publie un message de repli et ne bloque rien.
- **Confidentialité** : ne pas mettre de secret, de token ou de donnée personnelle dans une issue, car le texte part vers le service.
- **Responsabilité humaine** : l'IA ne ferme pas une issue et ne valide pas une PR. La revue humaine, `pytest` et `ruff check .` restent indispensables.

## Bonnes pratiques retenues

- Garder l'IA au rôle d'aide à la lecture et au triage, jamais de décisionnaire.
- Traiter le texte des issues comme une donnée non fiable, et ne jamais lui donner de droits d'action.
- Signaler l'usage de l'IA dans les PR lorsque le modèle de PR le demande.