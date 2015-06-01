# Querying
Execution order for queries:  
1. FROM  
2. ON  
3. OUTER / INNER  
4. WHERE  
5. GROUP BY  
6. ROLLUP / CUBE  
7. HAVING  
8. SELECT  
9. DISTINCT  
10. ORDER BY  
11. LIMIT / TOP  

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
## Predicates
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
#### Grouping & Aggregation
```sql
SELECT grouped_column_names, aggregate_function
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
```sql
SELECT *
FROM table_name_1 AS t1 FULL OUTER JOIN table_name_2 AS t2 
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
### Set Operations
#### UNION
```sql
SELECT statement
UNION
SELECT statement;
```
#### INTERSECT
```sql
SELECT statement
INTERSECT
SELECT statement;
```
#### INTERSECT
```sql
SELECT statement
INTERSECT
SELECT statement;
```
#### Difference (EXCEPT)
```sql
SELECT statement
EXCEPT
SELECT statement;
```
### Subqueries
#### Non-Correlated Subqueries
```sql
SELECT *
FROM table_name AS t
WHERE t.column_name IN (SELECT statement);
```
```sql
SELECT *
FROM (SELECT statement)
WHERE condition;
```
```sql
SELECT *
FROM table_name AS t
WHERE condition
GROUP BY t.column_tuple
HAVING t.column_name IN (SELECT statement);
```
#### Correlated Subqueries
```sql
SELECT column_names, (SELECT statement_returning_single_value) 
FROM table_name;
```
```sql
SELECT *
FROM table_name
WHERE EXISTS (SELECT statement);
```
```sql
SELECT *
FROM table_name AS t
WHERE condition
GROUP BY t.column_tuple
HAVING t.column_name IN (SELECT statement);
```
Places to put Subqueries:  

| Non-Correlated | Correlated |
|----------------|------------|
| FROM | SELECT |
| WHERE | WHERE |
| HAVING | HAVING |
#### WITH Clause
```sql
WITH subquery_name_1 (column_name_1, column_name_1) AS
  (SELECT statement)
  subquery_name_2 (column_name_1, column_name_1) AS
  (SELECT statement)
SELECT statement;
```
#### CASE Expressions
```sql
CASE column_name
  WHEN condition_1 THEN result_1 
  WHEN condition_2 THEN result_2
  ...
  ELSE result_n
END
```
```sql
SELECT column_name_1, CASE column_name
  WHEN condition_1 THEN result_1 
  WHEN condition_2 THEN result_2
  ...
  ELSE result_n
END, column_name_2
FROM table_name;
```
#### Ordering Rows
```sql
SELECT *
FROM table_name
ORDER BY column_name_1;
```
#### Limiting Results
```sql
SELECT *
FROM table_name
LIMIT no_of_rows;
```
# Datatypes
For SQLite:  
1. __INTEGER__ The value is a signed integer.

2. __REAL__ The value is a floating point value, stored as an 8-byte IEEE floating point number.

3. __TEXT__ The value is a text string.

4. __BLOB__ The value is a blob of data, stored exactly as it was input.

5. __NUMERIC__ May contain integer or real values. The data is stored as text but converted as necessary.

In general for SQL:  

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
...
);
```
#### Creating a Table with Constraints
```sql
CREATE TABLE table_name (
column_name_1 datatype constraint,
column_name_2 datatype,
...
);
```
#### Primary and Foreign Key Constraints
```sql
CREATE TABLE table_name_1 (
column_name_1 datatype,
column_name_2 datatype,
..
PRIMARY KEY(primary_key_1, primary_key_2, ...)
FOREIGN KEY(foreign_key_1, foreign_key_2, ...) 
  REFERENCES table_name_2(column_name_1, column_key_2, ...) 
);
```
# Creating a View
```sql
CREATE VIEW view_name
AS SELECT statement;
```
# Deleting a Table
```sql
DROP TABLE table_name;
```
# Deleting a View
```sql
DROP VIEW view_name;
```
# Inserting a Row
```sql
INSERT INTO table_name(column_name_1, ...)
VALUES (value_1, ...),
(value_1, ...),
...;
```

Inserting the result of a query into a table.

```sql
INSERT INTO table_name(column_name_1, ...)
SELECT statement;
```

# Updating a Row
```sql
UPDATE table_name
SET column_name = value_1, ...
WHERE condition;
```
# Deleting a Row
```sql
DELETE FROM table_name
WHERE condition;
```