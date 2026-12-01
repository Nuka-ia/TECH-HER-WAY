# Exercise 07 — Conditional Statements

## Learning Objectives

Practise using `if`, `elif` and `else` to make decisions based on revenue values.

## Exercise 1 — Check a Revenue Target

A business has revenue of 2,800.

Check whether it has reached a target of 3,000.

Display:
- "Target achieved" if revenue is greater than or equal to 3,000.
- "Target not achieved" otherwise.

### Solution

```python
revenue = 2800

if revenue >= 3000:
    print("Target achieved")
else:
    print("Target not achieved")
```

Expected output:

```text
Target not achieved
```

## Exercise 2 — Classify Revenue

Classify revenue using the following thresholds:

- 10,000 or more: High revenue.
- 5,000 or more: Medium revenue.
- Below 5,000: Low revenue.

### Solution

```python
revenue = 7000

if revenue >= 10000:
    print("High revenue")
elif revenue >= 5000:
    print("Medium revenue")
else:
    print("Low revenue")
```

Expected output:

```text
Medium revenue
```

## Exercise 3 — Ask the User for Revenue

Ask the user to enter a revenue amount.

Classify it using the same thresholds.

### Solution

```python
revenue = float(input("What is the revenue? "))

if revenue >= 10000:
    print("High revenue")
elif revenue >= 5000:
    print("Medium revenue")
else:
    print("Low revenue")
```

## What I Learned

- `if` checks a condition.
- `elif` checks another condition when the preceding condition is False.
- `else` handles the remaining cases.
- Python evaluates conditions from top to bottom.
- Indentation determines which instructions belong to each condition.

## Learning Status

PRACTISING
