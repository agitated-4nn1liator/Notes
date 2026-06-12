# Derived Tables
- A derived table is a temporary result set created by a subquery within the `FROM` clause of a main SQL query. 
- It acts like a virtual table for the duration of that single query's execution, allowing for complex operations like aggregation and filtering to be encapsulated.

- **Temporary Scope:** It exists only for the life of the query in which it is defined and is not stored physically in the database.
- **Iniline Definition:** The subquery that forms the derived table is placed directly within the `FROM` clause and must be enclosed in parantheses.
- **Mandatory Alias:** An alias must be assigned to the derived table so that it can be referenced by the outer query, just like any other table.

**Syntax**
```sql
SELECT
    column_list
FROM
    (
        -- Inner query defines the derived table
        SELECT
            inner_column1,
            inner_column2
        FROM
            source_table
        WHERE
            condition
    ) AS derived_table_alias -- Alias is mandatory
WHERE
    derived_table_alias.inner_column1 > some_value;
```

> [!Alternative]
> For more complex scenarios, Common Table Expressions (CTEs) (defined using the `WITH` clause) are often preferred over derived tables as they can be referenced multiple times within the same query and generally offer better readability.
# Subqueries
- A subquery is a query nested inside another SQL query.
- It’s used when you need results from one query to filter or calculate values in another.

It can appear in:
- The `WHERE` clause (most common).
- The `FROM` clause (as a derived table).
- The `SELECT` clause (to return a single value).

**Single-row Subqueries**
- Returns only one value.
*For example,*
```sql
SELECT Name, Salary
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary) FROM Employees
);
```
- Finds employees earning more than the overall average.

**Multi-row Subqueries**
- Returns multiple rows.
*For example,*
```sql
SELECT Name
FROM Employees
WHERE DepartmentID IN (
    SELECT DepartmentID FROM Departments WHERE Location = 'Mumbai'
);
```
- Finds employees in departments located in Mumbai.
## Types Of Subqueries
### Correlated Subqueries
- A subquery that dependes on values from the outer query.
- Runs once for each row of the outer query.

**For example,**
```sql
SELECT Name, Salary
FROM Employees e
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
    WHERE DepartmentID = e.DepartmentID
);
```
- Compares each employee’s salary to their own department’s average.
### Non-Correlated Subqueries
- A subquery that runs independently of the outer query.
- It produces a result set (often a single value or a list) that the outer query uses.
- It is executed once, and the result is reused by the outer query.

**For example,**
```sql
SELECT Name, Salary
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary) FROM Employees
);
```
### Key Differences

| **Aspect** | **Non-Correlated Subqueries** | **Correlated Subqueries** |
| -- | -- | -- |
| **Dependency** | Independent of outer query | Depends on outer query row |
| **Execution Frequency** | Runs once | Runs for each row of the outer query |
| **Performance** | Usually faster | Can be slower if large dataset |
| **Use Case** | Gloabal comparisons (e.g., overall average) | Row-specific comparisons (e.g., department average) |
## How Subqueries Are Executed
**Non-Correlated Subqueries**
- The inner query runs first.
- Its result is passed to the outer query.

**Correlated Subquery**
- The outer query runs row by row.
- For each row, the inner query executes using that row's values.
- This can be slower if not indexed properly, because the subquery may run many times.
# Subqueries Vs Joins

| **Aspect** | **Subqueries** | **Joins** |
| -- | -- | -- |
| **Execution** | Non-correlated subqueries run once; correlated subqueries may run row by row, which can be slower. | Joins combine tables directly, often using efficient algorithms (nested loops, hash joins, merge join). |
| **Optimizer Behavior** | Modern SQL engines often rewrite subqueries into joins internally. Performance differences may vanish. | Joins are usually the optimizer’s “native” way of combining data, so they often get the best execution plan. |
| **Index Usage** | Correlated subqueries may not leverage indexes well unless carefully written. | Joins typically make better use of indexes, especially on foreign keys. |
| **Readability** | Subqueries can be clearer for filtering or existence checks. | Joins are clearer when retrieving related data across multiple tables. |
| **Scalability** | Correlated Subqueries can degrade with large datasets. | Joins scale better with large datasets and complex queries. |

**Use Joins when:**
- You need to combine data from multiple tables.
- You’re working with large datasets and want efficient execution.
- You want to leverage indexes on foreign keys.

**Use Subqueries when:**
- You need to filter based on a single derived value (e.g., employees above average salary).
- You want readability for simple conditions (`IN`, `EXISTS`).
- You’re working with smaller datasets where performance differences are negligible.

> [!Risks and Tradeoffs]
> - Correlated subqueries can be slow because they re-execute for each row.
> - Joins can produce large result set if not carefully filtered.
> - Always chwck with `EXPLAIN` or `EXPLAIN_ANALYZE` to see how database optimizer is executing the query - sometimes it reqrites subqueries into joins automatically.
