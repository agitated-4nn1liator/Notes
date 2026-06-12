- It stands for Structured Query Language.
- It is a standard language for accessing and manipulating data in a relational database.
- Used to perform CRUD operations (Create, Read, Update, Delete).

![[Database.png | center]]
# SQL Commands - Databases
```sql
SHOW DATABASES;
```
- Displays a list of all databases available on the database server.
- Used to view all the databases you can access on the system.
****
```sql
CREATE DATABASE DB_name;
```
- Creates a new and empty database named `DB_name`.
****
```sql
USE DB_name;
```
- Switches the context to the specified database, `DB_name`;
- All subsequent operations, like creating and altering tables, will be performed in this database.
****
```sql
DROP DATABASE DB_name;
```
- Deletes the database named `DB_name` from the database server.
# SQL Commands - Tables
```sql
SHOW TABLES;
```
- Lists all the tables currently present in the selected database.
****
```sql
DESCRIBE table_name;
```
- Displays the structure of the specified table, including the column names, data types and constraints.
- It helps you understand the schema of the table.
****
```sql
DROP TABLE table_name;
```
- Completely removes the table from the database.
- Generally can not be rolled back unless the database supports transactional DDL(like `PostgreSQL`).
## CREATE TABLE Command
- Used to create a new table in the selected database.
- You specify the table name and specify its column names, data types and constraints.
### Creating a new table from scratch
**For example;**
```sql
CREATE TABLE Customer(
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(50),
    LastName VARCHAR(50),
    Country VARCHAR(50),
    Age INT CHECK (Age >= 0 AND Age <= 99),
    Phone VARCHAR(10)
);
```
> In the above example, if any new entry contains value of Age that doesn't satisfy the CHECK condition, the entry will not be added to the table.
### Creating a new table from an existing table
**SQL syntax:**
```sql
CREATE TABLE new_table AS
SELECT * FROM existing_table;
```
- This statement creates a new table named `new_table` and copies the structure and data from the `existing_table`.
- Constraints, like `PRIMIARY KEY`, `FOREIGN KEY`, `UNIQUE`, etc., are not copied - only the column names and types are.

**Create a full copy (structure + data):**
```sql
CREATE TABLE CustomerBackup AS
SELECT * FROM Customer;
```
**Create a new table with only selected columns:**
```sql
CREATE TABLE CustomerNames AS
SELECT CustomerID, CustomerName, FROM Customer;
```
**Create a new table with filtered rows:**
```sql
CREATE TABLE USCustomers AS
SELECT * FROM Customer WHERE Couontry = "USA";
```
**Create a new table with structure only (no data):**
```sql
CREATE TABLE new_table AS 
SELECT * FROM existing_table WHERE 1 = 0;
```
> This statement copies the column structure of the table but no rows.
### Important points about CREATE statement
1. **Adding constraints:** The statement can be used to define constraints like `NOT NULL`, `DEFAULT`, and `UNIQUE`. For example, `Age INT NOT NULL`.
2. **Handling table existence:** If the table with the same name already exists, SQL will throw an error. To handle it, you can use `IF NOT EXISTS` clause. For example, `CREATE TABLE IF NOT EXISTS Customer (...);`.
## ALTER TABLE Command
- After creation of the table, if you need to change the structure of the table, use the `ALTER TABLE` statement.
- The `ALTER TABLE` statement is used to add, delete, or modify columns in an existing table.
- The `ALTER TABLE` statement is also used to add and drop various constraints on an existing table.

**ADD COLUMN**
```sql
ALTER TABLE table_name
ADD column_name datatype;
```
**DROP COLUMN**
```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```
> Some database systems do not allow deletion of a column.

**RENAME COLUMN**
```sql
ALTER TABLE table_name
RENAME COLUMN old_name to new_name;
```
**ALTER/MODIFY DATATYPE**
- SQL Server / MS Access:
```sql
ALTER TABLE table_name
ALTER COLUMN column_name datatype;
```
- My SQL / Oracle (prior version 10G):
```sql
ALTER TABLE table_name
MODIFY COLUMN column_name datatype;
```
- Oracle 10G and later
```sql
ALTER TABLE table_name
MODIFY column_name datatype;
```
## INSERT INTO Command
- Used to add new rows of data(records) in the table.

