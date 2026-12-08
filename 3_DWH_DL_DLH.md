# Date Warehouse
- A Data Warehouse (DWH) is a centralized storage system designed to collect, integrate, and store structured data from multiple sources for reporting, analytics, and business decision-making.
- A Data Warehouse stores processed and organized data so that businesses can analyze it and generate reports.
## Architecture
- Data Sources
- Data Extraction
- Data Transformation
- Data Loading
- Reporting and Analytics
## Characteristics
- Structured Data
- Historical Data : Maintains historical data over different time periods.
- Integrated Data : Combined from different sources.
- Read-Intensive
- Subject-Oriented : Organized around business subjects such as sales and customers.
- Time-Variant : Maintains historical data
- Non-Volatile : Data is generally stable after loading and is primarily used for analysis.
## Examples:
- Snowflake
- Amazon Redshift
- Azure Synapse Analytics
- Google BigQuery
- Microsoft SQL Server

# Data Lake
- A Data Lake is a centralized storage system that stores large volumes of raw data in its original format, including structured, semi-structured, and unstructured data.
- A Data Lake allows us to store data first without necessarily transforming or defining its structure beforehand.
- The workflow:
  - Data Ingestion
  - Raw Data Storage
  - Data Processing
  - Data Consumption
- Characteristics:
  - Stores structured, semi-structured and unstructured data.
  - Supports large volumes of data.
  - Can preserve data in its original format.
  - Supports batch and streaming ingestion.
  - Provides flexibility for future processing.
  - Separates storage and processing in many modern architectures.

### Schema-On-Read
- Schema-on-Read means we apply or interpret the schema when we read or process the data rather than requiring a fully defined target schema before storing it.

# Data Lakehouse
- A Data Lakehouse is a data architecture that combines the flexibility and low-cost storage capabilities of a Data Lake with the data management, reliability, and analytical capabilities commonly associated with a Data Warehouse.
- A Data Lakehouse tries to provide the advantages of both a Data Lake and a Data Warehouse in a single architecture.
- Problem with Data Warehouse:
    - Traditional warehouses are primarily designed for structured analytical data.
    - They may not be the most economical or flexible option for storing huge volumes of raw images,       videos, logs, and other diverse data.
- Problem with Data Lake:
    - A traditional Data Lake can store almost any type of data, but without proper management and         governance, it can suffer from:
      - Duplicate records
      - Inconsistent data
      - Schema problems
      - Difficulties maintaining data quality
      - Lack of reliable transaction management.
- This can create what is commonly called a Data Swamp.
- A Data Swamp is a poorly managed Data Lake where data is difficult to discover, trust, and use.

### Schema Enforcement
- Also called as Schema Validation.
- Definition: Schema Enforcement is the process of validating incoming data against a predefined schema before allowing it to be written into a table.
- We define what the structure of our table should be, and incoming data must follow that structure.

### Schema Evolution
- Schema Evolution means modifying the existing table schema to accommodate changes in incoming data.
- When the structure of incoming data changes, we can evolve the existing table schema to support those changes.
- With schema evolution, we can allow the table schema to evolve and add the new column.

- Remember:
  - Schema Enforcement = Protect the existing schema.
  - Schema Evolution = Adapt the schema when required.
- They are not opposites. They complement each other.

### Time Travel
- Definition: Time Travel allows us to access previous versions of a Delta table and query historical data as it existed at a particular version or timestamp.
- We can use versionAsOf or timestampAsOf.
