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

Les opérateurs vont s'appliquer entre deux variables pour les manipuler. Exemple d'une multiplication entre deux entiers :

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

On va s'attarder sur trois opérateurs un peu spécifiques : le modulo (%), et les opérateurs logiques ET et OU.

## Modulo

Le modulo correspond au reste d'une division entière. Un exemple basique : 3/2 = 1.5 en réel, mais 1 en entier, et reste 1. Ce reste correspond au résultat du modulo.
Exemples :
* ```3%2``` vaudra 1.
* ```3%3``` vaudra 0.
* ```3%4``` vaudra 3. Et pour tout modulo par une valeur supérieure à 3, le résultat vaudra 3.

Plusieurs utilisations possibles du modulo : déterminer si un nombre est pair en effectuant un %2, limiter un nombre aléatoire à un maximum, etc.

## Opérateurs logiques
 
Les opérateur logiques vont surtout servir pour les conditions mais peuvent aussi s'appliquer aux variables booléennes.

**Cas du ET logique** : le résultat vaudra Vrai si toutes les opérandes valent Vrai. Par exemple, ```Vrai ET Faux``` vaudra Faux, ```Faux ET Faux``` vaudra Faux et ```Vrai ET Vrai``` vaudra Vrai.

**Cas du OU logique** : le résultat vaudra Vrai si au moins l'une des opérandes vaut Vrai. Par exemple, ```Vrai OU Faux``` vaudra Vrai, ```Faux OU Faux``` vaudra Faux, ```Vrai OU Vrai``` vaudra Vrai. 