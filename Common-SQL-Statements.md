# Querying
#### Basic query
```sql
SELECT *
FROM table_name;
```
#### Projection
```sql
SELECT column_name_1, column_name_2 
FROM table_name;
```
#### Conditional Query
```sql
SELECT *
FROM table_name
WHERE condition;
```
#### Grouping & Aggregation
```sql
SELECT *
FROM table_name
WHERE condition
GROUP BY grouped_column_names
HAVING aggregate_condition;
```
#### Grouping
```sql
SELECT *
FROM table_name
WHERE condition
GROUP BY grouped_column_names
HAVING aggregate_condition;
```
#### INNER JOIN
```sql
SELECT *
FROM table_name_1 AS t1 INNER JOIN table_name_2 AS t2 
  ON t1.column_name = t2.column_name;
```
#### OUTER JOIN
```sql
SELECT *
FROM table_name_1 AS t1 LEFT OUTER JOIN table_name_2 AS t2 
  ON t1.column_name = t2.column_name;
```
```sql
SELECT *
FROM table_name_1 AS t1 RIGHT OUTER JOIN table_name_2 AS t2 
  ON t1.column_name = t2.column_name;
```
#### NATURAL JOIN
```sql
SELECT *
FROM table_name_1 NATURAL JOIN table_name_2;
```
#### CROSS JOIN
```sql
SELECT *
FROM table_name_1 CROSS JOIN table_name_2;
```
```sql
SELECT *
FROM table_name_1, table_name_2;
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

5. __NUMERIC__ May contain integer or real values. The data is stored as text but converted as necessary.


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