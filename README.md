# SQL-Technical-paper
Introduction
Databases are essential for storing, managing, and retrieving structured data. SQL (Structured Query Language) is the standard language for relational databases. Understanding fundamental concepts such as ACID, CAP, joins, aggregations, normalization, indexes, transactions, locks, isolation levels, and triggers is crucial for database design, reliability, and performance.
ACID Properties

ACID ensures reliable transactions:
| Property        | Description                               |
| --------------- | ----------------------------------------- |
| **Atomicity**   | Transactions are all-or-nothing.          |
| **Consistency** | Database remains in a valid state.        |
| **Isolation**   | Concurrent transactions do not interfere. |
| **Durability**  | Committed changes persist permanently.    |


Example:
```
BEGIN;
-- Deduct money from account 1
UPDATE accounts SET balance = balance - 100 WHERE id = 1;

-- Add money to account 2
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;  -- ensures both updates succeed together
```


CAP Theorem

CAP theorem applies to distributed databases:

C (Consistency): All nodes see the same data.

A (Availability): Every request receives a response.

P (Partition Tolerance): System continues to operate despite network partitions.

Key insight: Only 2 out of 3 can be fully guaranteed in distributed systems.
CAP Trade-off:
CAP Trade-off:
```
      Consistency
         / \
        /   \
Availability   Partition Tolerance
```


Joins

Joins combine data from multiple tables.

Join Type	Description
INNER JOIN	Only matching rows
LEFT JOIN	All rows from left table + NULLs for non-matches
RIGHT JOIN	All rows from right table + NULLs for non-matches
FULL OUTER JOIN	All rows from both tables, NULLs if no match
CROSS JOIN	Cartesian product
```
SELECT e.name, d.department_name
FROM employees e
INNER JOIN departments d
ON e.department_id = d.id;
```


Aggregations and Filters in Queries

Aggregations summarize data: COUNT(), SUM(), AVG(), MIN(), MAX().
Filters:

WHERE — before aggregation

HAVING — after aggregation
```
SELECT department_id, COUNT(*) AS employee_count
FROM employees
WHERE salary > 30000
GROUP BY department_id
HAVING COUNT(*) > 5;
```


Normalization
```
Normalization organizes data to reduce redundancy and ensure consistency.
| Normal Form | Description                       |
| ----------- | --------------------------------- |
| 1NF         | Eliminate repeating groups        |
| 2NF         | Eliminate partial dependencies    |
| 3NF         | Eliminate transitive dependencies |
| BCNF        | Stronger version of 3NF           |


Example:

Unnormalized Table:
| Student | Course  | Instructor |
| ------- | ------- | ---------- |
| Alice   | Math    | Mr. X      |
| Alice   | Physics | Mr. Y      |
```


Normalized Tables:
```
Students
StudentID | Name
1         | Alice
```


Courses
```
CourseID | Name    | Instructor
1        | Math    | Mr. X
2        | Physics | Mr. Y
```


Enrollments
```
StudentID | CourseID
1         | 1
1         | 2
```


Indexes
```
Indexes speed up data retrieval.
--Create an index on the employee name
CREATE INDEX idx_employee_name ON employees(name);
```
Types:

B-Tree: range and equality queries

Hash: exact match

Unique: enforce uniqueness

Composite: multiple columns

Transactions

Transactions ensure atomicity and consistency.

```
BEGIN;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
```
COMMIT;

COMMIT: save changes

ROLLBACK: undo changes

Locking Mechanisms

Locks prevent conflicts in concurrent access:

Shared Lock (S): multiple transactions can read simultaneously

Exclusive Lock (X): only one transaction can write

Row-level vs Table-level: fine-grained vs coarse-grained locking

Triggers

Triggers are automatic actions on table events (INSERT, UPDATE, DELETE).
```
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    updated_at TIMESTAMP DEFAULT now()
);

-- Trigger function

CREATE OR REPLACE FUNCTION update_modified_column()
RETURNS TRIGGER AS $$
BEGIN
   NEW.updated_at = now();
   RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger

CREATE TRIGGER update_timestamp
BEFORE UPDATE ON employees
FOR EACH ROW
EXECUTE FUNCTION update_modified_column();
```
Use Cases:

Audit logs

Enforce complex constraints

Automatic transformations


-- Conclusion

Understanding these concepts is crucial for:

Data integrity (ACID, Isolation Levels)

Efficient querying (Joins, Aggregations, Indexes)

Proper database design (Normalization)

Safe concurrent operations (Locks, Transactions, Triggers)



-- Resources



Here are direct resource links in  Resources section:

PostgreSQL Documentation – https://www.postgresql.org/docs/

CID Properties in DBMS – https://www.yugabyte.com/key-concepts/acid-properties/

CAP Theorem in DBMS – https://www.geeksforgeeks.org/dbms/the-cap-theorem-in-dbms/

Overview of Indexes in PostgreSQL – https://www.enterprisedb.com/postgres-tutorials/overview-postgresql-indexes

