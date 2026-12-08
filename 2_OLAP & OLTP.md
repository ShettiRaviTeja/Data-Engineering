# OLAP and OLTP:
- OLTP: Used to manage day-to-day business transactions.
- OLAP: Used to analyze historical data and support business decisions.

## OLTP
- OLTP stands for Online Transaction Processing.
- In simple words, whenever a user performs an operation such as inserting, updating, deleting, or retrieving a record in an application, OLTP systems are generally involved.
- Real-time example
  - Imagine an e-commerce application like Amazon.
    - A customer performs the following operations:
      1. Creates an account.
      2. Searches for a product.
      3. Adds a product to the cart.
      4. Places an order.
      5. Makes a payment.
      6. Updates their delivery address.
- All these operations involve interacting with the application's operational databases.
- These databases are typically OLTP systems.

### Important Characteristics:
1. High number of transactions
- OLTP systems handle thousands or even millions of transactions depending on the application.
2. Real-time processing
- Transactions are generally processed immediately when users perform operations.
3. Small transactions
- Most transactions involve a relatively small number of records.
- Examples:
  - Insert one customer.
  - Update one order.
  - Delete one record.
  - Retrieve one account balance.
4. High concurrency
- Multiple users can access and modify the database simultaneously.
- For example, thousands of customers might place orders at the same time.
5. Data consistency
- OLTP systems maintain data consistency using transaction management and ACID properties.
6. Normalization
- OLTP databases generally use normalized database designs to reduce data redundancy and maintain consistency.
7. Fast response time
- They are optimized for quick inserts, updates, deletes, and individual record retrievals.

### ACID Properties in OLTP
- ACID stands for:
  - Atomicity : Atomicity means a transaction should either complete entirely or fail entirely.
  - Consistency : Consistency means every transaction must maintain the database's defined rules and constraints.
  - Isolation : Isolation means concurrent transactions should not interfere with each other in a way that violates the required transaction isolation level.
  - Durability : Durability means once a transaction is successfully committed, its changes are permanently recorded and survive system failures, subject to the database's durability guarantees.
- ACID properties are essential for reliable transaction processing.

## OLAP
- OLAP Stands for Online Analytical Processing.
- OLAP is a processing system designed to analyze large volumes of historical data and support business intelligence and decision-making.
- In simple words, OLAP helps businesses understand what happened in the past, identify trends, and make better decisions.

### OLAP Architecture
- Imagine an organization has multiple operational systems.
Step 1: Data Sources
- Data comes from:
  - CRM databases.
  - ERP databases.
  - Sales databases.
  - CSV files.
  - APIs.
Step 2: Data Integration
- Data is extracted from different sources using ETL or ELT pipelines.
Step 3: Data Warehouse
- The integrated and processed data is stored in a data warehouse.
- Examples:
  - Snowflake.
  - Azure Synapse Analytics.
  - Amazon Redshift.
  - SQL Server Data Warehouse.
Step 4: Analytical Processing
- The system performs aggregations, calculations, joins, and analytical queries.
Step 5: Reporting
- Business users access the data through:
  - Power BI.
  - Tableau.
  - Excel.
  - Other BI tools.
- This is how OLAP supports business decision-making.

### Types of OLAP
1. MOLAP - Multidimensional OLAP
- MOLAP stands for Multidimensional Online Analytical Processing.
- It stores and analyzes data using multidimensional structures called OLAP cubes.
- For example, imagine analyzing sales based on three dimensions:
  - Time.
  - Product.
  - Location.
- You can analyze sales by:
  - Product for each month.
  - Country for each year.
  - Product category for each region.
- Key point: Data is organized into multidimensional cubes, often with precomputed aggregates.
2. ROLAP - Relational OLAP
- ROLAP stands for Relational Online Analytical Processing.
- It performs analytical operations directly on relational databases using SQL queries.
- ROLAP is useful when working with large datasets stored in relational database systems.
- Key point: ROLAP uses relational tables and SQL for analytical processing.
3. HOLAP - Hybrid OLAP
- HOLAP stands for Hybrid Online Analytical Processing.
- It combines the advantages of MOLAP and ROLAP.
- Generally:
  - Aggregated data is stored in multidimensional structures.
  - Detailed data is stored in relational tables.
 
### Understand with one simple example
- Imagine a banking application.
- OLTP:
  - A customer transfers ₹5,000 from one account to another.
  - This is a transaction.
- OLAP:
  - The bank's management wants to analyze the total deposits made across all branches during the previous year.
  - This is analytical processing.
- Remember:
  - OLTP = Running the business.
  - OLAP = Understanding the business.
