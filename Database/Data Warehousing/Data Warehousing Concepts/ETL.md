# ETL
- ETL stands for Extraction, Transformation, and Loading.
- It’s the process used to move data from source systems into a data warehouse, ensuring it is clean, consistent, and ready for analysis.
## Extraction
- Pulling data from multiple source systems (databases, ERP, CRM, flat files, APIs) into the staging layer for further processing.
- It aims to collect raw data in its original form.

**Challenges**
- Handling heterogeneous sources (different formats, structures).
- Managing large volumes of data efficiently.
- Ensuring minimal disruption to operational systems.
## Transformation
- Converting raw data into a consistent, usable format.

**Steps**
- Data cleansing (remove duplicates, fix errors).
- Standardization (consistent units, formats, codes).
- Integration (combine data from multiple sources).
- Aggregation (summarize for analysis).

**Challenges**
- Complex business rules.
- Maintaining data quality across diverse sources.
- Performance overhead for large transformations.
## Loading
- Moving the transformed data into the target data warehouse or data mart.

**Types**
- *Full Load:* Replaces all data.
- *Incremental Load:* Adds only new or changed data.

**Challenges**
- Ensuring efficient loading without downtime.
- Handling large-scale batch loads.
- Maintaining referential integrity and indexes.
## Challenges With Traditional ETL
- *Batch-Oriented:* Traditional ETL often runs in scheduled batches (e.g., nightly), which delays access to fresh data.
- *Scalability Issues:* Struggles with massive data volumes (big data, IoT).
- *Complexity:* Requires heavy coding and maintenance for transformations.
- *Rigidity:* Hard to adapt quickly to new sources or changing business rules.
- *Performance Bottlenecks:* Large transformations can slow down pipelines.
- *Cost:* High infrastructure and skilled labor requirements.
- *Limited Real-Time Support:* Not ideal for streaming or real-time analytics.
# ELT
- Extraction, Loading, and Transformation
- It’s a modern alternative to the traditional ETL (Extract, Transform, Load) process. The key difference is the order of operations.
- In ETL, data is transformed before loading into the warehouse.
- In ELT, raw data is loaded first into the warehouse, and transformations happen inside the warehouse using its processing power.
## Steps In ELT
**Extraction**
- Pull raw data from source systems (databases, APIs, files).
- Same as ETL.

**Loading**
- Load raw data directly into the target warehouse or data lake.
- No transformation yet — just ingestion.

**Transformation**
- Transformations (cleansing, aggregation, standardization) are applied within the warehouse using SQL, scripts, or built-in processing engines.
- Leverages the warehouse’s scalability and parallel processing.

| **Challenges Addressed** | **ETL** | **ELT** |
| -- | -- | -- |
| **Scalability** | Transformation happens outside the warehouse, often on limited ETL servers → bottlenecks. | Transformation happens outside the warehouse, often on limited ETL servers → bottlenecks. |
| **Performance** | Large transformations slow down pipeline | Warehouses (like Snowflake, BigQuery, Redshift) are optimized for fast queries and transformations. |
| **Flexibility** | Rigid pipelines, changes require re-engineering | Raw data is already in the warehouse, so transformations can be redefined or rerun without re-extraction. |
| **Real time and modern data needs** | Batch-oriented, delays fresh data availability. | Better suited for streaming and near real-time ingestion. |
| **Cost & Maintenance** | Requires separate ETL infrastrucuture and tools. | Simplifies architecture by consolidating processing inside the warehouse. |
## ETL vs ELT
**ETL (Schema On Write)**
- Transformations happen before loading
- Best for traditional, structured data warehouses
- Ensures clean, consistent data at storage time

**ELT (Schema On Read)**
- Raw data is stored first, transformations happen inside the warehouse
- Useful when dealing with large, diverse, or semi-structured data (JSON, logs, IoT streams)
- Cloud warehouses (Snowflake, `BigQuery`, Redshift) can handle transformations efficiently at query time

ELT is especially useful when:
- You need fast ingestion of raw data (e.g., streaming IoT or clickstream data).
- You want to store all data first and decide later how to structure it.
- You rely on cloud-native warehouses that scale easily for transformations.
- You need flexibility to redefine transformations without re-extracting data.
## Schema On Read vs Schema On Write
These two approaches describe when and how data structure (schema) is applied in a data system.
### Schema on Write
- The schema is applied before data is written into storage.
- Data is cleaned, validated, and transformed during ETL, then stored in a structured format.
- ELT aligns naturally with schema on read environments and modern cloud warehouses.

**Characteristics**
- Rigid, predefined schema
- Ensures consistency and quality at the time of storage
- Common in traditional DWs

**Advantages**
- High data quality and consistency
- Optimized for fast queries (data is already structured)

