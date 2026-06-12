- SQL JOIN clauses are used to combine rows from two or more tables in a relational database based on a related column between them. 
- This allows for retrieving and presenting data that is spread across multiple tables in a single, meaningful result set.
# Types of SQL Joins
## INNER JOIN
- The INNER JOIN returns only rows that have matching values in both tables.
- You can use just `JOIN` instead of `INNER JOIN` in the query, as `INNER` is the default join type.

![[inner_join.png]]

**Syntax**
```sql
SELECT column_names
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
```

## LEFT JOIN (LEFT OUTER)
- The `LEFT JOIN` returns all rows from the left table (`table1`), and only the matched rows from the right table (`table2`).
- If there is no match in the right table, the result for the columns from the right table will be `NULL`.
- The `LEFT JOIN` and `LEFT OUTER JOIN` keywords are equal - the `OUTER` keyword is optional.

![[Left_Join.png]]

**Syntax**
```sql
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```

## RIGHT JOIN (RIGHT OUTER)
- The `RIGHT JOIN` returns all rows from the right table (`table2`), and only the matched rows from the left table (`table1`).
- If there is no match in the left table, the result for the columns from the left table will be `NULL`.
- The `RIGHT JOIN` and `RIGHT OUTER JOIN` keywords are equal - the `OUTER` keyword is optional.

![[Right_join.png]]

**Syntax**
```sql
SELECT column_name(s)
FROM table1
RIGHT JOIN table2
ON table1.column_name = table2.column_name;
```

> [!Note]
> We can achieve the same result and use the left and right joins interchangibly by swtiching the tables.
> Therefore, it is accepted as a convention to always use left joins.

## FULL OUTER JOIN
- The `FULL JOIN` returns all rows when there is a match in either the left or right table.
- If a row in the left table has no match in the right table, the result set includes the left row's data and `NULL` values for all columns of the right table.
- If a row in the right table has no match in the left table, the result set includes the right row's data and `NULL` values for all columns of the left table.
- The `FULL JOIN` and `FULL OUTER JOIN` keywords are equal - the `OUTER` keyword is optional.

![[Full_Join.png]]

**Syntax**
```sql
SELECT column_name(s)
FROM table1
FULL JOIN table2
ON table1.column_name = table2.column_name
WHERE condition;
```

## CROSS JOIN
- SQL `CROSS JOIN` creates a Cartesian product of two tables, meaning it returns every possible combination of rows from both tables. 
- It does not use a join condition. 
- The total number of rows in the result is the number of rows in the first table multiplied by the number of rows in the second table. 
- It is useful for generating all combinations of data.

![[cross_join.png]]

**Syntax**
```sql
SELECT * FROM table1
CROSS JOIN table2;
```

## SELF JOIN
- A self join is a regular join, but the table is joined with itself.

**Syntax**
```sql
SELECT column_name(s)
FROM table1 T1, table1 T2
WHERE condition;
```
Here, `T1` and `T2` are aliases for the same table.

**Example Usage**
```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID
AND A.City = B.City
ORDER BY A.City;
```
> Here, `<>` is the not equal to operator. It is used to remove duplication of rows while performing self joins and ensure the comparison doesn't happen with the same row.
