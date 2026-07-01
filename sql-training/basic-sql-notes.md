# Basic SQL Queries for reference

Using the Northwind Database we can practice some basic SQL queries before we move on to more advanced techniques.

## Basic SQL Examples

1. List all customers from Germany

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany';
```

2. Show all products that cost more than 20

```sql
SELECT *
FROM Products
WHERE UnitPrice > 20 
```

3. Display the first and last name and city of all employees

```sql
SELECT FirstName, LastName, City
FROM Employees;
```

4. Products out of stock

```sql
SELECT *
FROM Products
WHERE UnitsInStock = 0;
```

5. List all customers whose city starts with a "B"

```sql
SELECT *
FROM Customers
WHERE City LIKE 'B%';
```

6. All Products stored in jars or bottles

```sql
SELECT *
FROM Products
WHERE QuantityPerUnit LIKE '%jar%'
   OR QuantityPerUnit LIKE '%bottle%';
```

7. Products orders by UnitPrice

```sql
SELECT *
FROM Products
ORDER BY UnitPrice DESC;
```

8. Company name and Contact name from customers in London or Madrid

```sql
SELECT CompanyName, ContactName, City
FROM Customers
WHERE City IN ('London', 'Madrid')
```