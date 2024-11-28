
<h1>Tests unitaires pour la classe Fraction</h1>

Méthode | État de l'objet (PRECONDITION) | Param1 (PRECONDITION) | Param2 (PRECONDITION) | État de l'objet (POSTCONDITION) | Valeur de retour (POSTCONDITION) | Exception (POSTCONDITION) | Implémentée
-- | -- | -- | -- | -- | -- | -- | --
init | None (new object) | 0 | 1 | Fraction(0, 1) | - | - | OK
  | None (new object) | 3 | 4 | Fraction(3, 4) | - | - | OK
  | None (new object) | -3 | -4 | Fraction(3, 4) | - | - | OK
  | None (new object) | 3 | 0 | - | - | ZeroDenominatorException | OK
str | Fraction(3, 4) | - | - | None | 3/4 | - | OK
  | Fraction(-3, 4) | - | - | None | -3/4 | - | OK
as_mixed_number | Fraction(7, 4) | - | - | None | 1(3/4) | - | OK
  | Fraction(3, 4) | - | - | None | None | - | OK
add | Fraction(3, 4) | Fraction(1, 4) | - | None | Fraction(1, 1) | - | OK
  | Fraction(3, 4) | 1 | - | None | Fraction(7, 4) | - | OK
  | Fraction(3, 4) | "abc" | - | None | - | TypeError | OK
truediv | Fraction(3, 4) | Fraction(1, 4) | - | None | Fraction(3, 1) | - | OK
  | Fraction(3, 4) | 0 | - | None | - | ZeroDenominatorException | OK
eq | Fraction(3, 4) | Fraction(3, 4) | - | None | True | - | OK
  | Fraction(3, 4) | Fraction(1, 2) | - | None | False | - | OK
is_integer | Fraction(4, 2) | - | - | None | True | - | OK
  | Fraction(3, 4) | - | - | None | False | - | OK
is_proper | Fraction(3, 4) | - | - | None | True | - | OK
  | Fraction(5, 4) | - | - | None | False | - | OK
is_adjacent_to | Fraction(3, 4) | Fraction(1, 2) | - | None | True | - | OK
  | Fraction(3, 4) | Fraction(1, 3) | - | None | False | - | OK

 tableau généré grace chatGPT