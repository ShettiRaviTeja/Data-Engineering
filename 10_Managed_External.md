# Tables
## Managed Tables
- A Managed Table is a table where the platform manages both:
  - Table metadata.
  - Physical data storage.
- When you create a managed table, Databricks manages its storage location.
- When we drop the table:
  - Table metadata is removed.
  - The underlying data is also deleted from managed storage.
- Remember: Databricks manages the table's lifecycle, including its data storage.

## External Tables
- An External Table is a table where:
  - Databricks manages the table metadata.
  - The user manages the physical data storage location.
- In other words, the data is stored at a location that you specify.
- When we drop the table:
  - Table metadata is removed from Databricks.
  - The underlying data files remain in the external storage location.
- Remember: Databricks manages the table definition, but you manage the physical data lifecycle.

# View
- A View is a virtual table created using a SQL query.
- It generally does not store the actual query result as a separate physical dataset.
- Instead, it stores the SQL query definition.
- Important point:
  - The view stores the query definition, not a separate copy of the underlying employee data.
  - When you query the view, the underlying query is evaluated against its source data.
  - If the underlying table changes, subsequent queries against the view generally reflect those         changes.

## Types of Views
A. Temporary View:
- A Temporary View is available only within the current Spark session.
- Important:
  - It is not permanently stored in the catalog.
  - It is available within the current Spark session.
  - It disappears when that session ends.
B. Permanent View
- A Permanent View is stored as a view definition in the catalog.
- You can access it later using its catalog and schema name, subject to permissions.
