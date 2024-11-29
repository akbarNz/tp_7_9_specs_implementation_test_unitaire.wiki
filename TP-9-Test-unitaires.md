
<h1>Tests unitaires pour la classe Fraction</h1>

| Méthode         | État de l'objet (PRECONDITION)   | Param1 (PRECONDITION)   | Param2 (PRECONDITION)   | État de l'objet (POSTCONDITION)   | Valeur de retour (POSTCONDITION)   | Exception (POSTCONDITION)   | Implémentée   |
|-----------------|----------------------------------|-------------------------|-------------------------|-----------------------------------|------------------------------------|-----------------------------|---------------|
| __init__        | None (new object)                | 0                       | 1                       | Fraction(0, 1)                    | -                                  | -                           | OK            |
| __init__        | None (new object)                | 3                       | 4                       | Fraction(3, 4)                    | -                                  | -                           | OK            |
| __init__        | None (new object)                | -3                      | -4                      | Fraction(3, 4)                    | -                                  | -                           | OK            |
| __init__        | None (new object)                | ab                      | 4.3                     | -                                 | -                                  | TypeError                   | OK            |
| __init__        | None (new object)                | 3                       | 0                       | -                                 | -                                  | ZeroDenominatorException    | OK            |
| __str__         | Fraction(3, 4)                   | -                       | -                       | None                              | 3/4                                | -                           | OK            |
| __str__         | Fraction(-3, 4)                  | -                       | -                       | None                              | -3/4                               | -                           | OK            |
| as_mixed_number | Fraction(7, 4)                   | -                       | -                       | None                              | 1(3/4)                             | -                           | OK            |
| as_mixed_number | Fraction(3, 4)                   | -                       | -                       | None                              | None                               | -                           | OK            |
| as_mixed_number | Fraction(-7, 4)                  | -                       | -                       | None                              | -2(1/4)                            | -                           | OK            |
| __add__         | Fraction(3, 4)                   | Fraction(1, 4)          | -                       | None                              | Fraction(1, 1)                     | -                           | OK            |
| __add__         | Fraction(-1,3)                   | Fraction(-3,5)          | -                       | None                              | Fraction(-14,15)                   | -                           | OK            |
| __add__         | Fraction(3, 4)                   | Fraction(-1,3)          | -                       | None                              | Fraction(5,12)                     | -                           | OK            |
| __add__         | Fraction(3, 4)                   | 1                       | -                       | None                              | Fraction(7, 4)                     | -                           | OK            |
| __add__         | Fraction(3, 4)                   | "abc"                   | -                       | None                              | -                                  | TypeError                   | OK            |
| __truediv__     | Fraction(3, 4)                   | Fraction(1, 4)          | -                       | None                              | Fraction(3, 1)                     | -                           | OK            |
| __truediv__     | Fraction(-3, 4)                  | Fraction(-1,4)          | -                       | None                              | Fraction(3, 1)                     | -                           | OK            |
| __truediv__     | Fraction(3, 4)                   | Fraction(-1,4)          | -                       | None                              | Fraction(-3,1)                     | -                           | OK            |
| __truediv__     | Fraction(3, 4)                   | 0                       | -                       | None                              | -                                  | ZeroDenominatorException    | OK            |
| __truediv__     | Fraction(3, 4)                   | abc                     | -                       | None                              | -                                  | TypeError                   | OK            |
| __eq__          | Fraction(3, 4)                   | Fraction(3, 4)          | -                       | None                              | True                               | -                           | OK            |
| __eq__          | Fraction(3, 4)                   | Fraction(1, 2)          | -                       | None                              | False                              | -                           | OK            |
| __eq__          | Fraction(3, 4)                   | abc                     | -                       | None                              | -                                  | TypeError                   | OK            |
| is_integer      | Fraction(4, 2)                   | -                       | -                       | None                              | True                               | -                           | OK            |
| is_integer      | Fraction(3, 4)                   | -                       | -                       | None                              | False                              | -                           | OK            |
| is_proper       | Fraction(3, 4)                   | -                       | -                       | None                              | True                               | -                           | OK            |
| is_proper       | Fraction(5, 4)                   | -                       | -                       | None                              | False                              | -                           | OK            |
| is_adjacent_to  | Fraction(3, 4)                   | Fraction(1, 2)          | -                       | None                              | True                               | -                           | OK            |
| is_adjacent_to  | Fraction(3, 4)                   | Fraction(1, 3)          | -                       | None                              | False                              | -                           | OK            |
| is_adjacent_to  | Fraction(3, 4)                   | abc                     | -                       | None                              | -                                  | TypeError                   | OK            |


 tableau généré grace chatGPT