- In SQL, `Booleans` are handled differently depending on database systems.
- The isn't a single universal `boolean` type across all platforms.

**Boolean Support By Database**

| **Database Systems** | **Boolean Support**                                                          | **Typical Values**              |
| -------------------- | ---------------------------------------------------------------------------- | ------------------------------- |
| `MySQL`              | No native `Boolean` type. `Boolean` is treated as a synonym for `TINYINT(1)` | 0 (false), 1 (true)             |
| `PostgreSQL`         | Has a proper `Boolean` type                                                  | `TRUE`, `FALSE`, `NULL`         |
| `SQL Server`         | No `Boolean` type. Use `BIT`                                                 | 0 (false), 1 (true), and `NULL` |
| `Oracle`             | No `Boolean` type, Use `NUMBER(1)` or `CHAR(1)`                              | `0/1`, or `Y/N`                 |
**Example**
`MySQL`
```sql
CREATE TABLE Users (
	UserID INT PRIMARY KEY,
	IsActive BOOLEAN
);
-- Internally stored as TINYINT(1)
INSERT INTO Users VALUES (1, TRUE), (2, FALSE);
```
`PostgreSQL`
```sql
CREATE TABLE Users (
	UserID INT PRIMARY KEY,
	IsActive BOOLEAN
);
INSERT INTO Users VALUES (1, TRUE), (2, FALSE);
```
`SQL Server`
```sql
CREATE TABLE Users (
	UserID INT PRIMARY KEY,
	IsActive BIT
);
INSERT INTO Users VALUES (1, 1), (2, 0);
```
