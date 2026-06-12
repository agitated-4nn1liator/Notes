# Lookup Table
- A lookup table is a small, static table used to store reference data that doesn’t change often.
- It provides a list of valid values for certain fields, ensuring consistency and avoiding duplication.
- Often used to enforce data integrity by restricting inputs to predefined options.

**Example**

| `CountryCode` | `CountryName`  |
| ------------- | -------------- |
| IN            | India          |
| US            | United States  |
| UK            | United Kingdom |
Instead of typing “India” everywhere, you store IN in the main table and “India” is looked up from this table.
# Auditing Table
- An auditing table is used to track changes made to data in other tables.
- It records who changed what, when, and how—important for accountability and compliance.
- Often implemented with triggers or logging mechanisms in the database.
**Auditing Fields**
- Created Date Time
- Created By
- Updated Date Time
- Updated By

**Example**

| `AuditID` | `StudentID` | **Action** | `ChangedBy` | `ChangeDate` |
| -- | -- | -- | -- | -- |
| 1 | 101 | UPDATE | Admin | 2026-02-03 10:15 AM |
| 2 | 102 | DELETE | Teacher | 2026-02-03 11:00 AM |
If a student’s record is updated or deleted, the action is logged here.