**Disadvnatages**
- Slower ingestion (data must be transformed first)
- Less flexible for unstructured or semi-structured data
### Schema on Read
- Schema is applied only when data is read or queried.
- Raw data is stored as-is (often in a data lake), and structure is imposed at query time.

**Characteristics**
- Flexible, supports structured, semi-structured data
- Common in big data and data lakes

**Advantages**
- Fast ingestion (just load raw data)
- Adaptable to new data sources and formats

**Disadvantages**
- Queries may be slower (schemas applied at runtime)
- Risk of inconsistent interpretations if schema definitions vary
# Types of ETL
## Intial ETL
- The initial ETL refers to the first full load of data from source systems into a new data warehouse.
- It’s the starting point of populating the warehouse.
- Unlike incremental ETL (which only loads new or changed data), initial ETL loads all historical and current data from the sources.
- This step establishes the baseline dataset for analytics and reporting.

**Example**
Suppose a retail company is building its first warehouse:
- *Extract:* Pulls 10 years of sales, inventory, and customer data from multiple systems.
- *Transform:* Cleans product codes, standardizes currencies, and merges duplicate customer records.
*Load:* Bulk loads all this data into the warehouse, creating the foundation for analytics.
## Incremental ETL
- Incremental ETL refers to the ongoing process of loading only new or changed data from source systems into the data warehouse after the initial ETL has already populated the baseline dataset.
- Instead of reloading everything, it updates the warehouse with the latest changes (DW Refresh).

**Example**
A retail company runs incremental ETL nightly:
- *Extract:* Pulls only sales transactions from the last 24 hours.
- *Transform:* Standardizes product codes and currency for those new records.
- *Load:* Inserts them into the warehouse’s sales table, updating totals and indexes.
### Incremental ETL Patterns
When designing ETL processes, there are four common data loading patterns used to move data into a warehouse.
#### Append
- New records are simply added to the target table without modifying existing data.
- Typically used for transactional data like sales logs, clickstreams, or sensor readings.

**Advantages**
- Simple and fast
- Preserves historical data

**Disadvantages**
- Table size grows quickly
- Requires good indexing to maintain query performance
#### In-Place Update
- Existing records in the warehouse are updated with new values when changes occur.
- Typically used for Master data (e.g., customer addresses, product details)

**Advantages**
- Keeps data current and accurate
- Saves storage space (no duplicates)

**Disadvantages**
- Loses historical changes unless tracked separately
- More complex ETL logic to detect and update records
#### Complete Replacement
- The entire target table is dropped/reloaded with fresh data from the source.
- Typically used for small reference tables (e.g., currency codes, product categories).

**Advantages**
- Ensures consistency with source
- Simplifies ETL logic (no need to track changes)

**Disadvantages**
- Inefficient for large tables
- Risk of downtime during reload
#### Rolling Append
- New records are appended, while old records beyond a certain time window are removed.
- Typically used for time-bound data like logs, sensor readings, or temporary staging tables.

**Advantages**
- Controls table size
- Keeps only relevant, recent data

**Disadvantages**
- Historical data is lost after the retention window
- Requires careful design to avoid deleting needed records
# Data Transformation
**Goals of Transformation**
- Uniformity of data for BI and analytics
- Restructuring of unstructured data
## Common Transformation Models
### Data Value Unification
- Standardizing values that represent the same concept but are expressed differently in different data sources.
- This ensures consistency across sources, making analysis reliable.
- It requires mapping rules and handling ambiguous values.

**For example,** converting “IN”, “India”, and “IND” all into “India”.
### Data Types and Size Unification
- It involves converting data into consistent types and sizes across systems.
- It prevents types mismatch and query errors.
- Risk of trucation or loss of precision if not carefully designed.

**For example,** Changing VARCHAR(50) in one source and TEXT in another into a unified VARCHAR(100) in the warehouse.
### De-Duplication
- Identifying and removing duplicate records.
- Improves data quality and avoids double-counting.
- Requires robust matching logic (fuzzy matching, keys).

**For example,** Two entries for the same customer with slightly different spellings or entries of the same customer existing in multiple data sources.
### Dropping Columns (Vertical Slicing)
- Removing unnecessary attributes (columns) from datasets.
- Reduces storage and improves query performance.
- Risk of losing potentially useful data if decisions aren’t well thought out.

**For example,** Dropping a “temporary notes” column not needed for analysis.
### Value-Based Row Filtering (Horizontal Slicing)
- Filtering rows based on specific criteria.
- Focuses analysis on relevant data, reduces volume.
- May exclude data needed for future analysis if rules are too strict.

**For example,** Keeping only transactions after 2020, or only active customers.
### Correcting Known Errors
- Fixing data issues based on predefined rules.
- Improves accuracy and trustworthiness of data.
- Requires knowledge of common errors and careful rule design to avoid overcorrection.

**For example,** Correcting “Feb 30” to “Feb 28”, or fixing misspelled product codes.
