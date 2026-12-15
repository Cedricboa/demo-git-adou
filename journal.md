# Journal TP 04

## Étape 3 - prédiction (13 nov. 2026, 11h30, avant la commande)

Je pense que git merge feature-a NE VA PAS créer de commit de fusion,

parce que main n'a reçu aucun commit depuis la naissance de feature-a :

les deux branches n'ont pas divergé.

Résultat observé :

git merge feature-a

Updating c48cf76..3231432

Fast-forward

 fichier.txt | 1 +

 1 file changed, 1 insertion(+)

git lg

* 3231432 (HEAD -> main, feature-a) Ajoute la ligne 4 depuis feature-a

* c48cf76 Ajoute le fichier initial

Aucun écart avec la prédiction.

## Étape 4 - pourquoi pas de commit de fusion

Parce que main n'avait pas bougé : son commit c48cf76 était déjà un ancêtre

de feature-a. Tout ce que contenait main était donc déjà dans feature-a, il

n'y avait rien à réunir. Git s'est contenté d'avancer le pointeur main

jusqu'à 3231432 : c'est l'avance rapide (fast-forward), et elle ne crée

aucun commit. Après la fusion, main et feature-a pointent sur le même commit.


## Étapes 5 et 6 - fusion forcée avec --no-ff

Sur main, j'ai commité autre.txt (9e92c82) pendant que feature-b avait son propre commit
(d29bdec) : les deux branches ont divergé. Puis `git merge --no-ff feature-b`.

Le commit de fusion 3feb028 a **2 parents** :

```
parent 9e92c8219a80dc687d51ebad4e37e8a13335eeda
parent d29bdec455c35bc186f628258929172a57f553ce
```

Le premier parent est la pointe de main au moment de la fusion, le second celle de feature-b.

## Étape 7 - git lg

(sortie prise après le commit du journal 5398cc8)

```
* 5398cc8 (HEAD -> main) Ajoute le journal du TP 04
*   3feb028 (feature-c) Merge branch 'feature-b'
|\  
| * d29bdec (feature-b) Ajoute la ligne 5 depuis feature-b
* | 9e92c82 Ajoute un fichier de notes sur main
|/  
* 3231432 (feature-a) Ajoute la ligne 4 depuis feature-a
* c48cf76 Ajoute le fichier initial
```

On retrouve la forme visée : main et feature-b se séparent après 3231432 (`|/`),
puis se rejoignent dans le commit de fusion à deux parents (`|\`).

## Étapes 8 et 9 - le conflit

Sur feature-c puis sur main, j'ai modifié la même ligne (ligne 1) avec deux contenus
différents, un commit de chaque côté, puis `git merge feature-c` depuis main.

Message exact de Git :

```
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Contenu de fichier.txt en conflit, marqueurs compris :

```
<<<<<<< HEAD
ligne 1 - version main
=======
ligne 1 - version feature-c
>>>>>>> feature-c
ligne 2
ligne 3
ligne 4 (feature-a)
ligne 5 (feature-b)
```

Entre `<<<<<<< HEAD` et `=======` : la version de main (branche courante).
Entre `=======` et `>>>>>>> feature-c` : la version entrante.

## Étape 10 - résolution

J'ai gardé une version cohérente des deux (`ligne 1 - version main et feature-c`),
supprimé les marqueurs, puis :

```
git add fichier.txt
git commit --no-edit
```

La commande qui termine la fusion est `git commit` (ou `git merge --continue`), après `git add`.
Si on oublie `git add`, Git refuse de committer :

```
error: Committing is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit.
fatal: Exiting because of an unresolved conflict.
U	fichier.txt
```

`git add` sert à marquer le fichier comme résolu (il quitte l'état « both modified »).

## Étape 11 - le graphe final

```
*   e58ba00 (HEAD -> main) Merge branch 'feature-c'
|\  
| * 49e4993 (feature-c) Modifie la ligne 1 depuis feature-c
* | a5cae60 Modifie la ligne 1 depuis main
* | 5398cc8 Ajoute le journal du TP 04
|/  
*   3feb028 Merge branch 'feature-b'
|\  
| * d29bdec (feature-b) Ajoute la ligne 5 depuis feature-b
* | 9e92c82 Ajoute un fichier de notes sur main
|/  
* 3231432 (feature-a) Ajoute la ligne 4 depuis feature-a
* c48cf76 Ajoute le fichier initial
```

Le commit de fusion e58ba00 a deux parents :

```
parent a5cae6082dabe0beb98bc4e688e8ca3235825680
parent 49e499382c5bc6afec05d5afa54ac3c2ecc832e1
```

L'historique montre donc une avance rapide (feature-a) et deux fusions à deux parents
(feature-b et feature-c).