There are 2 ways to write the `INSERT INTO` command:
1. Specify both the column names and the values to be inserted. This makes the insertion helpful in cases where you need to insert values into specific column only.
```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...), ...;
```
2. If you need to insert values for all the column in the table, there is no need to specify the column names.
```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...), ...;
```

**For example;**
```sql
INSERT INTO Customer (CustomerID, CustomerName, LastName, Country, Age, Phone)  
VALUES (1, 'Shubham', 'Thakur', 'India','23','xxxxxxxxxx'),  
       (2, 'Aman ', 'Chopra', 'Australia','21','xxxxxxxxxx'),  
       (3, 'Naveen', 'Tulasi', 'Sri lanka','24','xxxxxxxxxx'),  
       (4, 'Aditya', 'Arpan', 'Austria','21','xxxxxxxxxx'),  
       (5, 'Nishant. Salchichas S.A.', 'Jain', 'Spain','22','xxxxxxxxxx');
```
## SELECT Statements
- Select queries are used to retrieve data from the database.

**Syntax:**
```sql
SELECT column1, column2, ... FROM table_name;
```

**Selecting specific columns:**
```sql
SELECT CustomerName, LastName
FROM Customer;
```
**Selecting all columns:**
```sql
SELECT * FROM Customer;
```
**SELECT statement with WHERE clause:**
```sql
SELECT CustomerName
FROM Customer
WHERE Age = 21;
```
> This query retrieves all the `CustomerName` from Customer table whose Age is 21.
### SELECT Statement With GROUP BY Clause
Consider the following Orders table:
![[Orders_table.png | 200]]
To retrieve the number of orders placed by each customer from the Orders table, we can use the following query:
```sql
SELECT CustomerID, COUNT(*) AS order_count
FROM Orders
GROUP BY CustomerID;
```
**Output:**
![[group_by.png | 350]]
**Explanation:**
- `COUNT(*)`: Counts each unique occurrence in the `CustomerID` in `Orders` table and stores it in a new column named `order_count`.
- `GROUP BY CustomerID`: It groups the rows in the Orders table by each unique `CustomerID` and calculates `COUNT(*)` for each of them.
### SELECT Statement With HAVING Clause
Consider the following `Employee` table:
![[Employee_table.png | 500]]
To select the department that has a collective salary of more than 50000, you can use the following query.
```sql
SELECT Department, SUM(Salary) AS Salaray
FROM Employee
GROUP BY Department
HAVING SUM(Salary) >= 50000;
```
**Output:**
![[having_clause.png | 400]]
### SELECT Statement With ORDER BY Clause
```sql
SELECT * FROM table_name ORDER BY column_name <DESC/ASC>;
```
> In the above query, choose `DESC` for descending order and `ASC` for ascending order.
### TIPS for SELECT Statement
| **Goal**            | **Technique**                                                   |
| ------------------- | --------------------------------------------------------------- |
| Fetch unique values | `SELECT DISTINCT column_name FROM table_name;`                  |
| Limit result rows   | `SELECT * FROM table_name LIMIT <int>;` (`MySQL`, `PostgreSQL`) |
| Aliases for clarity | `SELECT column_name AS <alias> FROM table_name;`                |
## UPDATE Statement
- It is used to modify the existing records of the table.
- In the syntax of UPDATE statement, WHERE clause is very important. If it is omitted, all the records will be updated.

**Syntax:**
```sql
UPDATE table_name
SET colum1 = value1, column2 = value2, ...
WHERE condition;
```
## DELETE Statement
**To delete the entire records of the table:**
```sql
DELETE FROM table_name;
```
****
**To delete specific entry from the table:**
```sql
DELETE FROM table_name
WHERE condition;
```