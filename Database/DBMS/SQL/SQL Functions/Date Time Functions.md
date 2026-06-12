# DATE
- In MySQL, the DATE data type comes with a rich set of functions that let you extract, format, calculate, and manipulate dates. 
- These functions are essential for reporting, scheduling, and time-based queries.
## Current Date/Time Retrieval
- `CURDATE()` / `CURRENT_DATE` → Returns the current date (YYYY-MM-DD).
- `CURTIME()` / `CURRENT_TIME` → Returns the current time (HH:MM:SS).
- `NOW()` / `CURRENT_TIMESTAMP` → Returns current date and time.
- `SYSDATE()` → Returns the exact time the function executes (slightly different from `NOW()`).
- `UTC_DATE()` / `UTC_TIME()` / `UTC_TIMESTAMP()` → Returns current UTC date/time.
## Extraction Functions
- `YEAR(date)` → Extracts the year.
- `MONTH(date)` → Extracts the month number (1–12).
- `MONTHNAME(date)` → Returns the month name (e.g., "February").
- `DAY(date)` / `DAYOFMONTH(date)` → Extracts the day of the month.
- `DAYNAME(date)` → Returns the weekday name (e.g., "Wednesday").
- `WEEK(date)` / `WEEKOFYEAR(date)` → Returns the week number.
- `DAYOFWEEK(date)` → Returns weekday index (1 = Sunday, 7 = Saturday).
- `DAYOFYEAR(date)` → Returns day number in the year (1–366).
- `EXTRACT(part FROM date)` → General extractor (e.g., `EXTRACT(MONTH FROM order_date)`).
## Date Arithmetic
- `DATE_ADD(date, INTERVAL expr unit)` → Adds interval to a date.
- `DATE_SUB(date, INTERVAL expr unit)` → Subtracts interval from a date.
- `ADDDATE()` / `SUBDATE()` → Synonyms for `DATE_ADD` and `DATE_SUB`.
- `ADDTIME()` → Adds a time interval to a datetime.
### `MySQL`
```sql
-- Date Add
DATE_ADD(date, INTERVAL 5 DAY)
DATE_SUB(date, INTERVAL 2 MONTH)

-- Date Difference
DATEDIFF(date1, date2)        -- Days only
TIMESTAMPDIFF(DAY, d1, d2)
```
### `PostgreSQL`
```sql
-- Date Add
date + INTERVAL '5 days'

-- Date Difference
date1 - date2
AGE(date1, date2)
```
### SQL Server
```sql
-- Date Add
DATEADD(DAY, 5, date)

-- Date Difference
DATEDIFF(DAY, d1, d2)
```
### Oracle
```sql
-- Date Add
date + 5          -- Adds 5 days
ADD_MONTHS(date, 2)

-- Date Difference
date1 - date2    -- Returns difference in days
```
## Formatting And Conversion
- `DATE_FORMAT(date, format)` → Formats date into custom string.
- `STR_TO_DATE(str, format)` → Converts a string into a date using format specifiers.
- `CAST(date AS CHAR)` → Converts date to string.

| **Database** | **Function**                    |
| ------------ | ------------------------------- |
| `MySQL`      | `DATE_FORMAT(date, '%Y-%m-%d')` |
| `PostgreSQL` | `TO_CHAR(date, 'YYYY-MM-DD')`   |
| `SQL Server` | `FORMAT(date, 'yyyy-MM-dd')`    |
| `Oracle`     | `TO_CHAR(date, 'YYYY-MM-DD')`   |
## Comparison And Difference
- `DATEDIFF(date1, date2)` → Returns difference in days (date1 - date2).
- `TIMESTAMPDIFF(unit, datetime1, datetime2)` → Difference in specified unit (seconds, minutes, days, months, years).
- `LAST_DAY(date)` → Returns the last day of the month for the given date.
## Other Functions For Date
- `MAKEDATE(year, day_of_year)` → Creates a date from year and day number.
- `MAKETIME(hour, minute, second)` → Creates a time value.
- `TO_DAYS(date)` → Returns number of days since year 0.
- `FROM_DAYS(n)` → Converts number of days back to a date.
- `QUARTER(date)` → Returns quarter of the year (1–4).
# Current Date & Time Functions
These return the system's current date/time.

| **Purpose**       | `MySQL`           | `PostgreSQL`               | `SQL Server`              | `Oracle`                         |
| ----------------- | ----------------- | -------------------------- | ------------------------- | -------------------------------- |
| Current Date      | `CURDATE()`       | `CURRENT_DATE`             | `CAST(GETDATE() AS DATE)` | `SYSDATE`                        |
| Current Time      | `CURTIME()`       | `CURRENT_TIME`             | `CAST(GETDATE() AS TIME)` | `TO_CHAR(SYSDATE, 'HH24:MI:SS')` |
| Current Timestamp | `NOW()`           | `NOW()`                    | `GETDATE()`               | `SYSTIMESTAMP`                   |
| UTC Time          | `UTC_TIMESTAMP()` | `NOW() AT TIME ZONE 'UTC'` | `GETUTCDATE()`            | `SYS_EXTRACT_UTC(SYSTIMESTAMP)`  |
# Extracting Parts Of A Date
Used to get Year, Month, Day, etc.

| **Function**   | **Meaning**  |
| -------------- | ------------ |
| `YEAR(date)`   | Returns year |
| `MONTH(date)`  | Month number |
| `DAY(date)`    | Day of month |
| `HOUR(date)`   | Hour         |
| `MINUTE(date)` | Minute       |
| `SECOND(date)` | Second       |
**ANSI Standard Method (Works in all major DBs)**
```sql
SELECT EXTRACT(YEAR FROM order_date);
```
# Converting Strings To Dates

| **Database** | **Function**                            |
| ------------ | --------------------------------------- |
| `MySQL`      | `STR_TO_DATE('28-02-2026', '%d-%m-%y')` |
| `PostgreSQL` | `TO_DATE('28-02-2026','DD-MM-YYYY')`    |
| `SQL Server` | `CAST('2026-02-28' AS DATE)`            |
| `Oracle`     | `TO_DATE('28-02-2026','DD-MM-YYYY')`    |
# Truncating Dates

| **Database** | **Function**                       |
| ------------ | ---------------------------------- |
| `MySQL`      | `DATE(date_column)`                |
| `PostgreSQL` | `DATE_TRUNC('month', date_column)` |
| `SQL Server` | `CAST(datetime_column AS DATE)`    |
| `Oracle`     | `TRUNC(date_column)`               |
# Time Zone Functions

| **Database** | **Function**                            |
| ------------ | --------------------------------------- |
| `MySQL`      | `CONVERT_TZ(date,'UTC','Asia/Kolkata')` |
| `PostgreSQL` | `timestamp AT TIME ZONE 'UTC'`          |
| `SQL Server` | `date AT TIME ZONE 'UTC'`               |
| `Oracle`     | `FROM_TZ(timestamp,'UTC')`              |
# Special Utility Functions

| **Function**       | **Description**      | **Database**      |
| ------------------ | -------------------- | ----------------- |
| `LAST_DAY()`       | Last day of month    | `MySQL`, `Oracle` |
| `DAYNAME()`        | Name of weekday      | `MySQL`           |
| `WEEK()`           | Week number          | `MySQL`           |
| `QUARTER()`        | Quarter number       | `MySQL`           |
| `ISDATE()`         | Validates date       | `SQL Server`      |
| `MONTHS_BETWEEN()` | Difference in months | `Oracle`          |
