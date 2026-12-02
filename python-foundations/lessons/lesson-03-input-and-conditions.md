```Text

# Lesson 03 — User Input, Type Conversion and Conditional Statements

## 1. Learning Objectives

In this lesson, I practised how to collect information from a user, convert data types and use conditional statements.

The concepts covered in my practice include:

- `input()`
- `int()` and `float()`
- User-provided data
- Business calculations using input values
- Percentage-based commission calculations
- `if`, `elif` and `else`

## 2. Collecting User Input

The `input()` function allows a program to ask the user to enter information.

Example:

```python
name = input("What is your name? ")
print("Hello", name)
```

The program displays a question, waits for an answer and stores the answer in the variable `name`.

Important: `input()` returns a string (`str`), even when the user enters a number.

## 3. Checking the Type of User Input

In my practice, I used `type()` to check the type returned by `input()`.

```python
age = input("How old are you? ")
print(type(age))
```

If the user enters `31`, Python still treats the input as a string.

Expected type:

```text
<class 'str'>
```

## 4. Converting Data Types

To perform calculations with numbers entered by a user, we need to convert the input.

Python provides:

- `int()` to convert a value into an integer.
- `float()` to convert a value into a floating-point number.

Example:

```python
age = int(input("Enter your age: "))
print(age + 1)
```

If the user enters `31`, the program displays:

```text
32
```

For decimal numbers:

```python
revenue = float(input("Enter your revenue: "))
```

This allows the program to use the entered revenue in mathematical calculations.

## 5. Calculating a Commission

I practised calculating a commission from a revenue amount and a percentage rate.

Example:

```python
revenue = float(input("Enter your revenue: "))
rate = float(input("Enter commission rate (%): "))

commission = revenue * (rate / 100)

print("Commission:", commission)
```

The percentage must be divided by 100 before being used as a multiplier.

For example, a rate of 10% is represented as `0.10`.

## 6. Business Calculations with User Input

I also practised using user input to calculate revenue and net results.

Example:

```python
unit_price = float(input("What is the unit price? "))
number_of_services = int(input("What is the number of services? "))
total_expenses = float(input("What are the total expenses? "))

total_revenue = unit_price * number_of_services
net_result = total_revenue - total_expenses

print("The revenue is", total_revenue, "euros")
print("The net result is", net_result, "euros")
```

The calculation follows two steps:

1. Total revenue = Unit price × Number of services.
2. Net result = Total revenue − Total expenses.

## 7. Conditional Statements

Conditional statements allow a program to make decisions based on a condition.

The three keywords practised in this lesson were:

- `if`: checks the first condition.
- `elif`: checks another condition if the previous one was False.
- `else`: runs when none of the preceding conditions is True.

Example from my practice:

```python
revenue = float(input("What is the revenue? "))

if revenue >= 10000:
    print("High revenue")
elif revenue >= 5000:
    print("Medium revenue")
else:
    print("Low revenue")
```

The program classifies revenue into three categories.

| Revenue condition | Output |
|---|---|
| 10,000 or more | High revenue |
| 5,000 or more, but less than 10,000 | Medium revenue |
| Less than 5,000 | Low revenue |

The order of the conditions matters. Python evaluates them from top to bottom and executes the first matching block.

## 8. Key Takeaways

- `input()` collects information from a user.
- `input()` returns a string.
- `int()` and `float()` convert values into numeric types.
- Percentage calculations require dividing the rate by 100.
- User input can be used in business calculations.
- `if`, `elif` and `else` allow a program to make decisions.
- Indentation defines the code block belonging to a condition.

## 9. Learning Status

**Status: PRACTISING**

I have practised user input, type conversion, business calculations and my first multi-branch conditional statement.

I need further practice to combine these concepts independently and handle invalid user input.
