**Nom :** Hertmans

**Prénom :** Mathéo

**Classe :** 2TL1

**Date :** 1/12/2024

# TP07 Fraction

L'implémentation de la classe fraction est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/TP07%26TP09_Fraction/TP07_Fraction.py), la totalité des méthodes demandée ont été implémentée et ont été testée, les spécifications ont elles aussi été réalisée. Un simple script pour essayer toutes les méthodes est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/TP07%26TP09_Fraction/main.py).

# TP09 Test

Pycharm indique que le code coverage est de 97% comme l'indique le screenshot ci-dessous :

![code_coverage_pycharm](https://github.com/user-attachments/assets/ef990db0-d6cc-4168-824d-d1b60bdc8c52)

Lors du lancement du fichier script de test trouvable [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/TP07%26TP09_Fraction/TP09_test_Fraction.py) la console affiche ceci : 

![output_script_test](https://github.com/user-attachments/assets/a3002164-9e57-4d5e-8720-bd2042ec7445)

Voici un tableau indiquant les différents test ainsi que l'output attendue du script de test : 


| Méthodes          | Fraction                                      | Sortie                                                                    |
| ------------------- | --------------------------------------------- | ------------------------------------------------------------------------- |
| `__init__()`        | Fraction(2,3)                                 | Fraction(2,3)                                                             |
|                     | Fraction(2,0)                                 | ValueError                                                                |
|                     | Fraction(2.0,3)                               | TypeError                                                                 |
|                     | Fraction(2,3.0)                               | TypeError                                                                 |
| `__str__()`         | Fraction(2,3)                                 | '2/3'                                                                     |
| `as_mixed_number()` | Fraction(2,3)                                 | 'la fonction est propre et ne peux pas etre convertie en nombre mixte'    |
|                     | Fraction(7,3)                                 | '2*1/3'                                                                   |
| `__add__()`         | Fraction(2,3) + Fraction(3,2)                 | Fraction(13,6)                                                            |
|                     | Fraction(2,3) + 2                             | Fraction(8,2)                                                             |
| `__sub__()`         | Fraction(2,3) - Fraction(3,2)                 | Fraction(-5,6)                                                            |
|                     | Fraction(2,3) - 2                             | Fraction(-4,3)                                                            |
| `__mul__()`         | Fraction(2,3) * Fraction(3,2)                 | Fraction(1,1)                                                             |
|                     | Fraction(2,3) * 2                             | Fraction(4,3)                                                             |
| `__truediv__()`     | Fraction(2,3) / Fraction(3,2)                 | Fraction(4,9)                                                             |
|                     | Fraction(2,3) / 2                             | Fraction(1,3)                                                             |
|                     | Fraction(2,3) / Fraction(0,2)                 | ValueError                                                                |
| `__pow__()`         | Fraction(2,3) ** Fraction(3,2)                | Fraction(2,5)                                                             |
|                     | Fraction(2,3) ** 2                            | Fraction(4,9)                                                             |
| `__eq__()`          | Fraction(2,3) == Fraction(3,2)                | False                                                                     |
|                     | Fraction(2,3) == Fraction(4,6)                | True                                                                      |
|                     | Fraction(2,3) == 2                            | False                                                                     |
|                     | Fraction(2,1) == 2                            | True                                                                      |
| `__float__()`       | Fraction(2,3)                                 | 0,666666666...                                                            |
| `is_zero()`         | Fraction(2,3).is_zero()                       | False                                                                     |
|                     | Fraction(0,5).is_zero()                       | True                                                                      |
| `is_integer()`      | Fraction(2,3).is_integer()                    | False                                                                     |
|                     | Fraction(8,4).is_integer()                    | True                                                                      |
| `is_proper()`       | Fraction(3,2).is_proper()                     | False                                                                     |
|                     | Fraction(2,3).is_proper()                     | True                                                                      |
| `is_unit()`         | Fraction(2,3).is_unit()                       | False                                                                     |
|                     | Fraction(2,4).is_unit()                       | True                                                                      |
| `is_adjacent_to()`  | Fraction(2,3).is_adjacent_to(Fraction(5,4))   | False                                                                     |
|                     | Fraction(3,4).is_adjacent_to(Fraction(5,4))   | True                                                                      |
|                     | Fraction(2,3).is_adjacent_to(2)               | False                                                                     |
|                     | Fraction(2,1).is_adjacent_to(Fraction(1))     | True                                                                      |