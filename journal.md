\# Journal TP 05



\## Étape 3

\- Prédiction : je lirai \[origin/main], la branche distante que suit ma branche main.

\- Résultat : confirmé.



git remote -v

origin  https://github.com/Cedricboa/demo-git-adou.git (fetch)

origin  https://github.com/Cedricboa/demo-git-adou.git (push)



git branch -vv

\* main 3e2cc99 \[origin/main] Complète le journal du TP 04

## Étape 7

\- 12h05 Prédiction : avance rapide (fast-forward), je n'ai aucun commit local en plus.

\- Résultat : Fast-forward, confirmé.

Updating 6424111..55d55ea

Fast-forward

&#x20;README.md | 1 +



\## Étape 8

\- Prédiction : après git fetch, le nouveau commit sera sur origin/main mais pas encore sur main (fetch télécharge sans fusionner).

* Résultat : confirmé, a3d92de est sur origin/main, main est resté sur 55d55ea.

\* a3d92de (origin/main, origin/HEAD) Add second line modification to README

\* 55d55ea (HEAD -> main) Update README.md

\* 6424111 Ajoute le README et le journal

## Étape 11 - rejet du push après amend

&#x20;! \[rejected]        main -> main (non-fast-forward)

error: failed to push some refs to 'https://github.com/Cedricboa/demo-git-adou.git'

hint: Updates were rejected because the tip of your current branch is behind

hint: its remote counterpart. ...



\## Étape 13

\- 12h30 Prédiction : --force-with-lease va REFUSER, car mon origin/main (X) ne correspond plus à GitHub (B1).

* Résultat : confirmé, refus.

&#x20;! \[rejected]        main -> main (stale info)

error: failed to push some refs to 'https://github.com/Cedricboa/demo-git-adou.git'

## Étape 14

\- Si je relançais --force-with-lease maintenant, le bail correspondrait (origin/main = B1 = GitHub) et B1 serait effacé.
## Étape 15

warning: skipped previously applied commit a5bbe2a

Successfully rebased and updated refs/heads/main.

git push -> Everything up-to-date

\- Git a sauté X' (même changement que X, déjà sur GitHub) : la correction du message est perdue. Il fallait faire l'amend à l'étape 10, AVANT le push de X.
## Étape 18

\- Commit : https://github.com/Cedricboa/demo-git-adou/commit/2d37f00

\- Issue : https://github.com/Cedricboa/demo-git-adou/issues/1

