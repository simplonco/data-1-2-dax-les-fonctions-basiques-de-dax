---
title: "1.2 DAX - Les fonctions basiques de DAX"
description: "Découvre les fonctions DAX de base : agrégation, itération, arrondi, information, conversion et logique, puis crée un tableau de bord des ventes."
show_toc: true
---

## Introduction

Prêt à découvrir la puissance de DAX ? À la fin de cette ressource, tu seras capable de créer un tableau de bord permettant d'avoir des indicateurs généraux concernant les ventes d'une entreprise.

![](images/dax-basic-final.png)

Mais avant de plonger dans l'action, il est important de comprendre la syntaxe de quelques formules basiques en DAX. C'est parti !

Pour les exemples de cours des formules DAX, nous allons nous référer au schéma du modèle étoile ci-dessous.

![](images/power-bi-star-schema.png)

## Objectifs

- ✅ Maîtriser les fonctions d'agrégation : SUM, AVERAGE, DISTINCTCOUNT et COUNTROWS
- ✅ Utiliser les fonctions d'agrégation itératives : SUMX, AVERAGEX, MINX, MAXX
- ✅ Utiliser les fonctions d'arrondi : ROUND
- ✅ Comprendre les fonctions d'information : ISBLANK et ISNUMBER
- ✅ Manipuler des données avec les fonctions de conversion : FORMAT
- ✅ Mettre en œuvre des fonctions logiques : IF et SWITCH

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.1 DAX - Introduction à DAX"](https://simplonco.github.io/data-1-1-dax-introduction-a-dax/)

## Connaissances théoriques

### Fonctions scalaires

Ce sont les fonctions qui retournent un nombre.

**1. Fonctions d'agrégation**

Il existe plusieurs fonctions d'agrégation, et nous allons découvrir les plus utilisées ensemble.

- La fonction **DISTINCTCOUNT** permet de compter le nombre distinct de valeurs dans une colonne

```dax
// nombre de clients uniques
nombre_client = DISTINCTCOUNT(Customer[customer Name])
```

- De même, la fonction **COUNTROWS** permet de compter le nombre de lignes dans une table

```dax
// nombre de clients
nombre_client = COUNTROWS(Customer)
```

- La fonction **SUM** permet d'additionner les valeurs d'une colonne

```dax
// total des quantités commandées
total_quantity = SUM(Sales[Units])
```

Nous pouvons observer ces calculs sous la forme d'une carte :

![](images/dax-basique-cour1.png)

D'autres fonctions d'agrégation, telles que MIN, MAX, AVERAGE, sont fréquemment utilisées et suivent la même syntaxe que SUM.

**2. Fonctions d'arrondi**

La fonction d'arrondi la plus utilisée en DAX est ROUND.

```dax
//calculer le prix moyen de vente
//l'arrondir à 2 chiffres après la virgule
moyenne_vente = ROUND(AVERAGE(Sales[Cost]), 2)
```

Il existe d'autres fonctions d'arrondi comme FLOOR, CEILING, ROUNDUP...

Nous pouvons observer la différence en affichage entre la moyenne de vente sans et avec arrondi.

![](images/dax-basique-cour2.png)

### Fonctions itératives

À la différence d'une fonction d'agrégation qui s'applique sur une colonne, les fonctions itératives sont utilisées pour appliquer une agrégation sur une expression (formule de calcul).

Les fonctions itératives effectuent des calculs répétitifs sur chaque ligne d'une table. Elles permettent de parcourir les lignes et d'appliquer une expression spécifique.

Un exemple d'une fonction itérative est **SUMX**.

```dax
//calculer le total de chiffre d’affaires
Total_vente =
SUMX (
      Sales,
      Sales[Costs] * Sales[Units]
     )
```

La mesure `Total_vente` est liée à la table des dates par un lien unidirectionnel. Cela permet de filtrer les ventes selon les années et de voir comment elles varient au fil du temps.

![](images/dax-basique-cour3.png)

Pour chaque fonction d'agrégation (**MIN, MAX, AVERAGE...**), nous avons une fonction itérative (**MINX, MAXX, AVERAGEX...**).
{:.alert-info}

### Fonctions d'information

**1. ISBLANK**

Elle vérifie si une valeur est vide et renvoie TRUE si c'est le cas, sinon FALSE.

```dax
// vérifier si total_quantity est vide ou non
check_total_quantity = ISBLANK([total_quantity])
```

Cette fonction est couramment utilisée pour éviter l'affichage de valeurs vides (blank) en les remplaçant par un 0, ce qui rend le visuel plus propre.

