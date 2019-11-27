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
| Chaîne de caractères | "QGIS", "Linux", "Géonum" |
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


 
