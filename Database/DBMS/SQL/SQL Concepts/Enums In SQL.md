- `ENUM`, short for enumeration, is a special datatype used to define a set of named constants.
- An `ENUM` in SQL is a data type that restricts a column to a fixed, predefined list of values.
- It improves data integrity (you can not insert arbitrary strings).

# `enums` in `MySQL`
- `MySQL` has a native Enum type for columns.
- Value are defined inline when the columns are created.

**For example,**
```sql
CREATE TABLE tickets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    seat_number VARCHAR(10),
    ticket_class ENUM('Economy', 'Business', 'First') NOT NULL
);

INSERT INTO tickets (seat_number, ticket_class) VALUES
('A1', 'Economy'),
('A2', 'Business');
```
> Only the defined values can be assigned to the column. Other values default to empty strings or an error in strict mode.

**Storage and Behavior**
- Each `enum` value is internally stored as a **tiny integer** (1-based index), but you query with the string.
- Sorting follows the index order, not the alphabetical order of the string.
- An `enum` can have a maximum of 65, 535 members.
- To change the list of values, you must `ALTER TABLE` the column, which can be expensive since the table may be rebuilt.
# `enums` in `PostgreSQL`
- `PostgreSQL` treats `enums` as full user-defined data types, not just a column modifier.
- Unlike `MySQL`, we define the `enum` type separately and not on the column.

**For example,**
```sql
-- Define the enum type
CREATE TYPE status_type AS ENUM (
    'pending', 'approved', 'rejected'
);

-- Use it in a table
CREATE TABLE applications (
    id SERIAL PRIMARY KEY,
    status status_type NOT NULL DEFAULT 'pending'
);

INSERT INTO applications (status) VALUES
('pending'),
('approved');
```

You can later add or remove values from the `enum` using the `ALTER TYPE`, which is more flexible than `MySQL`.
**For example,**
```sql
ALTER TYPE status_type ADD VALUE 'cancelled';
```

**Storage and Behavior**
- Values are stored internally using a compact binary representation (roughly 4 bytes per value) and mapped to an internal ordering.
- `PostgreSQL` does not expose the numeric index directly, you can not cast the values into an integer like in `MySQL`.
- Adding new values in the middle is supported, though it is constrained by the underlying OID-to-ordering rules.
# `enums` In SQL SERVER
SQL Server lacks a built-in `enum` type. Instead, we need to simulate `enums` using:
- A `CHECK` constraint on a `VARCHAR` or `CHAR` column, or
- A reference table (e.g., `Status(id, name)`) with a foreign key.

**Example with `CHECK` constraint**
```sql
CREATE TABLE orders (
    id INT IDENTITY PRIMARY KEY,
    status VARCHAR(20) NOT NULL
        CONSTRAINT chk_status CHECK
            (status IN ('Pending', 'Shipped', 'Delivered', 'Cancelled'))
);
```
> Here, inserting an invalid value (e.g., 'Unknown') will fail.

**Example with lookup table**
```sql
CREATE TABLE order_status (
    id INT PRIMARY KEY,
    name VARCHAR(20) NOT NULL UNIQUE
);

INSERT INTO order_status VALUES
(1, 'Pending'),
(2, 'Shipped'),
(3, 'Delivered');

CREATE TABLE orders (
    id INT IDENTITY PRIMARY KEY,
    status_id INT NOT NULL REFERENCES order_status(id)
);
```
> This approach is more normalized and easier to extend or join against, but requires an extra join in the queries.
> Like SQL Server, Oracle also doesn't have any support for `enums` and we need to simulate it using `CHECK` or lookup tables.

