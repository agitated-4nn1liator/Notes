Specific BI categories decide what data model will be used.
**For example**

| **BI Category**                     | **Data Model**            |
| ----------------------------------- | ------------------------- |
| Basic Reporting                     | Dimensional               |
| Online Analytical Processing (OLAP) | Dimensional               |
| Predictive Analysis                 | Data Mining / Specialized |
| Exploratory Analysis                | Data MIning / Specialized |
# Dimensionality
- It refers to the number of perspectives (dimensions) through which data can be analyzed.
- Each dimension is a descriptive attribute (e.g., Time, Product, Customer, Region).
- Together, dimensions define the context for the numeric measures stored in fact tables.
- Dimensionality is essentially the structure of analysis — how many “axes” you can slice and dice data across.

**For example**
A sales cube with 3 dimensions (Time, Product, Region) has a 3-dimensional structure. Each cell in the cube represents a fact (like `SalesAmount`) at a specific combination of those dimensions.
## Basic Principles Of Dimensionality
1. **Dimensions provide contexts**
- Facts (numbers) are meaningless without dimensions.
- Example: “1000” only makes sense if you know it’s 1000 sales in January 2026 for Product A in Europe.

1. **Granularity matters**
- Granularity = the level of detail in the fact table.
- Example: Sales can be stored at the transaction level (very detailed) or monthly level (summarized).

1. **Hierarchies within dimensions**
- Dimensions often have levels of detail.
- Enables drill-down (more detail) and roll-up (summarization).
- Example: Time → Year → Quarter → Month → Day.

1. **Additivity of facts**
- Some facts can be summed across dimensions (e.g., `SalesAmount`).
- Others are semi-additive (e.g., Account Balance) or non-additive (e.g., Ratios).
- Understanding additivity is crucial for correct aggregation.

5. **Star Schema principle**
- Fact tables (measures) are at the center.
- Dimension tables (context) surround them.
- This structure makes queries intuitive and efficient.

6. **Balance between flexibility and performance**
- More dimensions = richer analysis.
- But too many dimensions can make queries complex and slow.
- Dimensional modeling aims to strike the right balance.

To make data driven decisions, we need:
- One or more measurements
- Dimensional context for each measurement

We provide dimensional context to our measurements with the words:
- By
- For

| **Wording** | **Usage** |
| -- | -- |
| By | "Sliced and grouped" by values of the entire dimension |
| For | One or more specific values from within the entire dimension |
# Facts And Fact Tables
## Facts
- It is a quanitfiable fact instead of a logical one.
- Facts are the quantitative, measurable data points that represent business events or transactions.
- They are usually numeric values that can be aggregated (summed, averaged, counted).

**For example:**
- Sales amount
- Quantity sold
- Profit margin
- Hours worked

> Think of facts as the numbers you want to analyze.

**Types of Facts**
- *Additive Facts:* Can be summed across all dimensions (e.g., `SalesAmount`)
- *Semi-Additive Facts:* Can be summed across some dimensions but not all (e.g., `AccountBalance`)
- *Non-Additive Facts:* Can not be summed at all (e.g., Ratios, Percentages)
## Fact Tables
- A fact table is the central table in a star schema or snowflake schema of a data warehouse.
- It stores the facts (measures) along with foreign keys that link to dimension tables.

**Structure**
- *Foreign Keys:* Connect to dimensions (e.g., `ProductID`, `CustomerID`, `DateID`)
- *Measures (Facts):* Numeric values (e.g., `SalesAmount`, `UnitsSold`).
- *Granularity:* Defines the level of detail (e.g., sales per transaction, per day, per product).

**Example of a Sales Fact Table**

