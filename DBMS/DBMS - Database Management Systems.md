- Used to manage databases using SQL(Structured Query Language).
- It is a software that allows to create, update and retrieve the data in an organized way while also providing security to the database.
- For example, SQL server, `MySql`, `PostgreSql`, Oracle, etc.
## Terminologies
1. **Database:** A structured collection of data, usually organize din tables.
2. **Table:** The basic unit of data storage, organized in rows and columns. Also known as a schema.
3. **Schema:** It is a structured organization or framework that defines how data is arranged.
4. **Fields:** They are the columns and represent a specific attribute.
5. **Records(Tuples):** They are rows and represent a record or an entry.
6. **Primary Key:** A unique identifier for each row in the table, ensuring data integrity.
7. **Foreign key:** A field in one table that references the primary key of another table, establishing a relationship.
## ACID Properties
**Atomicity, Consistency, Isolation, and Durability (ACID)** are the four essential properties that guarantee reliable processing of database transactions.

**Atomicity:**
- Ensures that a transaction is treated as a single indivisible unit.
- Either all of the operations in the transaction are completed successfully, or none are applied at all.
- If any operation fails, the entire transaction is rolled back, leaving the database unchanged.

**Consistency:**
- Guarantees that a transaction brings the database from one valid state to another, maintaining all pre-defined rules, constraints and data integrity.
- Transactions can not leave the database into partially completed or invalid state.

**Isolation:**
- Ensures that the operations of one transaction are isolated from those of concurrent transactions.
- This implies that the intermediate states of a transaction are invisible to other transactions.

**Durability:**
- Guarantees that once the transaction is completed, its changes are permanent and will survive system failures, crashes or power loss.
- The committed data is safely stored, typically using transaction logs or backups.
## Types of Databases
### 1. Relational Database
- It organizes data into tables made up of rows and columns.
- Each table represents a specific entity.
- Each row in the table is a unique record identified by a primary key.
- The columns define the attributes of the data.
- The relationship between different tables are established through keys - typically primary and foreign keys. This allows data from different tables to be connected and queried together.
- These databases are built on the relational model introduced by E.F. Codd in 1970.
- For example, `MySQL`, Oracle, Microsoft SQL Server, `PostgreSQL`, and `SnowFlake`.

**Key Features:**
- Data is stored in highly structured tables.
- Relationship between data points is explicitly defined, making it easy to query and analyze related data.
- They support ACID properties (Atomicity, Consistency, Isolation, Durability) to ensure transaction reliability and data integrity.
### 2. Non-Relational Databases
- They are also known as `NoSQL` databases.
- They do not use the table-based, row-and-column structure of relational databases.
- They employ a variety of flexible data models tailored to specific types of data and application requirements.
- For example, `MongoDB`, Cassandra, Apache, `DynamoDB`, and Redis.
#### Key Characteristics:
**1. Schema Flexibility:**
- Non-relational databases have little to no fixed schema, allowing each record or document to have a different structure.
- This makes them ideal for handling unstructured or semi-structured data, such as JSON (JavaScript Object Notation) documents, logs or multimedia files.

**2. Data Models:** Non-relational databases support various data models:
- **Key-value stores:** Store data as pairs of keys and values.
- **Document stores:** Store data as document where each document(often JSON or XML - Extensive Markup Language) can have different structure.
- **Column-family stores:** Store data in columns rather than rows. Useful for large datasets.
- **Graph databases:** Store data as nodes and edges, ideal for representing and querying complex relationships.

**3. Scalability:**
- They are designed for horizontal scaling(scaling-out, adding more resources rather than upgrading the current ones).
- NoSQL can easily distribute data across multiple servers to handle large volumes and high velocity data.
#### Advantages
- **Flexibility:** Easily adapt to changing data requirements without costly schema migrations.
- **Scalability:** Handle large amounts of data and high traffic by distributing data across multiple servers.
- **High availability:** Many NoSQL databases are designed for distributed environments, providing fault tolerance and continuous availability.
#### Disadvantages
- **Limited query capabilities:** Often lack the advanced querying and transaction features of relational databases.
- **Consistency trade-offs:** Some NoSQL databases prioritize availability and partition tolerance over strict consistency (as per the CAP theorem).
- **Learning curve:** Different data models and APIs may require new skills for developers familiar with SQL.