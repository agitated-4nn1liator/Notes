# Dimensional Modeling
- Dimensional modeling is a design technique for data warehouses that structures data into facts and dimensions to make it easy for business users to query and analyze.
- The goal is to make data intuitive, fast to query, and optimized for OLAP (Online Analytical Processing).
# Designing Dimension Tables For Star And Snowflake Schema 
## Star Schema
![[satr_schema_design.png]]
## Snowflake Schema
**Snowflake Schema PK-FK Rules**
- Separate table for each level of a hierarchy,
- Every non-terminal dimension has a primary / surrogate key and the next-highest level's primary/surrogate key as a foreign key.
- Every terminal dimension has a primary / surrogate key but no hierarchy-based foreign keys, because no higher-level is present.

![[snowflake_schema_design.png]]
### Snowflake Hierarchy With Branching
**Example**
![[snowflake_hierarchy_with_branching.png]]
### Branching: Primary And Foreign Keys
![[branching_primary_and_foreighn_keys.png]]
