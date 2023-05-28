Afin de travailler efficacement et éviter les conflits, nous allons regrouper ici les choix de process réalisés

## Un épic une feature
On va utiliser les épics comme des features, et les taches présentes dans les épics seront les tâches à réaliser pour avoir la feature.
Chaque tâche pourra avoir des sous-tache si besoin

## Séparer les taches front des tâches back
On va séparer les repositories git des back et front afin de gagner en lisibilité,
il faudra donc qu'on sépare les tâches front et back également.
D'autant plus qu'une feature aura besoin de plusieurs modifications back, et plusieurs modifications front, sûrement testable individuellement

## Créer une branche par tâche
Afin de faciliter les reviews, les branches seront créées pour chaque tâche, on aura également un raccourci vers la branche sur JIRA.

## Essayer d'associer les tickets autant que possible
Il se peut qu'une tâche en bloque une autre, dans ce cas, il est important d'associer les tickets entre eux (exemple tache A dépend de tache B)

## Types de tâches

* Tâche
* Test
* Bug
* Story

