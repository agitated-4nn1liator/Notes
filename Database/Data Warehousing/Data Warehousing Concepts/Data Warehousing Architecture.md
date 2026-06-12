# Types Of Data Warehouse Architectures
![[data_warehousing_architectural_options.png]]
## Centralized Data Warehouse
- A centralized data warehouse is a single, unified repository where all organizational data is stored, managed, and accessed. 
- Instead of having multiple departmental or regional warehouses, everything flows into one central system.

**Characteristics**
- *Single Source of Truth:* All departments rely on the same warehouse for consistent data.
- *Enterprise-Wide Scope:*  Integrates data from across the organization (finance, sales, HR, operations, etc.).
- *Standardized Data:* Ensures uniform definitions, formats, and governance.
- *Centalized Management:* Easier to enforce security, compliance, and performance optimization.

**Advantages**
- *Consistency:* Eliminates data silos and ensures everyone works with the same information.
- *Efficiency:* Reduces duplication of effort and storage.
- *Better Governance:* Easier to apply enterprise-wide policies for data quality, security, and compliance.
- *Comprehensive Insights:* Enables cross-departmental analysis and enterprise-level reporting.

**Challenges**
- *Complexity:* Integrating all sources into one system can be technically demanding.
- *Scalability Issues:* As data grows, performance tuning becomes critical.
- *Cost:* Centralized systems often require significant investment in infrastructure and maintenance.
- *Flexibility:* Departments may prefer tailored data marts for their specific needs, which a centralized warehouse may not fully accommodate.

**Example**
Imagine a multinational retailer:
- Instead of each branch or department maintaining its own warehouse, all transaction, customer, and inventory data flows into a centralized warehouse.
- Executives can then run enterprise-wide reports (e.g., global sales trends, consolidated financial statements) from one system.
### Enterprise Data Warehouse
- An Enterprise Data Warehouse (EDW) is a centralized, integrated repository that stores data from across the entire organization. 
- Unlike smaller departmental data marts, an EDW covers all business units (finance, sales, HR, operations, marketing, etc.) and provides a single source of truth for enterprise-wide decision-making.

**Characteristics**
- *Centralized Repository:* All organizational data flows into one warehouse.
- *Integrated Data:* Combines data from multiple sources (operational systems, external feeds, etc.).
- *Historical Storage:* Maintains large volumes of historical data for trend analysis.
- *Standardized Schema:* Ensures consistent definitions, formats, and governance.
- *Optimized for Analytics:* Designed for queries, reporting, dashboards, and business intelligence (BI).

**Example**
A multinational bank might use an EDW to integrate
- Customer transactions, loan records, and credit card activity (from operational systems).
- Market data feeds (external sources).
- HR and compliance records.

Executives can then run enterprise-wide reports like global risk exposure or consolidated financial statements from one trusted system.
## Component-Based Data Warehouse
- A component-based data warehouse is designed as a collection of modular building blocks, each responsible for a specific function in the data warehousing process. 
- Instead of being a single monolithic system, it is structured into components that work together to provide flexibility, scalability, and easier maintenance.
### Core Components
**Data Sources**
- Operational systems (ERP, CRM, transactional databases).
- External sources (APIs, third-party datasets).

**Data Staging**
- Extracts data from sources.
- Cleanses, transforms, and integrates data.
- Loads it into the warehouse.

**Data Storage**
- Central repository for structured data.
- Optimized for queries and analysis.
- Includes metadata repository to track definitions and lineage.

**Metadata Component**
- Stores information about data (rules, schema, lineage).
- Ensures consistency and governance.

**Query & Reporting Tools**
- Business intelligence dashboards, OLAP cubes, and reporting interfaces.
- Provides user-friendly access to data.

**Administration & Monitoring**
- Manages performance, scalability, and security.
- Tracks usage and ensures compliance.
### Advantages
- *Modularity:* Easier to build, maintain, and upgrade.
- *Reusability:* Components can be reused across projects.
- *Flexibility:* New sources or tools can be added without redesigning the entire system.
- *Scalability:* Components can be scaled independently.
### Challenges
**Integration Complexity**
- Multiple components must work seamlessly together. 
- Ensuring compatibility between ETL, storage, metadata, and reporting tools can be difficult.

**Performance Overhead**
- Data may pass through several layers/components, which can slow down queries if not optimized.

**Governance and Complexity**
- With modular components, enforcing uniform data definitions, rules, and standards across all modules can be tricky.

**Maintenance Effort**
- Each component may require separate updates, patches, and monitoring.
- More moving parts mean more potential points of failure.

