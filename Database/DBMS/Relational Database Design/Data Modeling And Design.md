# Data Modeling
- Process of analyzing data requirements and identifying the objects to be used for a database.
- A data model is created, similar to a class model.
## Data Model Types
There are three types of data model - Conceptual, Logical, and Physical.
### Conceptual Data Model
- High Level
- Relationships between objects
- Usually just names or concepts
### Logical Data Model
- Objects at a more detailed level
- Contains information for each object
### Physical Data Model
- Describes the internal schema of the database
- Contains actual table names, column names, keys, relationships
# Constraints
- When designing a database, constraints are rules applied to tables and columns to ensure the accuracy, consistency, and reliability of data. 
- They act like safeguards that prevent invalid or inconsistent data from being stored.
## Types of Constraints
### Primary Key Constraint
- Ensures each row in a table is uniquely identifiable.
- A primary key column cannot have NULL values and must be unique.
### Foreign Key Constraint
- Establishes a link between two tables.
- Ensures that the value in one table matches a value in another (referential integrity).
### Unique Constraint
- Ensures all values in a column are different.
- Unlike primary keys, a table can have multiple unique constraints.
### NOT NULL Constraint
- Prevents a column from having empty (NULL) values.
- Ensures that important fields always contain data.
### Check Constraint
Ensures that values in a column meet a specific condition.
### Default Constraint
Provides a default value for a column if none is specified.

**Example in SQL**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age > 0),
    Country VARCHAR(50) DEFAULT 'India'
);
```