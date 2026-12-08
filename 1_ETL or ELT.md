# ETL or ELT:
- The primary purpose of ETL and ELT is to move data from different sources into a destination where it can be processed, stored, and used for analysis.

## ETL:
- ETL is a data integration process in which data is extracted from different sources, transformed into the required format, and then loaded into the target system.
### Understanding each stage:
1. Extract:
- Extract means collecting data from different source systems.
- Data can come from:
  - Relational databases (MySQL, SQL Server, PostgreSQL).
  - CSV files.
  - Excel files.
  - JSON files.
  - APIs.
  - Cloud storage.
  - Application logs.
2. Transform:
- Transform means cleaning, modifying, and converting the extracted data into the required format before loading it into the target system.
- Common transformation operations include:
  - Removing duplicate records.
  - Handling NULL values.
  - Changing data types.
  - Filtering unwanted records.
  - Joining multiple tables.
  - Aggregating data.
  - Standardizing date formats.
  - Applying business rules.
3. Load:
- Load means inserting the transformed data into the target destination.
- Destinations can include:
  - Data warehouses.
  - Relational databases.
  - Data lakes.
  - Cloud storage.
  - Analytical databases.
- For example, after cleaning the customer data, we load it into a SQL Server data warehouse.
- The workflow is:
  Source Systems → Extract → Transform → Load → Target System
- Important point: In traditional ETL, transformation happens before loading the data into the target system.

## ELT
- ELT is a data integration process in which data is extracted from different sources, loaded directly into the target storage system, and transformed after loading.
1. Extract
- Similar to ETL, we extract data from different sources.
- For example:
  - Customer data from CRM.
  - Product data from ERP.
  - Transaction data from SQL Server.
2. Load
- Instead of transforming the data before loading, we load the extracted data directly into the target system.
- For example: We load the raw customer, product, and sales data into cloud storage such as Azure Data Lake Storage Gen2.
- At this stage, the data may contain:
  - Duplicate records.
  - NULL values.
  - Inconsistent formats.
  - Unnecessary columns.
- We preserve the original data as much as possible.
3. Transform
- After loading the data, we perform transformations using the processing capabilities of the target platform or connected compute engines.
- For example:
  - Remove duplicates.
  - Handle missing values.
  - Join datasets.
  - Apply business rules.
  - Create aggregated tables.
  - Prepare data for reporting.