![](images/dax-basique-cour4.png)

**2. ISNUMBER**

```dax
// vérifie si total quantity renvoie un nombre
Check_is_number = ISNUMBER([total_quantity])
```

Ainsi, nous pouvons afficher cette mesure pour vérifier que le total des quantités vendues est bien un nombre.

![](images/dax-basique-cour5.png)

La notation `[total_quantity]` veut dire qu'on fait appel à une mesure déjà créée.
{:.alert-info}

Il existe d'autres fonctions d'information comme ISEMPTY, ISERROR, ISTEXT...

### Fonctions de conversion

Elles permettent de changer le type d'une variable ou de formater son affichage. La fonction la plus utilisée est **FORMAT**.

```dax
// convertir le type de la mesure total vente en type currency
total_vente_currency = FORMAT([total_vente], "Currency")
```

Nous pouvons comparer l'affichage avant et après l'application du format pour observer la différence.

![](images/dax-basique-cour7.png)

Il existe d'autres fonctions de conversion : CONVERT, TRUNC, TEXT...

### Fonctions logiques

**1. IF**

En utilisant la mesure `total_quantity`, nous souhaitons catégoriser les ventes :

- "High sales" si `total_quantity` > 100,
- sinon "Low sales".

```dax
classe_vente = IF(
                     [total_quantity] > 100,
                     "High sales",
                     "Low sales"
                  )
```

La mesure `total_quantity` est liée à la table client par un lien unidirectionnel. Cela permet de filtrer les quantités vendues selon les villes des clients. Ci-dessous, nous pouvons observer la variation de la classe de vente en fonction de la ville du client.

![](images/dax-basique-cour9.png)

**2. SWITCH**

Si nous voulons maintenant définir trois classes, l'utilisation de IF devient plus complexe. C'est ici qu'intervient SWITCH, une alternative plus lisible dans ce cas :

```dax
Classe_vente_2 =
SWITCH(
        TRUE(),
        SUM(Sales[Costs]) > 100, "High",
        SUM(Sales[Costs]) >= 50 && SUM(Sales[Costs]) <= 100, "Medium",
        "Low"
)
```

Le `TRUE()` placé en premier dans le SWITCH permet d'évaluer les conditions l'une après l'autre : la première qui est vraie donne le résultat.
{:.alert-info}

Reprenons le dernier visuel, en utilisant les 3 classes définies :

![](images/dax-basique-cour10.png)

## Quiz

