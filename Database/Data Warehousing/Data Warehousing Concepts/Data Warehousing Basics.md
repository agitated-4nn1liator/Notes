# Data Warehousing
- Data warehousing is the process of collecting, storing, and managing data from multiple sources in a centralized repository for analysis and reporting.
- It supports decision-making by providing historical, consolidated, and consistent data.

**Features of Data Warehousing**
- Integrates data from different systems (ERP, CRM, etc.)
- Focuses on analysis, not transaction processing
- Enables business intelligence (BI) activities like dashboards, reports, and data mining.

**Rules for Data Warehousing**
- *Integrated:* The data warehouse is built on top of databases. and have a linear relationship with the operational systems. Data from a number of operational systems are sent to the data warehouse.
- *Subject Oriented:* The data is re-organized based on the subjects.
- *Time Variant:* The data warehouse contains not only the current data but also the historical data.
- *Non volatile:* The data must remain consistent between refreshes.
# Data Warehouse
A data warehouse is the actual centralized database designed for query and analysis rather than transaction processing.

A data warehouse is designed to store copies of data from operational systems while the original data remains intact in those systems for day-to-day operations. This distinction is essential for integrated reporting without disrupting the functionality of the source applications.

- Filled with data.
- It is not the same as a database. It is built on top of a database.
- Data comes from elsewhere (other operational systems).
- Data is copied instead of being moved.

**Characteristics**
- Contains historical data (often years of records)
- Optimized for read-heavy operations (queries, aggregations)
- Separates analytical workload from operational workload.
## Business Intelligence (BI)
- BI is the discipline that akes use of the data warehouse-produced data after the data is already brought into the data warehouse.
- It directly relates to leveraging the data stored in your data warehouse for reporting and analytics, enabling better decision-making based on that data. 
- This aligns with the goal of using a data warehouse effectively to gain insights from your organization’s information.
# Data Mart
- A data mart is a subset of a data warehouse that focuses on a specific business line, department, or function.
- Instead of storing all enterprise-wide data, it contains only the data relevant to a particular group (e.g., sales, finance, marketing).

**Characteristics**
- *Subject-Oriented:* Built around a single area of focus (like HR or customer service).
- *Smaller in Scope:* Holds less data than a full warehouse, making it faster and easier to use.
- *Simplified Access:* Tailored for specific users, so queries and reports are more straightforward.
## Types of Data Marts
### Dependent Data Marts
- A dependent data mart is created directly from an enterprise data warehouse (EDW).
- Data is first extracted, transformed, and loaded into the central warehouse, then subsets are pulled into the data mart.

**Characteristics**
- Relies on the warehouse as the single source of truth.
- Ensures consistency across departments.
- Easier to enforce governance and data quality.

**Example**
- A retail company has a centralized warehouse with all data. The marketing team’s data mart is built from that warehouse, containing only customer and campaign data.
### Independent Data Marts
- An independent data mart is built directly from operational systems or external sources, without relying on a central warehouse.
- Data is extracted from source systems and loaded straight into the mart.

**Characteristics**
- Faster to implement for specific departmental needs.
- May lead to data silos and inconsistencies across the organization.
- Less governance and standardization compared to dependent marts.

**Example**
- The finance department builds its own mart directly from accounting systems, independent of the enterprise warehouse.

**Independent Data Marts vs Data Warehouse**

| **Data Warehouse** | **Independent Data Marts** |
| -- | -- |
| Dozens of sources | One or more sources |
| ETL from sources | ETL from sources |
| Large data volumes | Large data volumes |
| Dimesionally organized data | Dimensionally organized data |
### Differences Between Dependent and Independent Data Marts

| **Dependent Data Marts** | **Independent Data Marts** |
| -- | -- |
| Sourced from data warehouse | Sourced directly from applications and systems |
| (Mostly) uniform data across marts | Little or no uniformity across marts |
| Architecturally straightforward | "Spaghett" architecture |
| Strong governance, centralized | Weak governance, decentralized |
| Slower implementation, requires warehouse | Faster implementation, standalone |
| Best for Enterprise-wide alignment | Best for quick departmental solutions |
**Example**
Imagine a large retail company:
- The data warehouse stores all enterprise data: sales, inventory, HR, finance, customer behavior.
- The sales data mart focuses only on sales transactions, revenue, and customer purchases.
- The finance data mart focuses only on budgets, expenses, and profit margins.
# Data Lake
- A data lake is a centralized repository that stores raw data in its native format (structured, semi-structured, or unstructured).
- Designed for big data and advanced analytics, including machine learning and AI.

**Features**
- Stores all types of data: text, images, videos, logs, sensor data, etc.
- Uses schema-on-read (structure applied only when data is read).
- Low-cost storage, highly scalable.
- Flexible for data scientists and engineers who need raw data for exploration.

**The 3 V's**
- *Volume:* Big data contains huge volume of data, larger than any relational database.
- *Velocity:* Big data aslo supports rapid intake of data, more rapidly than we do in a typical data warehouse.
- *Variety:* Big data supports a wide range of data types along with traditional data such as numbers, strings, etc, as well as semi-structured data like text messages, images, etc, as well as unstructured data like audio and video.

**Difference Between Data Lake and Data Warehouse**

| **Aspect** | **Data Lake** | **Data Warehouse** |
| -- | -- | -- |
| **Data Type** | Raw, unstructured, semi-structured, structured | Structured, processed |
| **Schema** | Schema-on-read | Schema-on-write |
| **Purpose** | Big data, ML, AI, exploratory analysis | Business intelligence, reporting |
| **Users** | Data scientists, engineers | Business analysts, managers |
| **Cost & Storage** | Low-cost, scalable | More expensive, optimized |
| **Flexibility** | Highly flexible | Less flexible, rigid schema |
| **Performance** | Slower for queries (raw data) | Fast for queries (optimized data) |
# Data Virtualization
- Data virtualization is a technology that allows you to access and integrate data from multiple sources without physically moving or duplicating it.
- Instead of copying data into a warehouse or lake, it creates a virtual layer that lets users query and analyze data as if it were all in one place.

**How it works**
- *Data Abstraction:* A virtual layer is built on top of diverse sources (databases, cloud storage, APIs, files).
- *Integration:* Queries are executed across these sources, and results are combined in memory.
- *Unified View:* Users see a single, consistent dataset without worrying about where the data actually resides.

**Differences Between Data Virtualization and Data Warehouse**

| **Aspect** | **Data Virtualization** | **Data Warehouse** |
| -- | -- | -- |
| **Data Movement** | No physical movement, virtual access | Data copied into warehouse via ETL |
| **Schema** | Schema-on-read | Schema-on-write |
| **Data Types** | Structured + Unstructured | Structured only |
| **Use Case** | Real-time integration, exploration | Historical analysis, BI reporting |
| **Speed** | Faster setup, slower queries | Slower setup, faster queries |
| **Cost** | Lower (no duplication) | Higher (Storage + ETL) |
