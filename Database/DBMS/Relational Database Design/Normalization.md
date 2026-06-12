- Normalization is the process of structuring a relational database to reduce redundancy and improve data integrity.
- The idea is to break down large, complex tables into smaller, related tables.
- This ensures that data is stored efficiently and consistently.

**Goals of Normalization**
- *Avoid duplication:* Prevents storing the sane data into multiple places.
- *Ensure consistency:* If data changes, it only needs to be updated in one place.
- *Improve efficiency:* Queries run faster because the database is cleaner.
- *Maintain integrity:* Relationships between data are clear and logical.
# Normal Forms (Levels of Normalization)
## First Normal Form (1NF)
A table is said to be in first normal form, if:
- there are no repeated rows of data.
- columns only contain a single value.
- the table has a primary key (does not have to be a single column, can also be a combination of multiple columns).

**Example:** Instead of storing multiple phone numbers in one column, create separate rows.
## Second Normal Form (2NF)
- Must already satisfy 1NF.
- Every non-key attribute must be functionally dependent on the whole primary key.
- It uses foreign keys - a field that relates to a primary ley in another table.

**Example:** In a table with (`StudentID`, `CourseID`) as the key, attributes like `StudentName` should not be stored there—it belongs in the Student table.
## Third Normal Form (3NF)
- Must already satisfy 2NF.
- No transitive dependencies (non-key attributes must be dependent on the primary key and primary key only).

**Example:**
- Column A determines Column B.
- Column B determines Column C.
- Therefore, A -> B -> C.
- Column A determines Column C.
- This dependency should be removed.
## Boyce-Codd Normal Form (BCNF)
- A stricter version of 3NF.
- Every determinant (attribute that defines another) must be a candidate key.
