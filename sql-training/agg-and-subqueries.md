# Aggregation and SubQueries

## Aggregations

Aggregation = Summarising multiple rows into a single value

**COUNT()**

Used to count something, see the below example where we count the number of rows in the Orders table.

```sql
SELECT COUNT(*) AS TotalOrders
FROM Orders;
```

**SUM()**

Sums the values in a column. Example below is items sold via the Order Details table.

```sql
SELECT SUM(Quantity) AS TotalItems
FROM [Order Details];
```

**AVG()**

Find the average, in the example it is average price of items in the Products table

```sql
SELECT AVG(UnitPrice) AS AvgPrice
FROM Products;
```

**MIN() and MAX()**

Find the smallest value/find the largest value

```sql
SELECT 
  MIN(UnitPrice) AS Cheapest,
  MAX(UnitPrice) AS MostExpensive
FROM Products;
```

**GROUP BY**

The below SQL query will return a single result:

```sql
SELECT COUNT(*) FROM Orders;
```

```sql
SELECT CustomerID, COUNT(*) AS Orders
FROM Orders
GROUP BY CustomerID;
```

## Aggregation Examples

1. Revenue per Order

```sql
SELECT SUM(Quantity * UnitPrice) AS TotalRevenue
FROM [Order Details]
```

## WHERE and HAVING

- WHERE is for filtering *rows*
- HAVING if for filtering *groups*
  - *groups* are created by a `GROUP BY`

## Aggregations wrap up

Aggregation is how we move from raw data to clear answers to questions:

- Totals
- Averages
- Rankings
- Insights
  
So remember:

- Aggregation summarises data
- `GROUP BY` defines the level or scope
- `HAVING` filters aggregated results
- Combine with `JOINS` for real insights

## Subqueries

Quite simply a subquery is a query inside another query.

Simple Example:

```sql
SELECT *
FROM Products
WHERE UnitPrice > (
  SELECT AVG(UnitPrice)
  FROM Products
);
```

The thing to remember:
- Inner Query --> Produces a value
- Outer Query --> Uses/Consumes that value

## Types of Sub Query

1. Scalar (single value)

```sql
SELECT AVG(UnitPrice) FROM Products;
```

2. Multi-row (multiple rows as output)

```sql
SELECT ProductID
FROM [Order Details]
WHERE Quantity > 10;
```

3. Correlated

Runs once per row

```sql
SELECT *
FROM Products p
WHERE > (
    SELECT AVG(UnitPrice)
    FROM Products
    WHERE Category ID = p.CategoryID
);
```

### Where can SubQueries be used?

- `WHERE`

```sql
WHERE UnitPrice > (SELECT AVG(UnitPrice) FROM Products)
```

- `SELECT`

```sql
SELECT 
  ProductName,
  (SELECT AVG(UnitPrice) FROM Products) AS AvgPrice
FROM Products;
```

- `FROM`

```sql
SELECT *
FROM (
  SELECT OrderID, SUM(Quantity * UnitPrice) AS Total
  FROM [Order Details]
  GROUP BY OrderID
) t;
```

### Subqueries vs JOINS?

You can do most things you would do with SubQueries with JOINs, and vice versa.

- JOINs are more flexible and customisable
- SubQueries tend to be simpler to read/understand/create