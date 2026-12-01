
# Exercise 06 — Commission Calculation

## Learning Objectives

Practise calculating a commission using a revenue amount and a percentage rate entered by the user.

## Exercise 1 — Fixed Commission Rate

Ask the user to enter revenue.

Calculate a commission of 10%.

### Solution

```python
revenue = float(input("Enter your revenue: "))

commission = revenue * 0.10

print("Commission:", commission)
```

## Exercise 2 — User-Defined Commission Rate

Ask the user to enter:
- Revenue.
- Commission rate as a percentage.

Calculate the commission.

### Solution

```python
revenue = float(input("Enter your revenue: "))
rate = float(input("Enter commission rate (%): "))

commission = revenue * (rate / 100)

print("Commission:", commission)
```

## Exercise 3 — Commission in a Business Calculation

Ask the user to enter:
- Unit price.
- Number of clients.
- Operational expenses.
- Commission rate.

Calculate the total revenue, net result and commission.

### Solution

```python
unit_price = float(input("What is the unit price? "))
number_of_clients = int(input("What is the number of clients? "))
operational_expenses = float(input("What are the operational expenses? "))
commission_rate = float(input("What is the commission rate? "))

total_revenue = unit_price * number_of_clients
net_result = total_revenue - operational_expenses
commission = total_revenue * (commission_rate / 100)

print("Total revenue:", total_revenue)
print("Net result:", net_result)
print("Commission:", commission)
```

## Important Distinction

In these exercises, the commission is calculated on total revenue, not on net profit.

These are two different calculation methods.

## What I Learned

- How to convert a percentage into a decimal multiplier.
- How to calculate a commission.
- How to use a user-defined percentage rate.
- How to combine commission calculations with other business calculations.

## Learning Status

PRACTISING
