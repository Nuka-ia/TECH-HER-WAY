
# Exercise 05 — User Input and Type Conversion

## Learning Objectives

Understand how `input()` works and how to convert user input into numeric values.

## Exercise 1 — Ask for a Name and Age

Ask the user for their name and age.

Display a greeting and calculate their age in five years.

### Solution

```python
name = input("What is your name? ")
age = int(input("What is your age? "))

print("Hello", name)
print("In five years, you will be", age + 5)
```

## Exercise 2 — Ask for Personal Information

Ask the user for:
- Their name.
- Their age.
- Their city.

Display the information.

### Solution

```python
name = input("What is your name? ")
age = int(input("What is your age? "))
city = input("What is your city? ")

print("Hello", name)
print("You are", age, "years old")
print("And you live in", city)
```

## Exercise 3 — Check the Type of Input

Ask the user for their age using `input()`.

Display the type of the variable.

### Solution

```python
age = input("How old are you? ")
print(type(age))
```

Expected type:

```text
<class 'str'>
```

Now convert the input into an integer and check its type again.

```python
age = int(input("How old are you? "))
print(type(age))
```

Expected type:

```text
<class 'int'>
```

## What I Learned

- `input()` returns a string.
- `int()` converts a valid integer input into an integer.
- `float()` converts a valid numeric input into a floating-point number.
- The type of a variable can be checked with `type()`.

## Learning Status

PRACTISING
