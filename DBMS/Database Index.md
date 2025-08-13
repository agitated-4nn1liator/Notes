- Database index is a powerful tool used in the background of a database to speed up querying.
- They provide methods to quickly lookup data, making retrieval much faster.
- An index is a pointer to data in a table.

**Purpose:**
- Indexes allows databases to quickly find rows with specific column values without scanning the entire table, which optimizes query performance for large datasets.
- This is similar to how an index in a book lets you locate information by topic without reading every page, or how using an index we can easily access an element in an array.

**How it works:**
- The index stores key values along with pointers to the record's physical locations.
- When a query is executed using the indexed columns, the database engine searches the index to locate the data instantly instead of a full table scan.
# How Are Indexes Created
- The syntax for creating an index will vary depending on the database. 
- However, the syntax typically includes a `CREATE` keyword followed by the `INDEX` keyword and the name we’d like to use for the index. 
- Next should come the `ON` keyword followed by the name of the table that has the data we’d like to quickly access. 
- Finally, the last part of the statement should be the name(s) of the columns to be indexed.

**Syntax:**
```sql
CREATE INDEX <index_name>
ON <table_name> (column1, column2, ...)
```

**For example**, if we would like to index phone numbers from a `customers` table, we could use the following statement:
```sql
CREATE INDEX customers_by_phone
ON customers (phone_number)
```

> [!Note]
> Updating a table with indexes takes more time than updating a table without (because the indexes also need an update). So, only create indexes on columns that will be frequently searched against.

