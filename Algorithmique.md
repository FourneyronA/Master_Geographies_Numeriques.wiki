# Algorithmique

Mini-cours d'algorithmique qui va tenter de partir de zéro. Il existe plusieurs représentations d'algorithme, comme les logigrammes ou les diagrammes d'activités uml. On utilisera ici le pseudo-code, qui peut se traduire facilement dans d'autres langages de programmation, et qui prendra cette forme :

```
[Déclaration des variables]
Début
[Instructions]
Fin
```

Il n'y a pas de normalisation du pseudo-code et chacun fait un peu à sa sauce.

## Les variables

Les principaux types de variables :

| Type | Exemples |
| --- | --- |
| Entier | -666, -42, 0, 1337 |
| Réel | -6.66, -4.2, 0.24, 3.1415 |
| Caractère | 'Q', 'G', 'I', 'S' |
| Chaîne de caractères | "QGIS", "Linux", Géonum" |
| Booléen | Vrai, Faux |

En pseudo-code, on déclare en général les variables et leur type en en-tête avant les instructions :

```
Réel x, y
Entier a
Début 
[Instructions]
Fin
```

On appelle l'attribution d'une valeur à une variable une affectation. Elle est réalisée par une instruction ← en pseudo-code. Considérons a, une variable entière :

```
a ← 2
```

Ici on affecte 2 à la variable. On peut également affecter sa valeur à une autre variable :

```
b ← a
```

b vaudra donc 2.

Pseudo-code complet :

```
Entier a, b
Début
a ← 2
b ← a
Fin
```

Équivalent en Python :

```python
a = 2
b = a
```

C'est un peu moisi mais c'est la base, la suite va permettre de réaliser des programmes un peu plus avancés 😄 .

## Les opérateurs

Les principaux opérateurs

| Opérateur | Signification |
| --- | --- |
| + | Addition |
| - | Soustraction |
| * | Multiplication |
| / | Division |
| % | Modulo |
| ET | Et logique |
| OU | Ou logique |

Les opérateurs vont s'appliquer entre plusieurs variables pour les manipuler. Exemple d'une multiplication entre deux entiers :

```
Entier x, y, z
Début
x ← 3
y ← 9
z ← x * y
Fin
```

Où z vaudra 27. L'intérêt est limité et on pourrait faire le programme précédent en plus court :

```
Entier z
Début
z ← 3 * 9
Fin
```

Il est également possible d'utiliser des parenthèses pour les calculs, comme sur une calculatrice :
```
Réel a
Début
a ← (3 * 9) / (3 + 4)
Fin
```

On va s'attarder sur trois opérateurs un peu spécifiques : le modulo (%), et les opérateurs logiques ET et OU.

### Modulo

Le modulo correspond au reste d'une division entière. Un exemple basique : 3/2 = 1.5 en réel, mais 1 en entier, et reste 1. Ce reste correspond au résultat du modulo.
Exemples :
* ```3%2``` vaudra 1.
* ```3%3``` vaudra 0.
* ```3%4``` vaudra 3. Et pour tout modulo par une valeur supérieure à 3, le résultat vaudra 3.

Plusieurs utilisations possibles du modulo : déterminer si un nombre est pair en effectuant un %2, limiter un nombre aléatoire à un maximum, etc.

### Opérateurs logiques
 
Les opérateur logiques vont surtout servir pour les conditions mais peuvent aussi s'appliquer aux variables booléennes.

**Cas du ET logique** : le résultat vaudra Vrai si toutes les opérandes valent Vrai. Par exemple, ```Vrai ET Faux``` vaudra Faux, ```Faux ET Faux``` vaudra Faux et ```Vrai ET Vrai``` vaudra Vrai.

**Cas du OU logique** : le résultat vaudra Vrai si au moins l'une des opérandes vaut Vrai. Par exemple, ```Vrai OU Faux``` vaudra Vrai, ```Faux OU Faux``` vaudra Faux, ```Vrai OU Vrai``` vaudra Vrai.

## Lecture/Écriture

Pour le moment, nous n'avons manipulé nos variables que par code. Ce n'est pas très interactif. Introduisons deux instructions permettant à l'utilisateur d'affecter une valeur à une variable, et d'afficher du texte.

### Lire

L'instruction Lire va remplacer l'affectation si l'on souhaite que l'utilisateur rentre un paramètre de notre algorithme. Elle s'utilise comme suit :

```
Entier nombre
Début
Lire nombre
Fin
```

Là où, précédemment, nous aurions affecté une valeur à une variable au sein du code ```nombre ← 42```, Lire va permettre à l'utilisateur de renseigner une valeur. Équivalent Python du code précédent :

```python
nombre = int(input())
```
(précision : en Python ```input()``` permet de lire une entrée de l'utilisateur, mais la variable obtenue sera toujours une chaîne de caractère. int() est une fonction qui permet de convertir une variable en entier, d'où sa présence)

### Ecrire

L'instruction Ecrire va permettre d'afficher du texte à l'écran. Si l'on affiche du texte brut, c'est à dire une chaîne de caractères, elle sera entre guillemets ```" "``` :

```
Début
Ecrire "Hello World"
Fin
```

Ecrire présente aussi l'intérêt de pouvoir afficher le contenu de nos variables :

```
Entier a
Début
a ← 42
Ecrire "La valeur de a est :"
Ecrire a
Fin
```

Équivalent Python :

```python
a = int(input())
print("La valeur de a est :")
print(a)
```
## TP

Mine de rien, les quelques éléments appris permettent déjà de réaliser un programme basique ! On peut tout à faire faire un convertisseur de °C en °F par exemple. La formule de conversion est la suivante : Celsius * 9/5 + 32 .

Créons un petit algorithme qui demande à l'utilisateur d'entrer une température en °C (on choisira le type adapté) qu'on affichera à l'écran. Cette température sera convertie en °F dans une seconde variable, puis également affichée à l'écran. Si l'on est bien motivé, on peut aussi faire l'implémentation Python avec ce qu'on a vu précédemment (et en sachant qu'on peut utiliser ```float()``` au lieu de ```int()``` pour lire un réel 😉 ).

<details>
  <summary>Solution</summary>

  Algorithme :
  ```
  Réel celcius, fahrenheit
  Début
  Ecrire "Entrer une température en Celcius :"
  Lire celcius
  fahrenheit ← celcius * 9/5 + 32
  Ecrire "La température en Fahrenheit est :"
  Ecrire fahrenheit
  Fin
  ```
  
  En Python :
  ```python
  print("Entrer une température en Celcius :")
  celcius = float(input())
  fahrenheit = celcius * 9/5 + 32
  print("La température en Fahrenheit est :")
  print(fahrenheit)
  ```
</details>

