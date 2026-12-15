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