| `DateID` | `ProductID` | `CustomerID` | `RegionID` | `UnitsSold` | `SalesAmount` |
| -------- | ----------- | ------------ | ---------- | ----------- | ------------- |
| 20260101 | P101        | C501         | R01        | 3           | 150           |
| 20260101 | P102        | C502         | R02        | 1           | 50            |
- Foreign Keys: `DateID`, `ProductID`, `CustomerID`, `RegionID` → link to dimension tables.
- Facts: `UnitsSold`, `SalesAmount` → numeric measures for analysis.

**Why Fact Tables Matter**
-Provide the core metrics for business intelligence.
- Enable aggregations (totals, averages, trends).
- Serve as the bridge between dimensions (time, product, customer, region).
# Dimension And Dimension Tables
## Dimension
- The context for a fact
- Dimensions are descriptive attributes that provide context to the numeric values (facts) in a data warehouse.
- They answer the “who, what, where, when, why, and how” questions about a business event.

**For example**
- Time (Year, Month, Day)
- Product (Category, Brand, Item)
- Customer (Name, Segment, Demographics)
- Region (Country, State, City)

> Facts (like `SalesAmount`) are meaningless without dimensions to explain when, where, and for what product those sales occurred.
## Dimension Tables
- It stores the descriptive attributes of a dimension.
- It connects to the fact table via a primary key → foreign key relationship.

**Structure**
- *Primary Key:* Unique identifier for each dimension record (e.g., `ProductID`).
- *Foreign Key:* Descriptive fields (e.g., `ProductName`, Category, Brand).

**Example of a product dimension table**

| `ProductID` | `ProductName` | `Category` | `Brand` |
| -- | -- | -- | -- |
| P101 | Laptop A | Electronics | Dell |
| P102 | Phone B | Electronics | Samsung |
| P103 | Chair C | Furniture | IKEA |
- Primary Key: `ProductID`
- Attributes: `ProductName`, Category, Brand
- Link: `ProductID` connects to the fact table (e.g., Sales Fact Table).
### Key Principles Of Dimensions Tables
1. **Denormalized Structure**
- Dimension tables are often denormalized (flattened) for faster querying.
- Example: Instead of splitting “City” and “Country” into separate tables, they are stored together.

2. **Rich Discriptive Attribute**
- Provide multiple ways to slice and dice facts.
- Example: Time dimension allows analysis by Year, Quarter, Month, Day.

3. **Hierarchies**
- Dimensions often have hierarchies (e.g., Region → Country → State → City).
- Enables drill-down and roll-up analysis.

4. **Slowly Changing Dimensions (SCD)**
- Dimensions may change over time (e.g., customer address).
- ETL must handle these changes carefully (Type 1, Type 2, Type 3 SCD strategies).
# Slowly Changing Dimensions (SCD)
- In dimensional modeling, Slowly Changing Dimensions (SCDs) describe how changes in dimension attributes (like customer address, product category, or employee role) are managed over time in a data warehouse. 
- Since dimensions provide context for facts, handling changes correctly is crucial for accurate historical analysis.
## SCD Type 1 - Overwrite
- The old value is simply overwritten with the new value.
- It is best suited for when historical tracking is not important.

**For example**
A customer’s address changes from “Mumbai” to “Pune”. The record is updated, and only “Pune” remains.

**Advantages**
- Simple to implement
- Saves storage space

**Disadvantages**
- Loses hoistorical information
## SCD Type 2 - Add New Record
- A new record is added for each change, preserving history.
- It is best suited for when historical tracking is critical.

**For example**
Customer moves from “Mumbai” to “Pune”.
- Row 1: `CustomerID` = 101, City = Mumbai, `ValidFrom` = 2019, `ValidTo` = 2025
- Row 2: `CustomerID` = 101, City = Pune, `ValidFrom` = 2025, `ValidTo` = NULL

**Advantages**
- Preserves full history of changes
- Enables time-based analysis

**Disadvanatges**
- Increases table size
- Requires complex ETL logic
## SCD Type 3 - Add New Column
- A new column is added to store the previous value, while the current column holds the latest value.
- It is best suited for when only the current and the immediate previous value is needed.

