
# Lesson 02 — Operators and Business Calculations

## 1. Learning Objectives

In this lesson, I practised how to use Python operators to perform calculations, compare values and work with logical conditions.

I also applied these concepts to simple business calculations.

By the end of this lesson, I had practised:

- Arithmetic operators.
- Floor division and modulo.
- Comparison operators.
- Boolean values and logical operators.
- Assignment operators.
- Basic business calculations.

## 2. Arithmetic Operators

Arithmetic operators allow Python to perform mathematical calculations.

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 3` |
| `//` | Floor division | `10 // 3` |
| `%` | Modulo (remainder) | `10 % 3` |

Examples from my practice:

```python
print(10 // 3)
print(10 % 3)
```

Expected output:

```text
3
1
```

Floor division returns the quotient rounded down to the nearest whole number.

Modulo returns the remainder after division.

## 3. Business Calculations

I used variables and arithmetic operators to calculate revenue, expenses, profit and bonuses.

Example:

```python
sales = 2500
expenses = 800

profit = sales - expenses

print(profit)
```

Output:

```text
1700
```

The calculation is:

Profit = Sales - Expenses

Another example:

```python
revenue = 3000
expenses = 1200

profit = revenue - expenses
bonus = profit * 0.10

print(profit)
print(bonus)
```

Output:

```text
1800
180
```

The bonus represents 10% of the profit.

## 4. Average Sales

I also practised calculating an average sale.

```python
revenue = 1200
sales = 30

average_sale = revenue / sales

print(average_sale)
```

Output:

```text
40.0
```

The average sale is calculated by dividing total revenue by the number of sales.

## 5. Comparison Operators

Comparison operators compare two values and return a Boolean result: `True` or `False`.

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Examples:

```python
revenue = 3000
target = 3000

print(revenue == target)
print(revenue != target)
print(revenue >= target)
print(revenue <= target)
```

Output:

```text
True
False
True
True
```

Another example:

```python
revenue = 3500
target = 3000

print(revenue >= target)
print(revenue <= target)
```

Output:

```text
True
False
```

## 6. Boolean Values and Logical Operators

A Boolean value can only be `True` or `False`.

Python provides three main logical operators:

| Operator | Meaning |
|---|---|
| `and` | True when both conditions are True |
| `or` | True when at least one condition is True |
| `not` | Reverses a Boolean value |

Example using `or`:

```python
revenue = 2500
is_active = True

print(revenue >= 3000 or is_active == True)
```

Output:

```text
True
```

The result is True because `is_active == True` is True, even though the revenue target has not been reached.

Example using `not`:

```python
is_active = True

print(not is_active)
```

Output:

```text
False
```

The `not` operator reverses the Boolean value.

## 7. Assignment Operators

Assignment operators update the value of an existing variable.

| Operator | Equivalent operation |
|---|---|
| `+=` | `x = x + value` |
| `-=` | `x = x - value` |
| `*=` | `x = x * value` |

Examples:

```python
revenue = 1000
revenue += 500
print(revenue)
```

Output: `1500`

```python
revenue = 2500
revenue -= 300
print(revenue)
```

Output: `2200`

```python
revenue = 1000
revenue *= 3
print(revenue)
```

Output: `3000`

## 8. First Conditional Practice

I also tried using `not` in a conditional statement.

```python
is_active = True

if not is_active:
    print("account inactive")
```

The message is not displayed because `is_active` is True, so `not is_active` is False.

This is an early practice with the `if` statement.

## 9. Key Takeaways

- Arithmetic operators perform calculations.
- `//` returns the floor division result.
- `%` returns the remainder.
- Comparison operators return Boolean values.
- `and`, `or` and `not` combine or reverse Boolean conditions.
- Assignment operators update variable values.
- Business calculations can be expressed using variables and operators.
- An `if` statement executes its indented block only when its condition is True.

## 10. Learning Status

**Status: PRACTISING**

I have practised arithmetic, comparisons, Boolean logic, assignment operators and basic business calculations.

I need further practice to use these operators independently and combine them confidently.
