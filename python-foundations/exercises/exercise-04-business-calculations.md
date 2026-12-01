# Exercise 04 — Business Calculations with User Input

## Learning Objectives

Practise collecting business information and using it to calculate revenue and net results.

## Exercise 1 — Revenue and Final Result

Ask the user to enter:
- The unit price.
- The number of sales.

Use 120 as the expenses amount.

Calculate and display revenue and the final result.

### Solution

```python
unit_price = float(input("What is the unit price? "))
sales = int(input("What is the number of sales? "))

revenue = unit_price * sales
expenses = 120
final_result = revenue - expenses

print("Revenue:", revenue)
print("Final result:", final_result)
```

## Exercise 2 — Services and Expenses

Ask the user to enter:
- The unit price.
- The number of services.
- The total expenses.

Calculate total revenue and the net result.

### Solution

```python
unit_price = float(input("What is the unit price? "))
number_of_services = int(input("What is the number of services? "))
total_expenses = float(input("What are the total expenses? "))

total_revenue = unit_price * number_of_services
net_result = total_revenue - total_expenses

print("The revenue is", total_revenue, "euros")
print("The net result is", net_result, "euros")
```

## Exercise 3 — Clients, Expenses and Commission

Ask the user to enter:
- The unit price.
- The number of clients.
- The operational expenses.
- The commission rate.

Calculate:
1. Total revenue.
2. Net result.
3. Commission based on total revenue.

### Solution

```python
unit_price = float(input("What is the unit price? "))
number_clients = int(input("What is the number of clients? "))
operational_expenses = float(input("What are the operational expenses? "))
commission_rate = float(input("Enter the commission rate (%): "))

total_revenue = unit_price * number_clients
net_result = total_revenue - operational_expenses
commission = total_revenue * (commission_rate / 100)

print("The total revenue is:", total_revenue, "euros")
print("The net result is:", net_result, "euros")
print("The commission is:", commission, "euros")
```

## What I Learned

- How to collect multiple values from a user.
- How to convert prices and expenses to `float`.
- How to convert quantities to `int`.
- How to combine several calculations.
- How to calculate a commission from a percentage rate.

## Learning Status

PRACTISING
