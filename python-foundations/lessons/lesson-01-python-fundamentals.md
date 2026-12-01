
# Lesson 01 — Python Fundamentals

## 1. Learning Objectives

In this lesson, I started learning how Python stores and handles information.

By the end of this lesson, I had practised how to:

- Create variables.
- Assign values to variables.
- Display information with `print()`.
- Identify data types with `type()`.
- Change the value assigned to a variable.
- Understand the difference between a number and a string.

## 2. Variables

A variable is a name used to refer to a value in a program.

Example:

```python
name = "Nuka"
age = 30
city = "Brussels"

print(name)
print(age)
print(city)
```

The `=` symbol is the assignment operator. It assigns a value to a variable.

In this example:
- `name` stores a text value.
- `age` stores an integer.
- `city` stores a text value.

## 3. Data Types

Python uses different data types to represent different kinds of information.

The four types practised in this lesson were:

| Data type | Meaning | Example |
|---|---|---|
| `str` | String (text) | `"Execuno"` |
| `int` | Integer (whole number) | `5` |
| `float` | Decimal number | `2500.50` |
| `bool` | Boolean (True or False) | `True` |

Example:

```python
company = "Example Company"
employees = 5
revenue = 2500.50
is_active = True

print(type(company))
print(type(employees))
print(type(revenue))
print(type(is_active))
```

## 4. Checking a Variable's Type

The `type()` function tells us the data type of a value.

Example:

```python
employees = 10

print(employees)
print(type(employees))
```

Expected output:

```text
10
<class 'int'>
```

## 5. Reassigning a Variable

A variable can receive a new value.

Example:

```python
employees = 5
employees = 10

print(employees)
```

Output:

```text
10
```

The second assignment replaces the value previously stored in `employees`.

## 6. A Variable Can Change Type

In Python, a variable can be reassigned a value of a different type.

Example:

```python
employees = 10
print(type(employees))

employees = "10"
print(type(employees))
```

The first value is an integer (`int`).

The second value is a string (`str`), because it is surrounded by quotation marks.

Although both values look like 10, Python does not treat them as the same type.

## 7. A Simple Calculation

Variables can also store the result of an operation.

```python
revenue = 1000 + 500

print(revenue)
```

Output:

```text
1500
```

## 8. Key Takeaways

- A variable stores a value.
- `=` assigns a value to a variable.
- `print()` displays information.
- `type()` identifies the data type.
- `str`, `int`, `float` and `bool` represent different kinds of values.
- A variable can be reassigned.
- A variable can receive a value of a different type.

## 9. Learning Status

**Status: PRACTISING**

I have practised creating variables, displaying values, checking data types and changing variable values.

I will continue consolidating these concepts through exercises and independent practice.
