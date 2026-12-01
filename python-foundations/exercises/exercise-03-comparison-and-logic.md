# Exercise 03 — Comparison and Boolean Logic

## Learning Objectives

Practise comparing values and evaluating logical conditions using Python.

## Exercise 1 — Compare Revenue and Target

A business has revenue of 3,000 and a target of 3,000.

Check whether:
- Revenue is equal to the target.
- Revenue is different from the target.
- Revenue is greater than or equal to the target.
- Revenue is less than or equal to the target.

### My Code

```python
revenue = 3000
target = 3000

print(revenue == target)
print(revenue != target)
print(revenue >= target)
print(revenue <= target)
```

### Expected Output

```text
True
False
True
True
```

## Exercise 2 — Compare Different Values

A business has revenue of 3,500 and a target of 3,000.

Check whether revenue is greater than or equal to the target and whether it is less than or equal to the target.

### My Code

```python
revenue = 3500
target = 3000

print(revenue >= target)
print(revenue <= target)
```

### Expected Output

```text
True
False
```

## Exercise 3 — Use the OR Operator

A business has revenue of 2,500 and an active account.

Check whether at least one of these conditions is True:
- Revenue has reached 3,000.
- The account is active.

### My Code

```python
revenue = 2500
is_active = True

print(revenue >= 3000 or is_active == True)
```

### Expected Output

```text
True
```

### Explanation

The first condition is False.

The second condition is True.

The `or` operator returns True when at least one condition is True.

## Exercise 4 — Use the NOT Operator

An account is active.

Display the opposite Boolean value.

### My Code

```python
is_active = True

print(not is_active)
```

### Expected Output

```text
False
```

### Explanation

The `not` operator reverses the Boolean value.

## Exercise 5 — Use NOT in an IF Statement

Display the message "account inactive" only when the account is inactive.

### My Code

```python
is_active = True

if not is_active:
    print("account inactive")
```

### Expected Output

No message is displayed because the account is active.

### Explanation

`not is_active` evaluates to False.

Therefore, the indented block is not executed.

## Key Takeaways

- Comparison operators return True or False.
- `or` returns True when at least one condition is True.
- `not` reverses a Boolean value.
- An `if` statement executes its block only when its condition is True.

## Learning Status

PRACTISING
