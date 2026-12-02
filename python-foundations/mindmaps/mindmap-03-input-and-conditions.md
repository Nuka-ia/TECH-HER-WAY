```Text
          
          INPUT & CONDITIONS
                  |
        +---------+---------+
        |                   |
       INPUT            CONVERSION
        |                   |
     input()              int()
        |                 float()
   returns str              |
        |                   |
        +---------+---------+
                  |
              CONDITIONS
                  |
           +------+------+
           |      |      |
          if    elif    else
           |      |      |
        condition 2nd   otherwise
                  |
                OUTPUT
                print()

Exemple Python :

age = input("Quel âge avez-vous ?")

print(type(age))

age = int(age)

print(age + 1)

Résultat attendu : 

Si l'utilisateur saisit 31 :
<class 'str'>
32

À retenir :

- input() permet de récupérer une saisie utilisateur.
- Une saisie avec input() est toujours de type str.
- int() convertit une valeur en nombre entier.
- float() convertit une valeur en nombre décimal.
- La conversion est nécessaire pour effectuer des calculs numériques.
```
