# Staging Layer
- The Staging Layer is an intermediate storage area where data from different source systems is temporarily stored before it undergoes further transformations and processing.
- We will have different source systems for different data.
- These systems may have different:
  - File formats.
  - Data structures.
  - Naming conventions.
  - Data types.
- Instead of directly loading everything into the final warehouse tables, we first bring the data into the Staging Layer.

## Responsibilities of the Staging Layer
1. Data Ingestion
2. Temporary Storage
3. Basic Data Validation
4. Data Traceability
5. Support Incremental Loading

# Core Layer
- The Core Layer is where data from different source systems is integrated, standardized, cleansed, and organized into a consistent structure for enterprise-wide usage.
- After collecting products from different suppliers, you inspect them, remove damaged products, standardize their labels, and organize them properly.
- That organized storage area represents the Core Layer.
- Imagine:
  - Column names are different.
  - Country values use different formats.
  - Customer 101 exists in both systems.
- The Core Layer helps integrate and standardize this information.

## Responsibilities of the Core Layer
1. Data Cleansing
2. Data Standardization
3. Data Integration
4. Deduplication
5. Data Transformation

# Final Layer
- The Final Layer contains business-ready data that is structured and optimized for reporting, dashboards, analytics, and decision-making.
- After organizing all products, you arrange them on supermarket shelves according to categories so customers can easily find what they need.
- That is similar to the Final Layer.

## Responsibilities of the Final Layer
1. Business-Level Aggregations
2. Business Metrics and KPIs
3. Data Modeling
4. Reporting and Analytics
