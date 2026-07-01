# CASE and Stored Procedures

## CASE Statements

A CASE statement allows you to add if/else logic inside your SQL queries.

Meaning do something when a certain condition is met.

```sql
SELECT ProductName, UnitPrice
  CASE
    WHEN UnitPrice > 20 THEN 'Expensive'
    ELSE 'Affordable'
  END AS PriceCagtegory
FROM Products;
```

So in this example we are saying add a column for "Price Category" and assign a value ("Expensive" or "Affordable") based on some logic. In this case values over 20 are "Expensive".

The core syntax for writing CASE statements is:

```
CASE
  WHEN condition THEN result
  WHEN condition THEN result
  ELSE result
END
```

Example:

```
CASE 
  WHEN Quantity > 10 THEN 'Large'
  WHEN Quantity > 5 THEN 'Medium'
  ELSE 'Small'
END
```

### Where can you use CASE?

- SELECT

```sql
SELECT 
  ProductName,
  CASE WHEN UnitPrice > 20 THEN 'High' ELSE 'Low' END AS PriceBand
FROM Products;
```

- ORDER BY

```sql
ORDER BY 
  CASE WHEN UnitPrice > 20 THEN 1 ELSE 2 END;
```
- GROUP BY

```sql
GROUP BY 
  CASE WHEN UnitPrice > 20 THEN 'High' ELSE 'Low' END;
```

### CASE Examples

1. Price Categories

```sql
SELECT ProductName, UnitPrice,
CASE
  WHEN UnitPrice < 10 THEN 'Cheap'
  WHEN UnitPrice BETWEEN 10 AND 20 THEN 'Mid-range'
  ELSE 'Expensive'
END AS PriceCategory
FROM Products;
```

2. Customer Type - Based on Spend

```sql
SELECT 
  c.CompanyName,
  SUM(od.Quantity * od.UnitPrice) AS TotalSpend,
  CASE 
    WHEN SUM(od.Quantity * od.UnitPrice) > 10000 THEN 'High Value'
    ELSE 'Standard'
  END AS CustomerType
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
JOIN [Order Details] od ON o.OrderID = od.OrderID
GROUP BY c.CompanyName;
```

3. Order Revenue Buckets

```sql
SELECT 
  OrderID,
  SUM(Quantity * UnitPrice) AS Total,
  CASE 
    WHEN SUM(Quantity * UnitPrice) > 500 THEN 'High'
    WHEN SUM(Quantity * UnitPrice) > 200 THEN 'Medium'
    ELSE 'Low'
  END AS OrderValueCategory
FROM [Order Details]
GROUP BY OrderID;
```

Remember:

- CASE = IF/ELSE in SQL
- Used in SELECT, ORDER BY, GROUP BY
- Powerful with aggregation
- Great for categorisation and logic

## Stored Procedures

SP's essentially Functions in SQL. Store some logic that can be called later on, and can take parameters.

Automation is generally very good and very sought after.

Why?

- Faster
- Removes basic/manual tasks
- Reduces Human Error
- Improved Security
  - More abstracted from user
- Easier to read/use/maintain/debug/test code
  - More abstracted from user
- Enforces standards/consistency
- Improves Scalability
- Versioning becomes possible
- Better for collaboration

### Simple SP Example

```sql
CREATE PROCEDURE GetAllProducts
AS
SELECT * FROM Products;
```

Run an SP with:

```sql
EXEC GetAllProducts;
```

Alter an SP with:

```sql
ALTER PROCEDURE GetAllProducts
AS
BEGIN
  -- updated sql
END;
```

Delete an SP with:

```sql
DROP PROCEDURE GetAllProducts;
```

### SP Parameters

This is a really core concept and works in a very similar way too programming functions.

We often want to be able to give an SP some variables to apply it's contained logic to, we call these parameters.

```sql
CREATE PROCEDURE GetOrdersByCustomer
  @CustomerID NVARCHAR(5)
AS
BEGIN
  SELECT *
  FROM Orders
  WHERE CustomerID = @CustomerID;
END;
```

Call the function:

```sql
EXEC GetOrdersByCustomer @CustomerID = 'ALFKI';
```

### SP Examples

1. Get orders above a certain value

```sql
CREATE PROCEDURE GetOrdersAboveValue
  @MinValue DECIMAL(10,2)
AS
BEGIN
  SELECT 
    o.OrderID,
    SUM(od.Quantity * od.UnitPrice) AS Total
  FROM Orders o
  JOIN [Order Details] od
    ON o.OrderID = od.OrderID
  GROUP BY o.OrderID
  HAVING SUM(od.Quantity * od.UnitPrice) > @MinValue;
END;
```