**For example**
Customer’s city changes.
- `CurrentCity` = Pune
- `PreviousCity` = Mumbai

**Advantages**
- Tracks limited history (only one prior value)
- Easy to query

**Disadvantages**
- Can not track multiple changes beyond the last one
# Star Schema Vs. Snowflake Schema
- These are two common ways of organizing data warehouse tables for analysis. 
- Both revolve around fact tables (measures) and dimension tables (context), but they differ in how dimensions are structured.
## Star Schema
- A schema where the fact table is at the center, and all dimension tables connect directly to it.
- **Structure:** Simple, denormalized dimensions.

![[star_schema.png]]

**Advantages**
- Easy to understand and query.
- Faster performance (fewer joins).
- Good for OLAP and BI tools.

**Disadvantagse**
- Dimension tables may contain redundant data (denormalization).
- Larger storage requirements.

**For exanple**
- Fact Table: Sales (`SalesAmount`, `UnitsSold`, `DateID`, `ProductID`, `CustomerID`, `RegionID`)
- Dimension Tables: Date, Product, Customer, Region
## Snowflake Schema
- A schema where dimension tables are normalized into multiple related tables.
- **Structure:** Dimensions are split into sub-dimensions.
- **Shape:** Looks like a snowflake — fact table in the middle, dimensions branching into smaller tables.

![[snowflake_schema.png]]

**Advantages**
- Saves storage space (less redundancy)
- Better data integrity (normalized)

**Disadvantages**
- More complex queries (requires multiple joins).
- Slower performance compared to star schema.

**For example**
*Fact Table:* Sales (`SalesAmount`, `UnitsSold`, `DateID`, `ProductID`, `CustomerID`, `RegionID`)
*Dimension Tables:*
- Product → split into Product, Category, Brand tables
- Customer → split into Customer, Demographics tables
- Region → split into Region, Country tables
# Database Keys
- In data warehousing, keys are critical for maintaining relationships between fact tables and dimension tables. 
- They ensure data integrity, uniqueness, and efficient querying.
## Primary Key (PK)
- A unique identifier for each record in the table.
- Dimension tables always have a primary key.
Ensures no duplicate records in the dimension.

**For example**
In a Customer Dimension Table, `CustomerID` uniquely identifies each customer.
## Foreign Key (FK)
- A field in one table that refers to the primary key in another table.
- Fact tables uses FK to link to the dimension tables.
- Creates relationships between facts (measures) and dimensions (context).

**For example**
In a Sales Fact Table, `CustomerID` is a foreign key pointing to the Customer Dimension Table.
## Surrogate Key
- It is an artificial key used which is used instead of a natural business key.
- A natural key is the primary key of the table that was pulled from the source system.
- It is usually an auto-incremented number.
- It is common in dimension tables to handle Slowly Changing Dimension (SCD).
- It provides stability when natural keys change over time.

**For example**
`CustomerSK` (surrogate key) is used instead of `CustomerEmail` to uniquely identify customers.

| **Question/Decision** | **Guidance** |
| -- | -- |
| Use surrogate or natural keys as primary and foreign keys? | Add surrogate as the data is brought into the data warehouse |
| Keep or discard natural keys in dimension tables? | Keep as "Secondary / Alternate Keys" |
| Keep or discard natural keys in fact tables? | Experts differ but general guidance is to discard |
## Composite Key
- A key made up of two or more columns.
- Sometimes used in fact tables when a single column is not enough to uniquely identify a record.

**For example**
In a Sales Fact Table, (`DateID`, `ProductID`, `CustomerID`) together form a composite key.
## Alternate Key
- Any candidate key (potential PK) that is not chosen as the primary key.
- It provides additional ways to uniquely identify the records.

**For example**
In a Customer Dimension Table, `CustomerEmail` could be an alternate key if `CustomerID` is the primary key.
