# Java I/O & Handling Exceptions 

### Description générale

Ce projet contient plusieurs exercices pratiques en Java visant à maîtriser :
- La gestion des exceptions (exceptions standards et personnalisées)
- La sérialisation des objets
- La manipulation des fichiers
- L’organisation du code avec des interfaces et des classes métier

---

## 1. I/O

### Exercice 1 : Simulation de la commande ls

#### Problème
L’objectif de cet exercice est de développer un programme Java qui simule la commande système `ls`, utilisée pour afficher le contenu d’un répertoire.

#### Solution
Une classe Java a été développée en utilisant la classe `File` du package `java.io`.

Le programme :
- Récupère le chemin du répertoire fourni par l’utilisateur
- Vérifie que le chemin existe et qu’il s’agit bien d’un dossier
- Liste les fichiers et dossiers à l’aide de la méthode `list()`

Pour chaque élément :
- Détermine s’il s’agit d’un fichier ou d’un dossier
- Vérifie les permissions (lecture, écriture, caché)
- Affiche les informations sous le format demandé

Cette solution permet de comprendre la manipulation du système de fichiers en Java ainsi que l’accès aux propriétés des fichiers.

#### Execution

![I/O Ls Command – Exécution](Images/part1-ex1.png)

---

### Exercice 2 : Sérialisation des objets – Gestion des produits

#### Problem

L’objectif est de créer une application permettant de :
- Gérer une liste de produits
- Sauvegarder et relire les produits depuis un fichier `products.dat`
- Utiliser la sérialisation des objets
- Offrir un menu interactif à l’utilisateur

#### Solution
Les éléments suivants ont été implémentés :
- Une classe `Product` implémentant `Serializable`
- Une interface `IProduitMetier` définissant les opérations `CRUD`
- Une classe `MetierProduitImpl` qui gère la logique métier et la sérialisation
- Une classe `Application` contenant un menu interactif dans une boucle `while`

Les produits sont sauvegardés et relus à l’aide de :
- `ObjectOutputStream`
- `ObjectInputStream`

#### Execution

![I/O Gestion des produits – Exécution](Images/part1-ex2.png)
![I/O Gestion des produits – Exécution](Images/part1-ex2-2.png)
![I/O Gestion des produits – Exécution](Images/part1-ex2-3.png)


---

## 2. Handling Exceptions

### Exercice 1 : Gestion des exceptions – Calculatrice

#### Problem
L’objectif de cet exercice est de créer une classe `Calculator` capable de gérer des erreurs courantes lors des calculs :
- Division par zéro
- Conversion d’une chaîne de caractères invalide en nombre
- Utilisation d’opérations non supportées

#### Solution
Une classe `Calculator` a été créée avec trois méthodes :
- `divide(a, b)` : effectue une division et gère la division par zéro.
- `convertToNumber(text)` : convertit une chaîne en nombre et gère les erreurs de format.
- `calculate(operation, a, b)` : effectue une opération mathématique (+, -, *, /) et gère les opérations invalides.

Les exceptions sont traitées à l’aide de blocs `try/catch` afin d’éviter l’arrêt brutal du programme et d’afficher des messages d’erreur explicites.

#### Execution

![Handling Exceptions Calculatrice – Exécution](Images/part2-ex1.png)


---

### Exercice 2 : Exception personnalisée – TooFastException

#### Problem
Cet exercice consiste à :
- Créer une exception personnalisée `TooFastException`
- Vérifier la vitesse d’un véhicule
- Lever une exception si la vitesse dépasse 90 km/h
- Afficher la pile d’appels (call stack) de l’exception
- 
#### Solution
Une classe `TooFastException` héritant de `Exception` a été créée.

La classe `Vehicle` contient :
- Une méthode `testSpeed(int speed)` qui lève l’exception si la vitesse est supérieure à 90.
- Une méthode `main` qui teste la méthode avec différentes valeurs et capture l’exception à l’aide d’un bloc `try/catch.`
- La méthode `printStackTrace()` est utilisée pour afficher la pile d’exécution.

#### Execution

![Handling Exceptions Calculatrice – Exécution](Images/part2-ex2.png)

---

#

