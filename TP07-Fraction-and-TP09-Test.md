**Nom :** Hertmans

**Prénom :** Mathéo

**Classe :** 2TL1

**Date :** 1/12/2024

# TP07 Fraction

L'implémentation de la classe fraction est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/TP07%26TP09_Fraction/TP07_Fraction.py), la totalité des méthodes demandée ont été implémentée et ont été testée, les spécifications ont elles aussi été réalisée. Un simple script pour essayer toutes les méthodes est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/TP07%26TP09_Fraction/main.py).

**03/01/2025** :
La méthode ``__init__()`` et la méthode ``as_mixed_number()`` ont été remaniée, d'autres méthodes ont été sensiblement modifiée car dorénavant la forme réduite est implémentée lors de l'initiation. Les spécifications ont elles aussi été refaites.

La vidéo de démo est disponible [ici (TP07 Fraction demo)](https://youtu.be/O0SbuC0yAJA)

# TP09 Test

Pycharm indique que le code coverage est de 97% ce qui confirme que les tests sont complet comme l'indique le screenshot ci-dessous :

![coverage_pycharm](https://github.com/user-attachments/assets/40a055e5-897e-4471-a9fe-67d41100efd1)


Lors du lancement du fichier script de test trouvable [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/TP07%26TP09_Fraction/TP09_test_Fraction.py) la console affiche ceci : 

![output_test](https://github.com/user-attachments/assets/7e4995ff-237a-4370-8c3f-ca5a9152ed03)

Voici un tableau indiquant les différents test ainsi que l'output attendue du script de test : 


| Méthodes            | Fraction                                      		| Sortie                                                                    |
| ------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| `__init__()`        | Fraction(2,3)                                 		| Fraction(2,3)                                                             |
|		      | Fraction(8,13)				      		| Fraction(8,13)						            |
|		      | Fraction(54,22)				      		| Fraction(54,22)							    |
|		      | Fraction(186,3823)			      		| Fraction(186,3823)							    |
|		      | Fraction(2,0)			              		| ValueError								    |
|		      | Fraction(2.0,3)			              		| TypeError								    |
|		      | Fraction(2,3.0)			              		| TypeError								    |
| `__str__()`         | Fraction(-2,3)                                		| '-2/3'                                                                    |
|		      | Fraction(8,13)				      		| '8/13'								    |
|		      | Fraction(54,22)				      		| '27/11'								    |
|		      | Fraction(186,3823)			      		| '18/3823'								    |
| `as_mixed_number()` | Fraction(2,3)                                 		| 'la fonction est propre et ne peux pas etre convertie en nombre mixte'    |
|		      | Fraction(-8,13)				      		| 'la fonction est propre et ne peux pas etre convertie en nombre mixte'    |
|		      | Fraction(186,3823)			      		| 'la fonction est propre et ne peux pas etre convertie en nombre mixte'    |
|                     | Fraction(54,22)                              		| '2*10/22'                                                                 |
|		      | Fraction(901,2)				      		| '450*1/2'							            |
| `__add__()`         | Fraction(-8,13) + Fraction(4,2)               		| Fraction(18,13)                                                           |
|                     | Fraction(4,2) + Fraction(186, 3823)           		| Fraction(7832,3823)                                                       |
|                     | Fraction(-8,13) + Fraction(186, 3823)         		| Fraction(-28166,49699)                                                    |
|                     | Fraction(-8,13) + 2		              		| Fraction(18,13)	                                                    |
|                     | Fraction(4,2) + 4		              		| Fraction(6,1)	                                                            |
|                     | Fraction(186,3823) + 8		              		| Fraction(30770,3823)	                                                    |
|                     | Fraction(-8,13) + 1592		              		| Fraction(20688,13)	                                                    |
| `__sub__()`         | Fraction(-8,13) - Fraction(4,2)               		| Fraction(-34,13)                                                          |
|                     | Fraction(4,2) - Fraction(186,3823)           		| Fraction(7460,3823)                                                       |
|                     | Fraction(-8,13) - Fraction(186,3823)        		| Fraction(-33002,49699)                                                    |
|                     | Fraction(-8,13) - 2		              		| Fraction(-34,13)	                                                    |
|                     | Fraction(4,2) - 4		              		| Fraction(-2,1)	                                                    |
|                     | Fraction(186,3823) - 8		              		| Fraction(-30398,3823)	                                                    |
|                     | Fraction(-8,13) - 1592		              		| Fraction(-20704,13)	                                                    |
| `__mul__()`         | Fraction(-8,13) * Fraction(4,2)               		| Fraction(-16,13)                                                          |
|                     | Fraction(4,2) * Fraction(186,3823)           		| Fraction(372,3823)                                                        |
|                     | Fraction(-8,13) * Fraction(186,3823)         		| Fraction(-1488,49699)                                                     |
|                     | Fraction(-8,13) * 2		              		| Fraction(-16,13)	                                                    |
|                     | Fraction(4,2) * 4		              		| Fraction(8,1)	                                                            |
|                     | Fraction(186,3823) * 8		              		| Fraction(1488,3823)	                                                    |
|                     | Fraction(-8,13) * 1592		              		| Fraction(-12736,13)	                                                    |
| `__truediv__()`     | Fraction(-8,13) / Fraction(4,2)               		| Fraction(-4,13)                                                           |
|                     | Fraction(4,2) / Fraction(186,3823)           		| Fraction(3823,93)                                                         |
|                     | Fraction(-8,13) / Fraction(186,3823)         		| Fraction(-15292,1209)                                                     |
|                     | Fraction(-8,13) / 2		              		| Fraction(-4,13)	                                             	    |
|                     | Fraction(4,2) / 4		              		| Fraction(1,2)	                                                            |
|                     | Fraction(186,3823) / 8		             		| Fraction(93,15292)	                                                    |
|                     | Fraction(-8,13) / 1592		              		| Fraction(-1,2587)	                                                    |
|                     | Fraction(-8,13) / Fraction(0,2)	              		| ValueError		                                                    |
| `__pow__()`         | Fraction(-8,13) ** Fraction(4,2)              		| Fraction(64,169)                                                          |
|                     | Fraction(4,2) ** Fraction(186,3823)          		| Fraction(1,1)		                                                    |
|                     | Fraction(-8,13) ** 2		              		| Fraction(64,169)		                                            |
|                     | Fraction(4,2) ** 4		              		| Fraction(16,1)		                                            |
| `__eq__()`          | Fraction(2,3) == Fraction(4,2)                		| False                                                                     |
|		      | Fraction(4,2) == Fraction(4,6)                		| False                                                                     |
|		      | Fraction(2,3) == Fraction(4,6)                		| True                                                                      |
|		      | Fraction(2,3) == Fraction(2,3)                		| True                                                                      |
|		      | Fraction(2,3) == 4	                      		| False                                                                     |
|		      | Fraction(4,2) == 2  		              		| True                                                                      |
|		      | Fraction(4,6) == 8	                      		| False                                                                     |
| `__float__()`       | Fraction(-8,12)                               		| 0,666666666...                                                            |
|		      | Fraction(4,2)                                 		| 2	                                                                    |
|		      | Fraction(100,1000)                            		| 0,1	                                                                    |
| `is_zero()`         | Fraction(0,13).is_zero()                      		| True                                                                      |
|                     | Fraction(4,2).is_zero()                       		| False                                                                     |
|                     | Fraction(186,3823).is_zero()                  		| False                                                                     |
|                     | Fraction(0).is_zero()                         		| True                                                                      |
| `is_integer()`      | Fraction(2,13).is_integer()                   		| False                                                                     |
|                     | Fraction(4,2).is_integer()                   		| True                                                                      |
|                     | Fraction(186,3823).is_integer()               		| False                                                                     |
|                     | Fraction(55,5).is_integer()                   		| True                                                                      |
| `is_proper()`       | Fraction(2,13).is_proper()                   		| True                                                                      |
|                     | Fraction(4,2).is_proper()                     		| False                                                                     |
|                     | Fraction(186,3823).is_proper()                		| True                                                                      |
|                     | Fraction(55,5).is_proper()                    		| False                                                                     |
| `is_unit()`         | Fraction(2,12).is_unit()                      		| True                                                                      |
|                     | Fraction(4,2).is_unit()                       		| False                                                                     |
|                     | Fraction(186,3823).is_unit()                 		| False                                                                     |
|                     | Fraction(55,5).is_unit()                      		| False                                                                     |
| `is_adjacent_to()`  | Fraction(2,12).is_adjacent_to(Fraction(6,12))   	| True                                                                      |
|                     | Fraction(6,12).is_adjacent_to(Fraction(186,3823))   	| False                                                                     |
|                     | Fraction(186,3823).is_adjacent_to(Fraction(55,5))	| False                                                                     |
|                     | Fraction(55,5).is_adjacent_to(Fraction(2,12))   	| False                                                                     |
|                     | Fraction(55,5).is_adjacent_to(12)	      		| True                                                                      |