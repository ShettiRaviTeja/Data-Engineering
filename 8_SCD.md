# SCD
- SCD stands for Slowly Changing Dimension.
- In a data warehouse, dimension tables contain descriptive information about customers, products, employees, locations, etc.
- Sometimes this information changes.

## How should we handle this change in the data warehouse?
- Should we:
  - Ignore the change?
  - Overwrite the old value?
  - Maintain both old and new values?
  - Store the previous value in another column?
- These approaches are called SCD Types.

### SCD Type 0 - Retain Original Value
- In SCD Type 0, we never change the original value.
- Once a record is inserted, its value remains unchanged.
- Key points:
  - Original data is preserved.
  - No updates are performed.
  - Useful for attributes that should remain unchanged.
- Example: Customer's original registration date.

### SCD Type 1 - Overwrite Existing Data
- In SCD Type 1, we overwrite the old value with the new value.
- We do not maintain historical records.
- Key points:
  - Old value is overwritten.
  - No historical data is maintained.
  - Usually implemented using UPDATE or UPSERT/MERGE.
- Example: Correcting a spelling mistake in a customer's name.

### SCD Type 2 - Maintain Complete History
- In SCD Type 2, whenever a dimension attribute changes, we insert a new record instead of updating the existing record.
- This allows us to maintain historical information.
- We will insert one flag like is_current to say the active status.
- Instead of updating the existing record, we:
  1. Mark the old record as inactive.
  2. Insert a new record with the updated city.
  3. Mark the new record as current.
- Key points:
  - Maintains complete history.
  - Inserts a new record for every tracked change.
  - Uses surrogate keys.
  - Can use start date and end date or a current-record flag.
- Example: Maintaining a customer's historical address.

### SCD Type 3 - Maintain Previous Value
- In SCD Type 3, we maintain the current value and previous value in separate columns.
- Unlike Type 2, we don't create a new row for every change.
- Key Points:
  - Stores current and previous values.
  - Does not insert new rows.
  - Maintains limited history.
  - Usually suitable when only the immediately previous value is required.
