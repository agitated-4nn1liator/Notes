# CASE WHEN
- The `CASE WHEN` expression in SQL is a powerful conditional construct that lets you apply if-then-else logic directly inside queries. 
- It’s often used to transform values, categorize data, or apply conditional rules without writing separate queries.
- CASE evaluates conditions in order and stops at the first match.
- Always include an ELSE to handle unmatched cases (otherwise it returns NULL).
- Works in most SQL dialects (MySQL, PostgreSQL, SQL Server, Oracle).
- Useful for data transformation, categorization, conditional formatting, and dynamic logic inside queries.

**Syntax**
```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ...
    ELSE default_result
END
```
- `WHEN` → specifies a condition to check.
- `THEN` → specifies the value/result if the condition is true.
- `ELSE` → optional, specifies the default value if none of the conditions match.
- `END` → closes the CASE expression.

**For example**
```sql
SELECT name,
       department,
       CASE department
           WHEN 'HR' THEN 'Human Resources'
           WHEN 'IT' THEN 'Information Technology'
           ELSE 'Other'
       END AS dept_full_name
FROM employees;
```

**When You Can Use CASE**
- *Select clause:* to display conditional values.
- *ORDER BY clause:* to sort rows differently based on conditions.
- *GROUP BY clause:* to group rows conditionally.
- *WHERE clause:* to apply dynamic filters.
## Practical Examples
### Categorizing Salaries
```sql
SELECT name, salary,
       CASE
           WHEN salary > 100000 THEN 'High'
           WHEN salary BETWEEN 50000 AND 100000 THEN 'Medium'
           ELSE 'Low'
       END AS salary_category
FROM employees;
```
### Handling NULL Values
```sql
SELECT name,
       CASE
           WHEN phone IS NULL THEN 'No Phone'
           ELSE phone
       END AS contact_info
FROM users;
```
### Nested CASE
```sql
SELECT name,
       CASE
           WHEN status = 'Active' THEN
               CASE
                   WHEN last_login > '2026-01-01' THEN 'Recently Active'
                   ELSE 'Active but Inactive Recently'
               END
           ELSE 'Inactive'
       END AS user_status
FROM users;
```
