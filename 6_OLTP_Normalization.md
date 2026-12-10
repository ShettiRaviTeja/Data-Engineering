# Normalization:
- Normalization is the process of organizing data in a database into multiple related tables to reduce data redundancy and avoid data anomalies.

## Why do we need Normalization in OLTP?
- Normalization helps OLTP systems maintain data consistency and integrity.
- Three major problems normalization solves. These are called data anomalies.
1. Insertion Anomaly:
   - Suppose we want to insert a new department, but no employees have joined that department yet.
   - If department and employee information are stored in the same table, inserting department               information independently becomes difficult.
   - Separating departments into their own table solves this problem.
2. Update Anomaly
  - Suppose the IT department changes its name to Information Technology.
  - If department information is repeated across 100 employee records, we must update all 100 records.
  - If we miss one record, inconsistent data will exist.
  - With normalization, we update only one record in the Departments table.
3. Deletion Anomaly
  - Suppose the last employee in the HR department leaves the organization.
  - If employee and department information are stored in the same table, deleting that employee's           record might also remove the only available information about the HR department.
  - Normalization prevents this by storing department information separately.

## Different Normal Forms
1. First Normal Form (1NF):
- A table is in 1NF if every column contains atomic (indivisible) values and there are no repeating groups.
2. Second Normal Form (2NF):
- A table is in 2NF if it is already in 1NF and every non-key attribute is fully dependent on the entire candidate key, not just part of it.
3. Third Normal Form (3NF):
- A table is in 3NF if it is already in 2NF and has no transitive dependency of non-key attributes on candidate keys.
4. Boyce-Codd Normal Form (BCNF):
- A table is in BCNF if every determinant is a candidate key or a superkey.
- Whenever an attribute determines another attribute, the determining attribute must be a candidate    key or superkey.
- BCNF handles certain dependency situations that 3NF can still allow.
