# Querying
#### Basic query
```sql
SELECT *
FROM table;
```
#### Basic query
```sql
SELECT *
FROM table;
```



| Operator | Description | Example |
|----------|-------------|---------|
| = | Equal to | WHERE gender = 'M' |
| <>, != | Not equal to | WHERE gender <> 'M' |
| > | Greater than | WHERE num > 5 |
| < | Less than | WHERE num < 5 |
| >= | Greater than or equal to | WHERE num >= 5 |
| <= | Less than or equal to | WHERE num <= 5 |
| IS NULL | Value is NULL | WHERE num IS NULL |
| IS NOT NULL | Value is NULL | WHERE num IS NOT NULL |
| BETWEEN | Between an inclusive range | WHERE num BETWEEN 3 AND 5 |
| IN | Value is a list of values | WHERE num IN (3, 5, 8) |
| LIKE | Search for a pattern | WHERE str LIKE 'F%' |
| EXISTS | Does subquery have any rows | WHERE EXISTS (subquery) |

1. __INTEGER__ The value is a signed integer.

2. __REAL__ The value is a floating point value, stored as an 8-byte IEEE floating point number.

3. __TEXT__ The value is a text string.

4. __BLOB__ The value is a blob of data, stored exactly as it was input.

| Data type | Description |
|-----------|-------------|
| CHAR(n) | Character string. Fixed length n |
| VARCHAR(n) | Character string.  Variable length <= n |
| BINARY(n) | Binary string. Fixed length n |
| BOOLEAN | TRUE or FALSE values |
| VARBINARY(n) | Binary string. Variable length <= n |
| INTEGER(p) | Integer numerical (no decimal). Precision p |
| SMALLINT | Integer numerical (no decimal). Precision 5 |
| INTEGER | Integer numerical (no decimal). Precision 10 |
| BIGINT | Integer numerical (no decimal). Precision 19 |
| DECIMAL(p,s) | Exact numerical. precision p, scale s |
| NUMERIC(p,s) | Exact numerical. precision p, scale s |
| FLOAT(p) | Floating point number. mantissa precision p |
| REAL | Approximate numerical. Mantissa precision 7 |
| FLOAT | Approximate numerical. Mantissa precision 16 |
| DATE | Stores year, month, and day values |
| TIME | Stores hour, minute, and second values |
| TIMESTAMP | Stores year, month, day, hour, minute, and second values |

5. __NUMERIC__ May contain integer or real values. The data is stored as text but converted as necessary.

# Creating a Table
```sql
CREATE TABLE table_name (
column_name_1 datatype,
column_name_2 datatype,
..
);
```
#### Creating a Table with Constraints
```sql
CREATE TABLE table_name (
column_name_1 datatype,
column_name_2 datatype,
..
);
```