```Text
         CONDITIONAL STATEMENTS
                   |
              CONDITION
                   |
                  if
                   |
            Is condition True?
              /         \
            YES          NO
             |            |
          ACTION         elif
                          |
                  Another condition?
                     /        \
                   YES         NO
                    |           |
                  ACTION       else
                                |
                              ACTION
Exemple Python :

revenue = 7000

if revenue >= 10000:
    print("High revenue")
elif revenue >= 5000:
    print("Medium revenue")
else:
    print("Low revenue")

Résultat attendu :

Medium revenue

À retenir :

- if vérifie une première condition.
- elif vérifie une autre condition si la précédente est fausse.
- else s'exécute si aucune des conditions précédentes n'est vraie.
- Python évalue les conditions dans l'ordre.
- L'indentation détermine quelles instructions appartiennent à chaque bloc.

```
