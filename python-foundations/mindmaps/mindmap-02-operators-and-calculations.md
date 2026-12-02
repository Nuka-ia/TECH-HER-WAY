```Text

            OPERATORS
                |
     +----------+-----------+
     |          |           |
 ARITHMETIC  COMPARISON   LOGICAL
     |          |           |
   +  addition  == equal    and
   -  subtr.    != not eq.  or
   *  multiply  >  greater  not
   /  division  <  smaller
   // floor     >=
   %  modulo    <=
     |
 ASSIGNMENT OPERATORS
     |
   +=  -=  *=
     |
 BUSINESS CALCULATIONS
     |
 revenue - expenses
       = profit

```

```Text

Exemple Python :

completed = True
approved = True

can_close = completed and approved
print(can_close)

completed = False
can_close = completed and approved
print(can_close)

Résultat attendu :

True
False

À retenir :

- and : les deux conditions doivent être vraies.
- or : au moins une condition doit être vraie.
- not : inverse une valeur booléenne.
- // : effectue une division entière.
- % : retourne le reste d'une division.
- Les opérateurs permettent aussi de comparer des valeurs et de réaliser des calculs.

```

