# Exercise 02 — Arithmetic and Business Calculations

## Learning Objectives

Practise arithmetic operators and use them to solve simple business problems.

## Exercise 1 — Floor Division and Modulo

Calculate the result of dividing 10 by 3.

Display:
- The whole-number quotient.
- The remainder.

### Solution

```python
print(10 // 3)
print(10 % 3)
```

Expected output:

```text
3
1
```

### Explanation

- `//` returns the floor division result.
- `%` returns the remainder.

## Exercise 2 — Calculate Profit

A business has:
- Sales: 2,500
- Expenses: 800

Calculate its profit.

### Solution

```python
sales = 2500
expenses = 800

profit = sales - expenses

print(profit)
```

Expected output: `1700`

### Explanation

Profit = Sales - Expenses

## Exercise 3 — Calculate Profit and Bonus

A business generates:
- Revenue: 3,000
- Expenses: 1,200

Calculate:
1. Profit.
2. A bonus representing 10% of profit.

### Solution

```python
revenue = 3000
expenses = 1200

profit = revenue - expenses
bonus = profit * 0.10

print(profit)
print(bonus)
```

Expected output:

```text
1800
180
```

## Exercise 4 — Calculate Total Revenue

A business sells 15 products at a unit price of 40.

Calculate total revenue.

### Solution

```python
quantity = 15
unit_price = 40

total_revenue = quantity * unit_price

print(total_revenue)
```

Expected output: `600`

## Exercise 5 — Calculate Net Profit

A business generates 600 in revenue and has 200 in expenses.

Calculate its profit.

### Solution

```python
total_revenue = 600
expenses = 200

profit = total_revenue - expenses

print(total_revenue)
print(profit)
```

Expected output:

```text
600
400
```

## Exercise 6 — Calculate Average Sales

A business generates 1,200 in revenue from 30 sales.

Calculate the average value per sale.

### Solution

```python
revenue = 1200
sales = 30

average_sale = revenue / sales

print(average_sale)
```

Expected output: `40.0`

## Exercise 7 — Distribute Products into Boxes

A business has 23 products and wants to distribute them into boxes containing 4 products each.

Calculate:
- The number of completely filled boxes.
- The number of products remaining.

### Solution

```python
total_products = 23
boxes = 4

print(total_products // boxes)
print(total_products % boxes)
```

Expected output:

```text
5
3
```

### Explanation

Five complete groups of four products can be made, with three products remaining.

## Exercise 8 — Combined Business Calculation

Calculate the final result using:

- Initial revenue: 2,000
- Additional sales: 3 products at 150 each
- Expenses: 500

### Solution

```python
revenue = 2000
sales = 150 * 3
expenses = 500

final_result = revenue + sales - expenses

print(final_result)
```

Expected output: `1950`

## What I Learned

- How to calculate a business profit.
- How to calculate a percentage bonus.
- How to calculate average sales.
- How to use division and modulo for product distribution.
- How to combine several operations in one calculation.

## Learning Status

PRACTISING
