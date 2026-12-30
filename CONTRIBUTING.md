# Travailler sur les projets OuiAgence

Ces règles valent pour tous les dépôts de l'organisation. Ce qui est propre à un projet (l'installer,
le lancer, ce qui reste à faire) est écrit dans son README.

## Noms des dépôts

`famille-nom`, en minuscules avec des tirets.

| Famille | Contient |
| --- | --- |
| `app-` | une application avec une interface |
| `api-` | un service sans interface |
| `wp-` | une extension WordPress |
| `site-` | un site |
| `tool-` | un outil interne |
| `template-` | un modèle de dépôt |

## Avant de commencer

Lire le README du projet et le lancer en local.

## Branches

Une seule branche permanente : `main`. On n'y travaille jamais directement. Une branche par sujet,
nommée `type/sujet-court` : `feat/export-pdf`, `fix/connexion-mobile`.

`main` rassemble ce qui est terminé, et le tag de version décide de la mise en production. On ne
fusionne donc dans `main` que du travail fini.

## Commits

`type(portée): description`, en français, au présent (sauf messages automatiques). La portée est la partie touchée ; elle est
facultative.

| Type | Quand |
| --- | --- |
| `feat` | nouveauté |
| `fix` | réparation |
| `refactor` | code réorganisé, même comportement |
| `test` | tests |
| `docs` | documentation |
| `ci` | chaîne automatique |
| `chore` | entretien |

## Pull requests

- Un seul sujet par pull request.
- Remplir le modèle : quoi, pourquoi, comment c'est vérifié.
- Les contrôles du projet passent sur le poste avant de pousser, puis dans la CI.
- L'auteur fusionne quand la CI est verte. Ce qui touche à la production est d'abord relu par un
  responsable.
- Supprimer la branche après la fusion.

## Changelog

Chaque dépôt a un `CHANGELOG.md`. Chaque pull request y ajoute sa ligne, sous Ajouté, Modifié, Corrigé
ou Retiré. On écrit ce qui change pour qui utilise, maintient ou dépanne le projet.

- Projet avec des versions : les lignes vont sous « Non publié ». À la publication, ce titre devient
  le numéro et la date.
- Projet sans version : les lignes vont sous la date du changement.
- Les mises à jour de dépendances ne remplissent pas le changelog dans leur pull request : on les note
  au moment de publier la version.

## Versions

`MAJEUR.MINEUR.CORRECTIF`.

| Numéro | Quand |
| --- | --- |
| Correctif | on répare |
| Mineur | nouveauté |
| Majeur | action manuelle nécessaire, ou retour arrière impossible |

- On ne tague que `main`, avec une CI verte : `v1.2.0`.
- Un tag publié ne se déplace pas et ne se supprime pas. En cas d'erreur, on publie une nouvelle
  version.

## Dépendances (Dependabot)

| Cas | Quand | Comment |
| --- | --- | --- |
| Faille critique ou élevée | sous quelques jours | corriger, publier une version, déployer |
| Faille moyenne ou faible, petites mises à jour groupées | une fois par mois | fusionner si la CI est verte |
| Version majeure | une par une | lire les notes, essayer en local, ou refuser |

- On ne fusionne jamais avec une CI rouge.
- Fusionner ne corrige pas la production : il faut publier une version et la déployer.
- `@types/node` suit la version de Node du projet.
- Pour refuser une majeure, commenter la pull request : `@dependabot ignore this major version`.

## Ce que contient un dépôt

- `README.md`, dans cet ordre : présentation, lancer en local, ajouter ou corriger, base de données
  (s'il y en a une), publier et déployer, reste à faire, documentation.
- `CHANGELOG.md`
- `.env.example` sans aucune valeur réelle, si le projet lit des variables.
- Une CI qui vérifie chaque pull request.
- Dependabot.
- Pour un projet JavaScript : les commandes `npm run lint`, `npm run check` et `npm test`.

Les actions utilisées dans la CI viennent de GitHub ou de l'organisation, et sont désignées par leur
SHA.

## Secrets

- Aucun mot de passe, jeton, clé ou fichier `.env` dans Git, même dans un dépôt privé.
- Un secret poussé par erreur est considéré comme public : le remplacer d'abord, puis prévenir un
  responsable. Le retirer de l'historique ne suffit pas.
