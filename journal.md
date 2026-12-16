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
- Résultat : confirmé, a3d92de est sur origin/main, main est resté sur 55d55ea.

\* a3d92de (origin/main, origin/HEAD) Add second line modification to README

\* 55d55ea (HEAD -> main) Update README.md

\* 6424111 Ajoute le README et le journal

