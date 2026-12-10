# Dimensional Modelling
- Dimensional Modelling is a data warehouse design technique used to organize data into Fact Tables and Dimension Tables to make analytical queries easier and faster.
- It mainly consists of:
  - Fact Tables
  - Dimension Tables

## Fact Tables
- A Fact Table stores measurable business events and numerical values (measures).
- For example, whenever a customer purchases a product, we record that transaction in a sales fact table.

## Dimension Tables
- Dimension Tables store descriptive information that helps us understand and analyze the facts.
- For example, the fact table tells us that product 101 generated revenue of ₹2,000.
- But what is product 101? We get that information from the Product Dimension.

- Remember:
  - Fact Table = What happened? How much?
  - Dimension Table = Who? What? Where? When?
 
# Star Schema
- A Star Schema is a dimensional modelling design in which one central Fact Table connects directly to multiple Dimension Tables.
- Characteristics
  1. One central fact table.
  2. Multiple dimension tables.
  3. Dimension tables are generally denormalized.
  4. Fewer joins are required.
  5. Easy to understand and query.
  6. Commonly used in OLAP systems.

# Snowflake Schema
- A Snowflake Schema is another dimensional modelling design.
- The main difference is that dimension tables are further normalized into multiple related tables.
- Characteristics
  1. Dimension tables are normalized.
  2. Reduces repeated descriptive data.
  3. Requires more joins.
  4. More complex queries compared to Star Schema.
