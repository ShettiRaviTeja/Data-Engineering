# Row-Based vs Column-Based Storage
## Row-Based Storage
- In row-based storage, data is stored record by record.
- When we retrieve one employee's complete record, all the employee's information is stored together.
- Advantages:
  - Good for retrieving complete records.
  - Suitable for transactional workloads.
  - Useful when applications frequently access entire rows.
- Examples:
  - CSV
  - JSON
  - Avro
 
## Column-Based Storage
- In column-based storage, data is stored column by column.
- A columnar format can read the salary data without reading all the other columns.
- Advantages:
  - Faster analytical queries when only selected columns are needed.
  - Better compression.
  - Efficient aggregation and filtering.
- Examples:
  - Parquet
  - ORC
 
# Understanding Different File Formats
## CSV (Comma-Separated Values)
- CSV stores data as plain text, with columns separated by delimiters such as commas.
- Characteristics:
  - Human-readable.
  - Easy to create and share.
  - No built-in schema information.
  - Generally larger than compressed columnar formats.
  - Not efficient for analytical queries on large datasets.
- Use cases:
  - Data exchange between applications.
  - Source files from CRM and ERP systems.
  - Small datasets.
 
## JSON (JavaScript Object Notation)
- JSON stores data in key-value format.
- Characteristics:
  - Human-readable.
  - Supports nested structures.
  - Supports arrays and objects.
  - Commonly used in APIs.
  - Usually less storage-efficient than Parquet.
- Use cases:
  - REST API responses.
  - Semi-structured data.
  - Application logs.
 
## Parquet
- Parquet is a columnar storage format widely used in big data processing.
- Instead of storing complete records together, it stores data column by column.
- Characteristics:
  - Columnar storage.
  - Efficient compression.
  - Supports schema information.
  - Supports predicate pushdown and column pruning.
  - Excellent for analytical queries.
Use cases:
  - Data lakes.
  - Data warehouses.
  - Large-scale analytical processing.
  - Databricks and Spark.
### Column Pruning
- Suppose a table has 50 columns, but your query needs only 3 columns.
  - df.select("emp_id", "emp_name", "salary").show()
- Parquet can read only the required columns instead of scanning all 50 columns.
- This reduces unnecessary I/O.

## ORC (Optimized Row Columnar)
- ORC is also a columnar storage format, similar to Parquet.
- Characteristics:
  - Columnar storage.
  - High compression.
  - Supports predicate pushdown.
  - Supports efficient analytical queries.
  - Commonly associated with Hive-based data warehouses.
- Use cases:
  - Large analytical datasets.
  - Hive environments.
  - Data warehouse workloads.
 
## Avro
- Avro is a row-based binary storage format.
- Unlike CSV and JSON, Avro stores data in a compact binary representation.
- One important feature is that Avro stores its schema along with the data (in the file header).
- Characteristics:
  - Row-oriented storage.
  - Binary format.
  - Supports schema evolution.
  - Suitable for data serialization and data exchange.
  - Commonly used in Kafka-based systems.
- Use cases:
  - Apache Kafka.
  - Data streaming.
  - Data exchange between distributed systems.
 
## Delta
- Delta is different from CSV, JSON, Parquet, ORC, and Avro.
- Delta Lake is a storage layer built on top of Parquet files.
- It adds capabilities such as:
  - ACID transactions.
  - Schema enforcement.
  - Schema evolution.
  - Time Travel.
  - UPDATE, DELETE, and MERGE operations.
  - Change Data Feed (CDF), when enabled.
 
### How does Delta work?
- A Delta table generally contains:
  - Parquet files, stores the actual data.
  - _delta_log, stores transaction information and tracks table changes.
- For example, when you perform an UPDATE, Delta generally writes new data files and records the transaction in the log rather than modifying the Parquet files in place.

## Text File
- A text file stores data as plain text.
- Characteristics:
  - Simple plain-text storage.
  - No predefined tabular schema.
  - Each line can be read as a record.
  - Useful for unstructured or semi-structured text.
- Use cases:
  - Application logs.
  - Server logs.
  - Error messages.
  - Raw text data.