{% capture quiz_data %}
[{"question": "Quelle fonction DAX utiliserais-tu pour obtenir le nombre total de produits uniques vendus ?", "options": ["SUM", "AVERAGE", "DISTINCTCOUNT", "COUNTROWS"], "correct": 2}, {"question": "Quelle fonction utiliserais-tu pour calculer la somme des revenus par produit multipliée par la quantité vendue, en parcourant chaque ligne d'une table de ventes ?", "options": ["SUM", "SUMX", "AVERAGEX", "MAXX"], "correct": 1}, {"question": "Si tu as une mesure calculée pour le revenu total, comment arrondis-tu cette valeur à deux chiffres après la virgule ?", "options": ["ROUNDUP([Total_Revenue], 2)", "FLOOR([Total_Revenue], 2)", "ROUND([Total_Revenue], 2)", "CEILING([Total_Revenue], 2)"], "correct": 2}, {"question": "Comment vérifier si la mesure Total_revenue renvoie une valeur vide ?", "options": ["ISTEXT([Total_Revenue])", "ISNUMBER([Total_Revenue])", "ISBLANK([Total_Revenue])", "ISERROR([Total_Revenue])"], "correct": 2}, {"question": "Pour formater un nombre afin qu'il s'affiche en pourcentage, quelle fonction DAX utilises-tu ?", "options": ["FORMAT(Number, \"0.00\")", "FORMAT(Number, \"0.00%\")", "TEXT(Number, \"0.00\")", "CONVERT(Number, \"0.00%\")"], "correct": 1}, {"question": "Quelle fonction DAX permet de renvoyer \"Above Average\" si une valeur est supérieure à la moyenne, sinon \"Below Average\" ?", "options": ["IF", "ISBLANK", "AND", "OR"], "correct": 0}, {"question": "Quelle fonction DAX permet de calculer une moyenne sur une colonne spécifique de données ?", "options": ["SUM", "AVERAGE", "COUNTROWS", "DISTINCTCOUNT"], "correct": 1}, {"question": "Comment utiliserais-tu une fonction DAX pour vérifier si la colonne Sales[Quantity] contient uniquement des valeurs numériques ?", "options": ["ISBLANK(Sales[Quantity])", "ISNUMBER(Sales[Quantity])", "ISTEXT(Sales[Quantity])", "ISERROR(Sales[Quantity])"], "correct": 1}, {"question": "Si tu souhaites additionner les valeurs d'une colonne de revenus et que tu as une table de transactions, quelle fonction utiliserais-tu pour cela ?", "options": ["SUM(Transactions[Revenue])", "COUNTROWS(Transactions[Revenue])", "MAX(Transactions[Revenue])", "MIN(Transactions[Revenue])"], "correct": 0}, {"question": "Quelle fonction DAX utiliserais-tu pour évaluer la satisfaction des clients en trois niveaux : \"Satisfied\" pour un score supérieur à 80, \"Neutral\" pour un score entre 50 et 80, et \"Dissatisfied\" pour un score inférieur à 50 ?", "options": ["SUM", "SWITCH", "AND", "OR"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## Challenge

Dans ce challenge, nous allons travailler sur la base de données de Microsoft Adventureworks. Tu dois récupérer ton fichier Power BI de la ressource précédente, [1.1 DAX - Introduction à DAX](https://simplonco.github.io/data-1-1-dax-introduction-a-dax/).

Si ton fichier n'est pas finalisé, tu peux récupérer [celui de la solution](https://simplonco.github.io/data-1-1-dax-introduction-a-dax/solution.pbix).

L'objectif de ce challenge est de créer un tableau de bord permettant d'avoir des indicateurs généraux concernant les ventes de l'entreprise.

Pour atteindre cet objectif, tu vas devoir réaliser une série de missions.

Pense à bien nommer tes mesures comme indiqué, tu en auras besoin dans les prochaines ressources.
{:.alert-warning}

````stepper
# Étape 1

- Créer une mesure `total_ordered_product` qui calcule le total des quantités de produits commandées.
- Mettre la mesure dans un visuel carte.
- Ajouter un filtre sur la catégorie de produit.

Résultat attendu :

![](images/dax-basic-function-1.png)

# Étape 2

- Créer une mesure `number_orders` qui calcule le nombre de commandes.
- Afficher la mesure dans une carte.

Résultat attendu :

![](images/dax-basic-function-2.png)

# Étape 3

- Créer une mesure `number_customers` qui calcule le nombre de clients.
- De même, afficher cette information dans une carte.

Résultat attendu :

![](images/dax-basic-function-3.png)

# Étape 4

- Calculer le profit total de l'entreprise (`profit`).
- Afficher l'information dans une carte.

Résultat attendu :

![](images/dax-basic-function-4.png)

# Étape 5

- Calculer la marge de profit par rapport au total des ventes (`marge_profit`).

Pense à utiliser l'opérateur de division `/` ou la fonction `DIVIDE`.

Résultat attendu :

![](images/dax-basic-function-5.png)

# Étape 6

- En utilisant DAX, transformer la mesure `profit` au format currency.
- En utilisant DAX, transformer la mesure `marge_profit` au format percent.

Résultat attendu :

![](images/dax-basic-function-6.png)

# Étape 7

- Calculer la moyenne pondérée des ventes par rapport aux quantités vendues (`moyenne_ponderee_vente`). Elle est égale au montant total des ventes divisé par le total des quantités vendues.
- Arrondir le résultat à 0 chiffre après la virgule.
- Afficher cette mesure sous forme de graphique à barres, en fonction de la catégorie de produit.

Résultat attendu :

![](images/dax-basic-function-7.png)

# Étape 8

- Dans la table Customer, créer une colonne calculée `Continent` qui contient le continent relatif au pays du client. Les valeurs possibles sont : "North America", "Europe", "Pacific".
- Utiliser cette colonne calculée comme segment (filtre).
- Réaliser un graphe permettant d'avoir le total des ventes par pays du client.

Pour rappel, pour créer une colonne calculée : aller dans la "vue Table", sélectionner la table Customer et cliquer sur New column.

Résultat attendu :

![](images/dax-basic-function-8.png)

# Étape 9

- Rajouter un segment indiquant l'année. En filtrant sur l'année 2021, tu verras le mot blank s'afficher sur quelques mesures. On souhaite remplacer blank par 0.

Résultat attendu :

![](images/dax-basic-function-9.png)
````

### Critères de réussite

- Les mesures et visuels demandés sont réalisés et correspondent aux résultats attendus

---

[Voir la solution](solution){:.alert-info}