**Security and Compliance**
- Ensuring consistent access control and compliance across all components is harder than in a single centralized system.
### Challenges Component-Based Data Warehouses Solve
- *Modularity:* Each function (ETL, storage, metadata, reporting) is a separate component, so you can upgrade or replace parts without touching the whole system.
- *Scalability:* Components can be scaled independently (e.g., add more ETL capacity without changing storage).
- *Flexibility:* Easier to integrate new data sources or tools by plugging in new components.
- *Cost Efficiency:* Reusable components reduce duplication and simplify maintenance.
- *Tailored Solutions:* Departments can use specific components (like reporting tools) without needing to redesign the entire warehouse.
### Differences Between Centralized vs Component-Based Warehouses

| **Aspect** | **Centralized Warehouse** | **Component-Based Warehouse** |
| -- | -- | -- |
| **Design** | Monolithic, tightly coupled | Modular, loosely coupled |
| **Scalability** | Harder to scale as a whole | Scale individual components |
| **Flexibility** | Rigid, slower to adapt | Highly flexible, plug-and-play |
| **Maintenance** | Complex, costly | Easier, cheaper to replace individual parts |
| **Department Needs** | One-size-fits-all | Can tailor components per need |
### Architetcted Component-Based Warehouses
- A warehouse designed with a formal architecture and clear standards for how components (ETL, storage, metadata, reporting, etc.) interact.

**Characteristics**
- Centralized planning and governance.
- Components are integrated according to a defined framework.
- Strong metadata management ensures consistency.
- Data flows are standardized (e.g., ETL pipelines follow enterprise rules).

**Advantages**
- High consistency and reliability.
- Easier to enforce security and compliance.
- Scalable and maintainable in the long run.

**Example**
- A bank builds its warehouse with a well-defined architecture, ensuring that customer, transaction, and compliance data all follow the same rules and standards.
### Non-Architected Component-Based Warehouses
- A warehouse assembled from components without a formal architecture or enterprise-wide standards.

**Characteristics**
- Built ad hoc, often department-driven.
- Components may be loosely coupled, with inconsistent integration.
- Metadata and governance may be weak or fragmented.
- Data flows vary across departments.

**Advantages**
- Faster to implement for immediate needs.
- Flexible for departments to customize their own solutions.

**Drawbacks**
- Risk of data silos and inconsistencies.
- Harder to scale and maintain.
- Governance and compliance challenges.
#### Federated EDW
- A Federated Enterprise Data Warehouse (EDW) refers to a setup where the “warehouse” is not a single, architected, centralized repository but rather a collection of loosely connected data marts or departmental warehouses.
- Each department (finance, sales, HR, marketing, etc.) may build its own independent data mart.
- These marts are then “federated” — connected through a virtual layer or integration tools — to provide an enterprise-wide view.
- Unlike a true architected EDW, there is no unified design or governance framework.

**Characteristic**
- *Non-Architected:* Built without a formal enterprise-wide architecture.
- *Decentralized:* Data remains in departmental silos but is linked together.
- *Virtual Integration:* Queries may span multiple marts, but data definitions can vary.
- *Flexibility:* Departments can quickly build their own marts without waiting for enterprise planning.

**Advantages**
- *Speed of Deployment:* Departments can stand up their own marts quickly.
- *Autonomy:* Teams have control over their data and reporting.
- *Flexibility:* Easier to adapt to local needs without waiting for enterprise-wide changes.

**Challenges**
- *Inconsistency:* Different marts may define metrics differently (e.g., “customer” or “profit” may vary).
- *Governance Issues:* Harder to enforce enterprise-wide standards.
- *Integration Complexity:* Queries across multiple marts can be slow and error-prone.
- *Not a True Single Source of Truth:* Enterprise-wide reporting may be unreliable.
# Cubes
- A cube is a logical structure that allows data to be modeled and viewed in multiple dimensions.
- Think of it as a multi-dimensional array of data.
- Each dimension represents a perspective (e.g., time, product, geography).
- The cube stores measures (like sales, profit, quantity) that can be analyzed across these dimensions.

**Overview**
- Not a relational database (RDBMS), rather a muti-dimensional database (MDBMS)
- Specialiazed "dimensionally-aware" database
- Were leading alternative for 1st-generation DWs
- Now, best for smaller-scale DWs and DMs

**Key Concepts**
1. *Dimensions*
- Categories of data (e.g., Time, Product, Region).
- Provide the “axes” of the cube.

2. *Measures*
- Numeric values to analyze (e.g., revenue, units sold).
- Stored at the intersections of dimensions.

3. *Cells*
- Each cell in the cube represents a measure at a specific combination of dimension values.
- Example: Sales of Product A in January 2025 in Europe.

4. *Hierarchies*
- Dimensions often have levels (e.g., Time → Year → Quarter → Month).
- Enables drill-down or roll-up analysis.

