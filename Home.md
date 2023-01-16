Welcome to the teaching-git wiki!


## Plan

### Introduction

* **Introduction** : expliquer comment ce cours s'articule autours de git et github, qu'elle est sa place dans le cursus des étudiants, avec quels autres cours il interagi et pourquoi on en a besoin.

* **Historique** : faire un bref point pour expliquer comment on faisait avant git, expliquer pourquoi un dropbox ou un FTP ne répondent pas aux besoins, identifier certains problèmes. Montrer comment s'échanger des diffs par email est mieux, corrige certains problèmes identifiés mais n'est pas idéal. Au final montrer le combo git/github, comment ensemble ils peuvent répondre à la plupart des problèmes.

### Git in the small

* **Introduction à git** : faire en sorte qu'ils aient tous git installé sur leur machine, montrer les commandes `git init`, `git status`, `git log`, `git add`, `git commit`. Construire un petit repo avec quelques commits, leur but est alors répliquer le repo. Le `git log` est affiché au projecteur et ils peuvent utiliser <https://meldmerge.org/> pour faire la diff entre le `git log` attendu et ce qu'ils ont. Immédiatement montrer en parallèle le `git log` et un diagramme.

* **Branches** : Montrer les commandes `git branch` et `git switch`, à nouveau construire avec eux un repo où il y aura plusieurs branches. À nouveau leur but est de répliquer le git log, cette fois-ci il y a 1 git log par branche. À nouveau accompagner chaque git log d'un diagramme. Construire avec eux un diagramme où toutes les branches sont représentées en même temps.

Ne pas encore montrer la fusion des branches.

### Git in the large

* **Introduction à github** : Montrer un flux classique : cloner le projet, créer une issue, faire une branche en local, développer, commiter (montrer que la branche en local n'existe pas encore sur github), push la branche (montrer que la branche existe sur github), faire une pull-request, demander une review, faire une review, merger. Montrer que le commit est bien arrivé dans la branche master sur github, montrer que l'issue a été automatique close, montrer que le commit n'est pas encore sur la branche master en local. Utiliser git pull pour récupérer le commit. Profiter du temps restant (si il y en a) pour faire un tour de chaque équipe en dev-web.

* **Méga TP** : Préparer une issue à l'avance (élever un nom au carré), leur demander de proposer une PR qui vient implémenter cette fonctionnalité.

Espérer être arrivé au congé de pâques.

* **Méga boulette** : Sans avoir merge aucune de leur PR, faire un commit sur master "sort the functions by name" pour créer un conflit sur chacune de leurs PR. Montrer le problème sur ma propre PR "square" que j'aurais créé à l'avance. Leur montrer `git rebase`, comment s'en servir pour récupérer les modifications dans sa propre branche, en profiter pour leur montrer comment résoudre des conflits.

Espérer être arrivé au congé de pâques (2)

* **Fusion de branches** : Cours théorique sur la fusion de branches, `git merge`, `git rebase`, `git merge --ff-only`

