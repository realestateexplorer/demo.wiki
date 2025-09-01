create interview questions and answers for TSQL
***
Of course! Here is a comprehensive list of T-SQL interview questions and answers, categorized by difficulty level (Beginner, Intermediate, and Advanced). Each question includes the answer and a "What to look for" section to help the interviewer understand the candidate's depth of knowledge.

---

### Beginner / Junior Developer Level

These questions focus on fundamental concepts and basic syntax.

#### 1. What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?

**Answer:**

*   **`DELETE`**: This is a DML (Data Manipulation Language) command.
    *   It removes rows from a table one by one based on a `WHERE` clause.
    *   If no `WHERE` clause is specified, it removes all rows.
    *   It logs each row deletion, so it can be slow for large tables.
    *   It can be rolled back.
    *   It does not reset the table's identity column.
    *   Triggers can be fired for each deleted row.

*   **`TRUNCATE`**: This is a DDL (Data Definition Language) command.
    *   It removes all rows from a table by deallocating the data pages.
    *   It is much faster than `DELETE` for large tables because it is minimally logged.
    *   It cannot be rolled back (though technically it's a logged operation and can be rolled back if wrapped in an explicit transaction).
    *   It resets the table's identity column to its seed value.
    *   It cannot be used on a table with a foreign key constraint.
    *   `DELETE` triggers are not fired.

*   **`DROP`**: This is a DDL command.
    *   It removes the entire table object, including its structure, data, indexes, constraints, and permissions.
    *   The table will no longer exist in the database.
    *   This action cannot be rolled back.

**What to look for:** The candidate should clearly distinguish between DML and DDL, understand the impact on logging and performance, and know the key differences like identity reset and rollback capability.

---

#### 2. Explain the difference between `INNER JOIN` and `LEFT JOIN`.

**Answer:**

*   **`INNER JOIN`**: Returns only the rows where the join condition is met in **both** tables. If a row in Table A has no matching row in Table B, it is excluded from the result set. It finds the intersection of the two tables.

*   **`LEFT JOIN`** (or `LEFT OUTER JOIN`): Returns **all** rows from the left table (the first one mentioned) and the matched rows from the right table. If there is no match for a row from the left table in the right table, the columns from the right table will contain `NULL` values.

**Example:**
If `Customers` is the left table and `Orders` is the right table, a `LEFT JOIN` will return all customers, even those who have never placed an order. An `INNER JOIN` will only return customers who have placed at least one order.

**What to look for:** A clear, concise explanation. Bonus points for providing a simple, practical example like customers and orders.

---

#### 3. What is the difference between `WHERE` and `HAVING` clauses?

**Answer:**

*   The **`WHERE`** clause is used to filter rows **before** any grouping or aggregation takes place. It operates on individual row data.
*   The **`HAVING`** clause is used to filter groups **after** the `GROUP BY` clause has been applied and aggregate functions (like `SUM()`, `COUNT()`, `AVG()`) have been calculated. It operates on the summarized group data.

**Execution Order:** `FROM` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `ORDER BY`

```sql
-- Get departments with more than 10 employees
SELECT
    DepartmentID,
    COUNT(EmployeeID) AS NumberOfEmployees
FROM Employees
WHERE HireDate > '2020-01-01' -- Filters individual employees first
GROUP BY DepartmentID
HAVING COUNT(EmployeeID) > 10; -- Filters the resulting groups
```

**What to look for:** The candidate must understand that `WHERE` filters rows and `HAVING` filters groups, and critically, the order in which they are processed in a query.

---

#### 4. What is the difference between a Primary Key and a Unique Key?

**Answer:**

| Feature | Primary Key | Unique Key |
| :--- | :--- | :--- |
| **Nullability** | Does **not** allow `NULL` values. | Allows **one** `NULL` value. |
| **Number per Table** | Only **one** Primary Key is allowed per table. | **Multiple** Unique Keys can exist on a table. |
| **Clustering** | By default, creates a **clustered index** on the column. | By default, creates a **non-clustered index**. |
| **Purpose** | To uniquely identify each record in the table. | To enforce uniqueness for a column or set of columns that are not the primary identifier. |

**What to look for:** A clear understanding of the key differentiators: nullability, the number allowed per table, and the default index type.

---
### Intermediate / Mid-Level Developer Level

These questions test more complex query construction, performance awareness, and T-SQL objects.

#### 5. What is the difference between a temporary table and a table variable?

**Answer:**

*   **Temporary Table (`#temp`)**:
    *   **Scope**: Visible to the session that created it and any nested stored procedures. A global temp table (`##temp`) is visible to all sessions.
    *   **Storage**: Physically created in the `tempdb` database.
    *   **Statistics**: Can have statistics created on it, which helps the query optimizer generate better execution plans.
    *   **Transactions**: Can be part of an explicit transaction; changes can be rolled back.
    *   **Indexing**: You can create indexes (including clustered) on a temp table after it's created.
    *   **Use Case**: Better for large datasets where performance is critical and indexing is needed.

*   **Table Variable (`DECLARE @t TABLE`)**:
    *   **Scope**: Limited to the batch, stored procedure, or function in which it is declared. Not visible to nested procedures.
    *   **Storage**: Primarily stored in memory, but can spill to `tempdb` if it grows large.
    *   **Statistics**: Does not have distribution statistics, which can lead to poor execution plans with large datasets (SQL Server often assumes it has only one row).
    *   **Transactions**: Not affected by explicit `ROLLBACK` statements from the outer transaction.
    *   **Indexing**: You can define a primary key or unique constraint inline at declaration time, which creates an index, but you can't add non-clustered indexes later.
    *   **Use Case**: Better for small, self-contained datasets where you don't need complex indexing or explicit transaction control.

**What to look for:** The candidate should go beyond a simple definition and discuss scope, statistics, transactions, and indexing. They should also be able to explain when to choose one over the other.

---

#### 6. What is a CTE (Common Table Expression), and why would you use one?

**Answer:**
A Common Table Expression (CTE) is a temporary, named result set that you can reference within a `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement. It is defined using the `WITH` clause.

**Reasons to use a CTE:**

1.  **Readability and Maintainability**: It breaks down complex queries into logical, readable steps. Instead of nesting many subqueries, you can define them as a sequence of CTEs.
2.  **Recursion**: CTEs are the only way to write recursive queries in SQL Server, which is useful for hierarchical data (e.g., organizational charts, bill of materials).
3.  **Self-Reference**: A CTE can be referenced multiple times within the same query, avoiding the need to rewrite the same subquery.

**Example (Non-Recursive):**
```sql
WITH Sales_CTE AS (
    SELECT
        SalesPersonID,
        YEAR(OrderDate) AS SalesYear,
        SUM(TotalDue) AS AnnualSales
    FROM Sales.SalesOrderHeader
    GROUP BY SalesPersonID, YEAR(OrderDate)
)
SELECT *
FROM Sales_CTE
WHERE AnnualSales > 100000
ORDER BY SalesYear, AnnualSales DESC;
```

**What to look for:** The candidate should explain what a CTE is and, more importantly, *why* it's beneficial (readability, recursion). Providing a simple syntax example is a great sign.

---

#### 7. Explain the difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`.

**Answer:**
These are all window functions used to assign a sequential integer to rows in a result set. They are used with an `OVER()` clause that specifies the partitioning and ordering.

*   **`ROW_NUMBER()`**: Assigns a unique, sequential number to each row (1, 2, 3, 4, 5). It never repeats numbers, even for ties.
*   **`RANK()`**: Assigns a rank based on the ordering. If there are ties in value, tied rows receive the same rank. However, a **gap** is left in the sequence for the next rank. (e.g., 1, 2, 2, 4, 5).
*   **`DENSE_RANK()`**: Similar to `RANK()`, it assigns the same rank to tied values. However, it does **not** leave a gap in the sequence. (e.g., 1, 2, 2, 3, 4).

**Example:**
| Salary | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` |
| :--- | :--- | :--- | :--- |
| 50000 | 1 | 1 | 1 |
| 60000 | 2 | 2 | 2 |
| 60000 | 3 | 2 | 2 |
| 70000 | 4 | 4 | 3 |
| 80000 | 5 | 5 | 4 |

**What to look for:** A precise explanation of how each function handles ties. The "gap vs. no gap" distinction between `RANK()` and `DENSE_RANK()` is the most important part.

---

### Advanced / Senior Developer Level

These questions test deep knowledge of performance tuning, architecture, and transaction control.

#### 8. What is the difference between a clustered and a non-clustered index?

**Answer:**

*   **Clustered Index**:
    *   **Physical Order**: A clustered index determines the physical order of data in a table. The leaf nodes of the clustered index *are the actual data rows*.
    *   **Quantity**: There can be only **one** clustered index per table because data can only be sorted in one physical order.
    *   **Structure**: The table itself becomes the clustered index.

*   **Non-Clustered Index**:
    *   **Logical Order**: A non-clustered index has a structure separate from the data rows. It contains the indexed column values and a row locator (a pointer) to the actual data row.
    *   **Quantity**: You can have **multiple** (up to 999) non-clustered indexes on a table.
    *   **Structure**: It is like the index at the back of a book; it points you to the location of the data but is not the data itself. A lookup involves finding the value in the index and then following the pointer to the data page (this is called a "Key Lookup" or "RID Lookup").

**What to look for:** The key concept is that the clustered index *is* the table's physical structure. A strong candidate will also mention key lookups and how a non-clustered index might need to go back to the clustered index/heap to retrieve columns not included in the index. Bonus points for mentioning a "covering index."

---

#### 9. What is an execution plan, and what are you looking for when analyzing one?

**Answer:**
An execution plan is a roadmap created by the SQL Server Query Optimizer that shows the exact steps and operators it will use to access data and execute a query.

**When analyzing an execution plan, I look for:**

1.  **High-Cost Operators**: Identify the operators that consume the highest percentage of the query cost. This is the first place to focus optimization efforts.
2.  **Scans vs. Seeks**:
    *   **Index Scan / Table Scan**: Reads the entire index or table. This can be very expensive for large tables and often indicates a missing or poorly designed index.
    *   **Index Seek**: Uses the B-tree structure of an index to efficiently find specific rows. Seeks are generally much more desirable than scans.
3.  **Key Lookups / RID Lookups**: This occurs when a non-clustered index is used to find a row, but the query needs columns that are not in that index. The engine then has to do an extra lookup into the clustered index or heap to retrieve the missing data. This can be fixed by creating a "covering index" that includes the necessary columns.
4.  **Estimated vs. Actual Rows**: Large discrepancies between the estimated number of rows and the actual number of rows returned by an operator can indicate outdated statistics. Running `UPDATE STATISTICS` can often resolve this and lead to a better plan.
5.  **Implicit Conversions**: Look for warnings about data type conversions, which can prevent the optimizer from using an index effectively (making the predicate non-SARGable).

**What to look for:** The candidate should not just define an execution plan but demonstrate practical knowledge of how to use it for performance tuning. Mentioning specific operators (Scans, Seeks, Lookups) and issues (outdated statistics, implicit conversions) shows genuine experience.

---

#### 10. Explain transaction isolation levels in SQL Server.

**Answer:**
Transaction isolation levels control the degree to which one transaction must be isolated from data modifications made by other concurrent transactions. They manage the trade-off between concurrency (multiple users accessing data) and consistency (users seeing accurate data).

The main levels, from least to most isolated, are:

1.  **Read Uncommitted**: The lowest level. Allows "dirty reads," meaning one transaction can read uncommitted changes made by another transaction. Highest concurrency, lowest consistency.
2.  **Read Committed**: The default level in SQL Server. Prevents dirty reads. A transaction can only read data that has been committed. However, it can still experience "non-repeatable reads" (data changing between reads within the same transaction) and "phantom reads" (new rows appearing).
3.  **Repeatable Read**: Prevents dirty reads and non-repeatable reads. It holds shared locks on all data it reads for the duration of the transaction, preventing other transactions from modifying it. However, "phantom reads" are still possible (other transactions can insert new rows that match the search criteria).
4.  **Serializable**: The highest level. Prevents dirty, non-repeatable, and phantom reads. It places a range lock on the data, preventing any modifications or insertions that would affect the result set. It provides the highest data consistency but at the cost of the lowest concurrency.
5.  **Snapshot**: An optimistic concurrency level. Instead of using locks, it provides each transaction with a "snapshot" of the data as it existed when the transaction began. This prevents reads from blocking writes and vice-versa, significantly improving concurrency while avoiding most read phenomena. `READ COMMITTED SNAPSHOT` is a very common and effective setting.

**What to look for:** A senior candidate should be able to name at least the four primary levels and explain the phenomena they prevent (dirty reads, non-repeatable reads, phantom reads). A truly advanced answer will also mention Snapshot isolation and its benefits.
***