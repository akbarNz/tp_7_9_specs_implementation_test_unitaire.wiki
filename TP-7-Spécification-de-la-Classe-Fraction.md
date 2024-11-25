

# Classe `Fraction`

## Description

La classe `Fraction` permet de représenter et de manipuler des fractions mathématiques. Elle offre des fonctionnalités telles que l'affichage, la simplification, et la prise en charge des opérations arithmétiques (`+`, `-`, `*`, `/`) et comparatives (`==`, `<`, `>`).  
Elle gère également des propriétés spécifiques aux fractions comme vérifier si une fraction est propre, entière ou unitaire.

---

## Constructeur

```python
Fraction(num=0, den=1)
```

### Paramètres :
- **`num`** (*int*, optionnel) : Le numérateur de la fraction. Par défaut, `0`.
- **`den`** (*int*, optionnel) : Le dénominateur de la fraction. Par défaut, `1`.

### Exceptions :
- **`ZeroDenominatorException`** : Levée si le dénominateur est `0`.
- **`TypeError`** : Levée si les paramètres ne sont pas de type `int`.

### Exemple d'utilisation :

```python
from fraction import Fraction

# Créer une fraction 3/4
f1 = Fraction(3, 4)
print(f1)  # Affiche : 3/4

# Fraction par défaut (0/1)
f2 = Fraction()
print(f2)  # Affiche : 0/1

# Fraction avec un numérateur et dénominateur négatifs
f3 = Fraction(-6, -9)
print(f3)  # Affiche : 6/9
```

---

## Méthodes principales

### `__str__()`
**Description** : Retourne une représentation textuelle de la fraction sous forme simplifiée.

**Exemple :**

```python
f = Fraction(2, 3)
print(f)  # Affiche : 2/3
```

---

### `as_mixed_number()`
**Description** : Convertit une fraction impropre en un nombre mixte.

**Retour :**
- Une chaîne de caractères au format `i(j/den)` pour les fractions impropres.
- `None` si la fraction n'est pas impropre.

**Exemple :**

```python
f = Fraction(7, 4)
print(f.as_mixed_number())  # Affiche : 1(3/4)
```

---

## Surcharge des opérateurs

### Addition (`+`)
**Description** : Additionne deux fractions ou une fraction et un entier.

**Exemple :**

```python
f1 = Fraction(1, 2)
f2 = Fraction(1, 3)
result = f1 + f2
print(result)  # Affiche : 5/6
```

---

### Soustraction (`-`)
**Description** : Soustrait une fraction ou un entier d'une fraction.

**Exemple :**

```python
f1 = Fraction(3, 4)
f2 = Fraction(1, 2)
result = f1 - f2
print(result)  # Affiche : 1/4
```

---

### Multiplication (`*`)
**Description** : Multiplie deux fractions ou une fraction et un entier.

**Exemple :**

```python
f1 = Fraction(2, 3)
result = f1 * 3
print(result)  # Affiche : 6/3
```

---

### Division (`/`)
**Description** : Divise une fraction par une autre ou par un entier.

**Exemple :**

```python
f1 = Fraction(2, 3)
f2 = Fraction(3, 4)
result = f1 / f2
print(result)  # Affiche : 8/9
```

---

### Puissance (`**`)
**Description** : Élève une fraction à une puissance entière.

**Exemple :**

```python
f = Fraction(2, 3)
result = f ** 2
print(result)  # Affiche : 4/9
```

---

### Égalité (`==`)
**Description** : Vérifie l'égalité entre deux fractions.

**Exemple :**

```python
f1 = Fraction(1, 2)
f2 = Fraction(2, 4)
print(f1 == f2)  # Affiche : True
```

---

### Comparaison (`<`, `>`)
**Description** : Compare deux fractions.

**Exemple :**

```python
f1 = Fraction(1, 2)
f2 = Fraction(3, 4)
print(f1 < f2)  # Affiche : True
```

---

## Méthodes utilitaires

### `is_zero()`
**Description** : Vérifie si la valeur de la fraction est `0`.

**Exemple :**

```python
f = Fraction(0, 3)
print(f.is_zero())  # Affiche : True
```

---

### `is_integer()`
**Description** : Vérifie si la fraction est un entier.

**Exemple :**

```python
f = Fraction(4, 2)
print(f.is_integer())  # Affiche : True
```

---

### `is_proper()`
**Description** : Vérifie si la fraction est propre (valeur absolue < 1).

**Exemple :**

```python
f = Fraction(1, 3)
print(f.is_proper())  # Affiche : True
```

---

### `is_unit()`
**Description** : Vérifie si le numérateur de la fraction simplifiée est égal à `1`.

**Exemple :**

```python
f = Fraction(1, 3)
print(f.is_unit())  # Affiche : True
```

---

### `is_adjacent_to(other)`
**Description** : Vérifie si deux fractions sont adjacentes (différence d'une fraction unitaire).

**Exemple :**

```python
f1 = Fraction(1, 2)
f2 = Fraction(1, 3)
print(f1.is_adjacent_to(f2))  # Affiche : True
```

---

## Notes supplémentaires

- **Simplification automatique** : Les fractions sont simplifiées à la création ou après une opération.
- **Gestion des exceptions** : La classe gère les erreurs liées aux types et aux dénominateurs nuls.

---

Cette page a été généré par chatGPT!
