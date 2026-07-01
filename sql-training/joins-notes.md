# JOINS

JOIN is a keyword in SQL used to combine matched rows from two or more tables.

They are powerful because they allow you to create a list of combined rows of matching data.

Example visual representation of JOIN below:

![JOINs venn diagram example](../images/matched-rows.png)

So in the case of JOINS we need a column that is the same across two tables. This then allows SQL to combine rows in each table in a combined table, using the matched rows as an "anchor".

## JOIN Types

there are many JOIN types in SQL, and it is important to understand the differences between them, so that we know the reason to use one for the sceanrio or task we have to complete.

**INNER JOIN (simple join)**

- Most used/most common
- Returns any rows where there is matched key in BOTH Tables

```sql
SELECT 
  users.name,
  orders.order_id,
  orders.total
FROM users
INNER JOIN orders
  ON users.user_id = orders.user_id;
```

What does an INNER JOIN do?
- Only returns matching rows based on the logic stated in the SQL code
- If there is no match, data is excluded
- In this case Charlie is excluded because he has no orders in the orders table

**LEFT JOIN**

Return all rows from the left table, and only the matched rows from the right table.

```sql
SELECT 
  users.name,
  orders.order_id,
  orders.total
FROM users
LEFT JOIN orders
  ON users.user_id = orders.user_id;
```

**RIGHT JOIN**

Returns all rows from the right table and only the matched rows from the left table.

```sql
SELECT 
  users.name,
  orders.order_id,
  orders.total
FROM users
RIGHT JOIN orders
  ON users.user_id = orders.user_id;
```

**FULL JOIN or FULL OUTER JOIN**

Return all the rows in both tables

```sql
SELECT 
  users.name,
  orders.order_id,
  orders.total
FROM users
FULL OUTER JOIN orders
  ON users.user_id = orders.user_id;
```

FULL JOIN will:
- Match where possible
- Fill any gaps with `NULL`

**Reminder**

So a simple reminder:

- INNER JOIN = Matches only
- LEFT JOIN = All left + matched right
- RIGHT JOIN = All right + matched left
- FULL JOIN = Everything

Quick note - Some Databases (particularly MySQL) do not support FULL JOIN, you will need to simulate it with a combination of LEFT and RIGHT JOIN.

## Northwind JOIN Examples

1. Customers and their Orders

```sql
SELECT Customers.CompanyName, Orders.OrderID, Orders.OrderDate
FROM Customers 
INNER JOIN Orders 
  ON Customers.CustomerID = Orders.CustomerID
```

2. Orders with Product Names

Right now:
- The "orders" table just shows ids
- The "products" table just shows names
- The "order details" table links the two

The order details tables is like a bridge table:

Orders-------< Order Details >------Products

```sql
SELECT o.OrderID, p.ProductName, od.Quantity
FROM Orders o
INNER JOIN [Order Details] od
  ON o.OrderID = od.OrderID
INNER JOIN Products p
  ON od.ProductID = p.ProductID;
```

Remember, Order Details is essentail. Without it:

Orders does not know Products
Products does not know Orders
This is an example of Many-to-Many relationship.

3. Order Total Value

> Note: Can be done without a JOIN by leveraging the OrderID from `[Order Details]`

```sql
SELECT o.OrderID,
SUM(od.UnitPrice * od.Quantity * (1-od.Discount)) AS OrderTotal
FROM Orders o 
INNER JOIN [Order Details] od
  ON o.OrderID = od.OrderID
GROUP BY o.OrderID;
```

4. Customers with no orders (LEFT JOIN)

What if we want to find customers that have never placed an order.

```sql
SELECT c.CompanyName
FROM Customers c
LEFT JOIN Orders o
  ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;
```

5. Products that have not been ordered

```sql
SELECT p.ProductName
FROM Products p
LEFT JOIN [Order Details] od
  ON p.ProductID = od.ProductID
WHERE od.ProductID IS NULL;
```

6. Orders with Employee and Customer info

It's time we create a query that gives us "multi-dimensional output".

- Orders --> Customers
- Orders --> Employees


```sql
SELECT o.OrderID, c.CompanyName, e.FirstName + ' ' + e.LastName AS EmployeeName
FROM Orders o
INNER JOIN Customers c
  ON o.CustomerID = c.CustomerID
INNER JOIN Employees e
  ON o.EmployeeID = e.EmployeeID;
```