**Advantages**
- *Fast query response time:* Pre-aggregated data makes analysis quicker than querying raw tables.
- *Intuitive Analysis:* Users can “slice” (filter by one dimension), “dice” (filter by multiple dimensions), “drill down” (go into detail), or “roll up” (summarize).
- *Supports OLAP (Online Analytical Processing):* Ideal for business intelligence dashboards and decision-making.
- Best for modest data volumes

**Disadvantages**
- Less flexible data structures than RDBMS
- More vendor variation than with 

**Examples**
Imagine a Sales Cube with three dimensions:
- Time (Year, Quarter, Month)
- Product (Category, Item)
- Region (Country, City)

A query like “Total sales of laptops in Q1 2025 in North America” would be answered by looking up the relevant cell in the cube.
# Operational Data Stores (ODS)
- Integrates data from multiple sources.
- Emphasis on current operational data rather than historical data.
- Often times we find real-time ODS data feeds from the data source, unlike batch-oriented ETL fields in a DW.
- This means if a transaction occurs, the data is direclty reflected back to the ODS instead of being queued up for the next DW refresh.

**ODSs Today**
- Less popular
- Faster and more current DWs are available
- Superseded by Big Data (V = Velocity)
- ODS components can still be found within data lake
- Traditional ODSs are still used sometimes for mission-critical situations

**What is an ODS**
- An Operational Data Store (ODS) is a centralized database that integrates data from multiple operational systems for real-time or near real-time reporting.
- It is designed to support day-to-day operations rather than long-term analytics.
- Data in an ODS is current and frequently updated, reflecting the latest state of transactions.
- Often acts as a staging area before data is moved into a Data Warehouse.

**Differences Between ODS and DW**

| **Aspect** | **ODS** | **DW** |
| -- | -- | -- |
| **Purpose** | Supports daily operations, real-time reporting (Operational Needs) | Supports analytics, BI, and strategic decision-making (Strategic Needs) |
| **Data Type** | Current, Transactional | Historical, Aggregated |
| **Update Frequencey** | Continuous, near real-time | Periodic (batch ETL) |
| **Data Retention** | Short-term, overwritten | Long-term, preserved |
| **Optimization** | Online Transaction Processing (OLTP, fast inserts/updates) | Online Analytics Processing (OLAP, fast queries/aggregations) |
# Data Warehouse Layers
A Data Warehouse (DW) is typically organized into layers. Two important ones are the staging layer and the user access layer.
![[data_warehouse_layers.png]]
## Staging Layer
- Acts as a temporary area where raw data from multiple sources is collected before being transformed and loaded into the warehouse.

**Functions**
- *Extract:* Pulls data from operational systems (ERP, CRM, databases, external feeds).
- *Transform:* Cleanses, validates, and standardizes data (e.g., fixing formats, removing duplicates).
- *Load:* Prepares data for entry into the warehouse’s storage layer.

> The primary focus of the staging layer is more on the "E" aspect (Extraction) of the process.

**Characteristics**
- Not accessible to end-users.
- Stores raw or lightly processed data.
- Often volatile (data may be overwritten after processing).
### Types of Staging Layers
#### Non-persistent Staging Layer
- Temporary storage area where data is held only during ETL (Extract, Transform, Load) processing.
- Once data is transformed and loaded into the warehouse, it is discarded.

**Advantages**
- Saves storage space (no need to keep duplicate raw data).
- Faster ETL cycles since only current batch is processed.
- Lower maintenance overhead.

**Disadvantages**
- No historical record of raw data (harder to reprocess if errors occur).
- Debugging ETL issues is more difficult.
- Limited flexibility for re-running transformations without re-extracting from sources.
- Data QA would also require data from source systems to be extracted again.
#### Persistent Staging Layer
-  Stores raw or partially processed data permanently (or for a long period) before loading into the warehouse.
- Data remains available even after ETL, acting as a backup or audit trail.

**Advantages**
- Provides a safety net — data can be reprocessed without going back to source systems.
- Useful for auditing, compliance, and debugging ETL errors.
- Supports incremental loads and recovery from failures.

**Disadvantages**
- Requires more storage capacity.
- Higher maintenance and management costs.
- Potential duplication of data (raw + transformed).
## User Access Layer
- Provides business users, analysts, and executives with tools to query, report, and analyze data.

**Functions**
- *Query Tools:* SQL interfaces, dashboards, OLAP cubes.
- *Reporting:* Predefined reports for KPIs, trends, and summaries.
- *Analytics:* Ad hoc queries, drill-downs, and data visualization.

**Characteristics**
- Optimized for readability and performance.
- Designed for non-technical users (via BI tools).
- Ensures security and role-based access.
