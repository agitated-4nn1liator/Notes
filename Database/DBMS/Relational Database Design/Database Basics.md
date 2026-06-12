# Database
- A database is an organized collection of data that can be easily accessed, managed, and updated.
- Databases are managed by Database Management Systems (DBMS) such as MySQL, PostgreSQL, Oracle, or SQL Server.

**Features**
- Stores large amount of data efficiently.
- Allows quick searching and retrieval.
- Ensures data consistency and security.
- Supports multiple users accessing data at the same time.
## Types of Databases
### Relational Database
- Represents related sets of data
- Linked using relationships
- Designed for easy update, addition, and removal of 

A relational database organizes data into tables that are linked by relationships.

Each table has rows (records) and columns (fields), and tables can be connected using keys (like primary keys and foreign keys).

The "relational" part means data is structured so that relationships between tables can be defined and queried.

**Features**
- *Normalization:* Data is stored efficiently by reducing duplication.
- *SQL(Structured Query Language):* Used to query and manipulate data.
- *Transaction:* Supports ACID properties (Atomicity, Consistency, Isolation, and Durability) to ensure reliability.

**Examples:** `MySQL`, `PostgreSQL`, Oracle Database, Microsoft SQL Server.
### Data Warehouse
- Based on a large central table with other linked tables
- Fewer tables but have more records
- Used for reporting

A data warehouse is a large, centralized repository designed for analytics and reporting, not day-to-day operations.

It collects data from multiple sources (like relational databases, CRM systems, ERP systems) and organizes it for business intelligence.

**Features**
- *Subject-oriented:* Organized around key business areas (sales, finance, marketing).
- *Historical Data:* Stores large volumes of past data for trend analysis.
- *Read-Optimized:* Designed for complex queries and reporting, not frequent updates.
- *ETL Process (Extract, Transform, Load):* Data is cleaned and transformed before being loaded into the warehouse.

**Examples:** Amazon Redshift, Google `BigQuery`, `Snowflake`, Microsoft Azure Synapse.
# Entities
- An entity is something in the real world that you want to store information about in a database.
- Think of it as a thing, person, place, or concept that has data associated with it.
- In a relational database, each entity is usually represented by a table.
# Attributes
- An attribute is a property or characteristic of an entity.
- In a database table, attributes are represented as columns.
- Each attribute describes one aspect of the entity.
