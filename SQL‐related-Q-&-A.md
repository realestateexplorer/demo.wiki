This is a comprehensive collection of 100 SQL multiple-choice questions and answers, categorized by difficulty and topic to help you prepare for technical interviews.

---

### **Category 1: SQL Basics & Data Definition Language (DDL)**

1.  **What does SQL stand for?**
    *   A) Simple Query Language
    *   B) Structured Query Language
    *   C) Standard Query Language
    *   D) Sequential Query Language
    *   **Answer: B**

2.  **Which SQL statement is used to extract data from a database?**
    *   A) EXTRACT
    *   B) GET
    *   C) SELECT
    *   D) OPEN
    *   **Answer: C**

3.  **Which SQL statement is used to update data in a database?**
    *   A) SAVE
    *   B) MODIFY
    *   C) UPDATE
    *   D) CHANGE
    *   **Answer: C**

4.  **Which SQL statement is used to delete data from a database?**
    *   A) REMOVE
    *   B) COLLAPSE
    *   C) DELETE
    *   D) DROP
    *   **Answer: C**

5.  **Which SQL statement is used to insert new data in a database?**
    *   A) ADD NEW
    *   B) INSERT INTO
    *   C) ADD RECORD
    *   D) INSERT NEW
    *   **Answer: B**

6.  **Which command is used to create a new table?**
    *   A) NEW TABLE
    *   B) GENERATE TABLE
    *   C) CREATE TABLE
    *   D) MAKE TABLE
    *   **Answer: C**

7.  **What is the difference between `DELETE` and `TRUNCATE`?**
    *   A) DELETE is a DDL command; TRUNCATE is a DML command.
    *   B) DELETE can be rolled back; TRUNCATE cannot (in most cases).
    *   C) DELETE removes the table structure; TRUNCATE does not.
    *   D) There is no difference.
    *   **Answer: B**

8.  **Which command is used to remove a table and its structure from the database?**
    *   A) DELETE TABLE
    *   B) REMOVE TABLE
    *   C) DROP TABLE
    *   D) TRUNCATE TABLE
    *   **Answer: C**

9.  **Which SQL command is used to add a column to an existing table?**
    *   A) MODIFY TABLE
    *   B) ALTER TABLE
    *   C) UPDATE TABLE
    *   D) INSERT COLUMN
    *   **Answer: B**

10. **In SQL, what is the default sorting order for `ORDER BY`?**
    *   A) Descending
    *   B) Alphabetical
    *   C) Ascending
    *   D) Random
    *   **Answer: C**

---

### **Category 2: Filtering & Sorting (DML)**

11. **Which keyword is used to return only different values?**
    *   A) UNIQUE
    *   B) DIFFERENT
    *   C) DISTINCT
    *   D) EXCLUSIVE
    *   **Answer: C**

12. **Which operator is used to filter for a range of values?**
    *   A) WITHIN
    *   B) RANGE
    *   C) BETWEEN
    *   D) IN
    *   **Answer: C**

13. **Which operator is used to search for a specified pattern in a column?**
    *   A) GET
    *   B) FIND
    *   C) LIKE
    *   D) MATCH
    *   **Answer: C**

14. **In a `LIKE` clause, which wildcard represents zero, one, or multiple characters?**
    *   A) `_` (Underscore)
    *   B) `*` (Asterisk)
    *   C) `%` (Percent)
    *   D) `?` (Question Mark)
    *   **Answer: C**

15. **In a `LIKE` clause, which wildcard represents a single character?**
    *   A) `%`
    *   B) `*`
    *   C) `_`
    *   D) `$`
    *   **Answer: C**

16. **How do you select all columns from a table named "Customers"?**
    *   A) `SELECT [all] FROM Customers`
    *   B) `SELECT Customers`
    *   C) `SELECT * FROM Customers`
    *   D) `GET * FROM Customers`
    *   **Answer: C**

17. **Which keyword is used to filter the result of an aggregate function?**
    *   A) WHERE
    *   B) HAVING
    *   C) GROUP BY
    *   D) ORDER BY
    *   **Answer: B**

18. **Which SQL statement is used to sort the result-set?**
    *   A) SORT BY
    *   B) ALIGN BY
    *   C) ORDER BY
    *   D) GROUP BY
    *   **Answer: C**

19. **What is the correct order of clauses in a SELECT statement?**
    *   A) SELECT, FROM, WHERE, HAVING, GROUP BY
    *   B) SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY
    *   C) SELECT, WHERE, FROM, GROUP BY
    *   D) SELECT, FROM, ORDER BY, WHERE
    *   **Answer: B**

20. **Which operator is used to test for empty values?**
    *   A) IS EMPTY
    *   B) IS NULL
    *   C) = NULL
    *   D) IS BLANK
    *   **Answer: B**

---

### **Category 3: Joins**

21. **Which JOIN returns all records when there is a match in either left or right table?**
    *   A) INNER JOIN
    *   B) LEFT JOIN
    *   C) RIGHT JOIN
    *   D) FULL OUTER JOIN
    *   **Answer: D**

22. **Which JOIN returns all records from the left table, and the matched records from the right table?**
    *   A) LEFT JOIN
    *   B) INNER JOIN
    *   C) RIGHT JOIN
    *   D) CROSS JOIN
    *   **Answer: A**

23. **Which JOIN returns only the records that have matching values in both tables?**
    *   A) OUTER JOIN
    *   B) LEFT JOIN
    *   C) INNER JOIN
    *   D) FULL JOIN
    *   **Answer: C**

24. **What is a Self-Join?**
    *   A) Joining a table to a different database
    *   B) Joining a table to itself
    *   C) A join that requires no ON clause
    *   D) A join between two tables with the same name in different schemas
    *   **Answer: B**

25. **What is a Cross Join?**
    *   A) A join that results in a Cartesian product (all combinations)
    *   B) A join between two servers
    *   C) A join using the `>` operator
    *   D) Another name for Inner Join
    *   **Answer: A**

26. **If Table A has 5 rows and Table B has 3 rows, how many rows will a CROSS JOIN produce?**
    *   A) 8
    *   B) 5
    *   C) 15
    *   D) 2
    *   **Answer: C**

27. **Which keyword is used to combine the result-set of two or more SELECT statements (and removes duplicates)?**
    *   A) JOIN
    *   B) PLUS
    *   C) UNION
    *   D) COMBINE
    *   **Answer: C**

28. **What is the difference between `UNION` and `UNION ALL`?**
    *   A) UNION ALL includes duplicates; UNION does not.
    *   B) UNION is faster than UNION ALL.
    *   C) UNION ALL can only be used on numbers.
    *   D) There is no difference.
    *   **Answer: A**

29. **Which join is essentially an Inner Join that uses the same column names?**
    *   A) SELF JOIN
    *   B) NATURAL JOIN
    *   C) LEFT JOIN
    *   D) OUTER JOIN
    *   **Answer: B**

30. **To use UNION, the SELECT statements must have:**
    *   A) The same number of columns
    *   B) Similar data types in corresponding columns
    *   C) The same order of columns
    *   D) All of the above
    *   **Answer: D**

---

### **Category 4: Aggregate Functions & Grouping**

31. **Which function returns the number of rows in a table?**
    *   A) SUM()
    *   B) TOTAL()
    *   C) COUNT()
    *   D) NUMBER()
    *   **Answer: C**

32. **Which function returns the highest value in a column?**
    *   A) HIGH()
    *   B) TOP()
    *   C) MAX()
    *   D) UPPER()
    *   **Answer: C**

33. **Which function returns the average value of a numeric column?**
    *   A) MEAN()
    *   B) AVG()
    *   C) MID()
    *   D) AVERAGE()
    *   **Answer: B**

34. **Which function calculates the total sum of a numeric column?**
    *   A) ADD()
    *   B) TOTAL()
    *   C) SUM()
    *   D) COUNT()
    *   **Answer: C**

35. **Can you use `WHERE` to filter groups created by `GROUP BY`?**
    *   A) Yes
    *   B) No, you must use `HAVING`.
    *   **Answer: B**

36. **Which statement is correct?**
    *   A) WHERE is used before GROUP BY; HAVING is used after GROUP BY.
    *   B) HAVING is used before GROUP BY; WHERE is used after.
    *   C) WHERE and HAVING are interchangeable.
    *   D) GROUP BY is always required for WHERE.
    *   **Answer: A**

37. **What does `COUNT(*)` do?**
    *   A) Counts only non-null values
    *   B) Counts all rows including NULLs
    *   C) Counts only distinct values
    *   D) Counts columns
    *   **Answer: B**

38. **Which function is used to convert a string to uppercase?**
    *   A) UPPER() or UCASE()
    *   B) BIG()
    *   C) MAX()
    *   D) STRING_UP()
    *   **Answer: A**

39. **How do you find the number of "Customers" in each "Country"?**
    *   A) `SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country`
    *   B) `SELECT COUNT(CustomerID) FROM Customers`
    *   C) `SELECT Country FROM Customers GROUP BY CustomerID`
    *   D) `SELECT SUM(CustomerID) FROM Customers GROUP BY Country`
    *   **Answer: A**

40. **Which aggregate function ignores NULL values?**
    *   A) SUM()
    *   B) AVG()
    *   C) COUNT(column_name)
    *   D) All of the above
    *   **Answer: D**

---

### **Category 5: Constraints & Data Integrity**

41. **What is a PRIMARY KEY?**
    *   A) A key that can be null
    *   B) A unique identifier for each row in a table
    *   C) A key used to connect to another table
    *   D) A password for the database
    *   **Answer: B**

42. **Can a table have more than one Primary Key?**
    *   A) Yes
    *   B) No (But it can have a composite key made of multiple columns)
    *   **Answer: B**

43. **What is a FOREIGN KEY?**
    *   A) A key used for encryption
    *   B) A column in one table that points to the Primary Key in another table
    *   C) A key that must be a string
    *   D) A key used by external users only
    *   **Answer: B**

44. **Which constraint ensures that all values in a column are different?**
    *   A) NOT NULL
    *   B) CHECK
    *   C) UNIQUE
    *   D) PRIMARY KEY
    *   **Answer: C**

45. **Which constraint ensures that a column cannot have a NULL value?**
    *   A) UNIQUE
    *   B) NOT NULL
    *   C) CHECK
    *   D) DEFAULT
    *   **Answer: B**

46. **Which constraint is used to limit the value range that can be placed in a column?**
    *   A) CHECK
    *   B) LIMIT
    *   C) ENFORCE
    *   D) RANGE
    *   **Answer: A**

47. **Which constraint is used to provide a default value for a column when none is specified?**
    *   A) AUTO
    *   B) SET
    *   C) DEFAULT
    *   D) PRIMARY
    *   **Answer: C**

48. **What is an "Index" in SQL?**
    *   A) A list of all tables
    *   B) A data structure that improves the speed of data retrieval
    *   C) A summary of the database
    *   D) A backup file
    *   **Answer: B**

49. **Which command is used to create an index?**
    *   A) MAKE INDEX
    *   B) ADD INDEX
    *   C) CREATE INDEX
    *   D) INDEX ON
    *   **Answer: C**

50. **What is a "Composite Key"?**
    *   A) A key made of a string and a number
    *   B) A primary key consisting of two or more columns
    *   C) A foreign key that points to two tables
    *   D) An encrypted key
    *   **Answer: B**

---

### **Category 6: Normalization & Database Design**

51. **What is Database Normalization?**
    *   A) The process of backup and recovery
    *   B) Organizing data to reduce redundancy and improve data integrity
    *   C) Making the database run on all operating systems
    *   D) Converting text to numbers
    *   **Answer: B**

52. **Which Normal Form (NF) deals with removing partial functional dependencies?**
    *   A) 1NF
    *   B) 2NF
    *   C) 3NF
    *   D) BCNF
    *   **Answer: B**

53. **To be in 1st Normal Form (1NF), a table must:**
    *   A) Have no duplicate rows
    *   B) Contain only atomic (indivisible) values
    *   C) Have a primary key
    *   D) All of the above
    *   **Answer: D**

54. **Which Normal Form (NF) deals with removing transitive dependencies?**
    *   A) 1NF
    *   B) 2NF
    *   C) 3NF
    *   D) 4NF
    *   **Answer: C**

55. **What is an "Entity" in database design?**
    *   A) A database connection
    *   B) A real-world object (like a User or Product) that stores data in a table
    *   C) A SQL query
    *   D) A primary key
    *   **Answer: B**

56. **What is a "Relationship" in a database?**
    *   A) The connection between a user and the server
    *   B) The link between two tables using keys
    *   C) The speed of the query
    *   D) A set of rules for naming tables
    *   **Answer: B**

57. **Which relationship type is most common in databases?**
    *   A) One-to-One
    *   B) One-to-Many
    *   C) Many-to-Many (usually resolved via a junction table)
    *   D) None-to-None
    *   **Answer: B**

58. **How is a Many-to-Many relationship implemented?**
    *   A) Using two Primary Keys in one table
    *   B) Using a third table (Junction/Bridge table)
    *   C) By using a very long column
    *   D) It cannot be implemented
    *   **Answer: B**

59. **What does ACID stand for in database transactions?**
    *   A) Atomicity, Consistency, Isolation, Durability
    *   B) Accuracy, Consistency, Internal, Direct
    *   C) Access, Control, Integrity, Data
    *   D) Always, Constant, Instant, Durable
    *   **Answer: A**

60. **What is an "ER Diagram"?**
    *   A) Easy Recovery Diagram
    *   B) Entity Relationship Diagram
    *   C) Entry Row Diagram
    *   D) Encrypted Relation Diagram
    *   **Answer: B**

---

### **Category 7: Advanced Queries (Subqueries, Views, CTEs)**

61. **What is a Subquery?**
    *   A) A query that runs after the main query
    *   B) A query nested inside another SQL query
    *   C) A smaller database
    *   D) A query that only selects one column
    *   **Answer: B**

62. **Where can a subquery be used?**
    *   A) Inside a SELECT clause
    *   B) Inside a FROM clause
    *   C) Inside a WHERE clause
    *   D) All of the above
    *   **Answer: D**

63. **What is a Correlated Subquery?**
    *   A) A subquery that uses values from the outer query
    *   B) A subquery that returns multiple tables
    *   C) A subquery that is not related to the main query
    *   D) A query that runs on a different server
    *   **Answer: A**

64. **What is a "View"?**
    *   A) A physical copy of data
    *   B) A virtual table based on the result-set of an SQL statement
    *   C) A tool for monitoring database performance
    *   D) A type of index
    *   **Answer: B**

65. **Why use a View?**
    *   A) To simplify complex queries
    *   B) For security (to hide specific columns)
    *   C) To provide a consistent interface
    *   D) All of the above
    *   **Answer: D**

66. **What does CTE stand for?**
    *   A) Common Table Expression
    *   B) Control Table Entry
    *   C) Calculated Table Entity
    *   D) Core Table Extension
    *   **Answer: A**

67. **Which keyword is used to start a CTE?**
    *   A) START
    *   B) USING
    *   C) WITH
    *   D) AS
    *   **Answer: C**

68. **What is the difference between a CTE and a Subquery?**
    *   A) CTEs can be recursive; subqueries cannot.
    *   B) CTEs are often more readable.
    *   C) Subqueries can be used in the WHERE clause more easily.
    *   D) All of the above.
    *   **Answer: D**

69. **Which operator is used to check if a subquery returns any rows?**
    *   A) ANY
    *   B) SOME
    *   C) EXISTS
    *   D) IN
    *   **Answer: C**

70. **What is the difference between `IN` and `EXISTS`?**
    *   A) IN is better for small static lists; EXISTS is generally faster for subqueries.
    *   B) IN is only for numbers.
    *   C) EXISTS is only for strings.
    *   D) There is no difference.
    *   **Answer: A**

---

### **Category 8: Transactions & Locking**

71. **What is a Transaction?**
    *   A) A single SQL statement
    *   B) A sequence of operations performed as a single logical unit of work
    *   C) A payment made to the database provider
    *   D) A data backup
    *   **Answer: B**

72. **Which command is used to save all changes made during a transaction?**
    *   A) SAVE
    *   B) COMMIT
    *   C) ROLLBACK
    *   D) FINISH
    *   **Answer: B**

73. **Which command is used to undo changes made during a transaction?**
    *   A) UNDO
    *   B) DELETE
    *   C) ROLLBACK
    *   D) RESET
    *   **Answer: C**

74. **In ACID, what does "Atomicity" mean?**
    *   A) The transaction is small
    *   B) The transaction is either fully completed or not performed at all
    *   C) The data is stored in atoms
    *   D) The transaction is fast
    *   **Answer: B**

75. **What is a "Deadlock"?**
    *   A) When the database is deleted
    *   B) When two transactions are waiting for each other to release locks
    *   C) When the server is turned off
    *   D) When a query has an error
    *   **Answer: B**

76. **What is "Dirty Read"?**
    *   A) Reading data that is incorrect
    *   B) Reading data that has been modified by another transaction but not yet committed
    *   C) Reading data from a backup
    *   D) Reading data without a password
    *   **Answer: B**

77. **Which Isolation Level prevents all concurrency side effects (Dirty reads, Non-repeatable reads, Phantoms)?**
    *   A) Read Uncommitted
    *   B) Read Committed
    *   C) Repeatable Read
    *   D) Serializable
    *   **Answer: D**

78. **What is an "Exclusive Lock"?**
    *   A) A lock that allows others to read but not write
    *   B) A lock that prevents any other transaction from accessing the resource
    *   C) A lock for VIP users
    *   D) A lock on the whole database
    *   **Answer: B**

79. **What is a "Shared Lock"?**
    *   A) A lock that allows multiple transactions to read a resource
    *   B) A lock that allows everyone to write
    *   C) A lock used for public tables
    *   D) No such thing as a shared lock
    *   **Answer: A**

80. **Which command is used to set a point in a transaction to which you can roll back?**
    *   A) MARK
    *   B) SAVEPOINT
    *   C) CHECKPOINT
    *   D) BREAK
    *   **Answer: B**

---

### **Category 9: Stored Procedures, Triggers & Functions**

81. **What is a Stored Procedure?**
    *   A) A list of database users
    *   B) A prepared SQL code that you can save and reuse
    *   C) A physical storage device
    *   D) A table with no data
    *   **Answer: B**

82. **What is a "Trigger"?**
    *   A) A button in the UI
    *   B) A special type of stored procedure that automatically runs when an event occurs in the database
    *   C) A SQL error
    *   D) A way to delete data
    *   **Answer: B**

83. **Which event can fire a trigger?**
    *   A) INSERT
    *   B) UPDATE
    *   C) DELETE
    *   D) All of the above
    *   **Answer: D**

84. **What is the difference between a Function and a Stored Procedure?**
    *   A) Functions must return a value; Procedures do not have to.
    *   B) Functions can be used in a SELECT statement; Procedures cannot.
    *   C) Both A and B are correct.
    *   D) There is no difference.
    *   **Answer: C**

85. **What is "Dynamic SQL"?**
    *   A) SQL that runs very fast
    *   B) SQL code that is generated and executed at runtime
    *   C) SQL used for animations
    *   D) SQL used in mobile apps
    *   **Answer: B**

86. **What is an "In-parameter" in a stored procedure?**
    *   A) A value passed into the procedure
    *   B) A value the procedure returns
    *   C) A column name
    *   D) A local variable
    *   **Answer: A**

87. **What is a "Cursor"?**
    *   A) A mouse pointer
    *   B) A database object used to retrieve and manipulate data one row at a time
    *   C) A SQL syntax error
    *   D) A primary key
    *   **Answer: B**

88. **Which command is used to invoke a Stored Procedure?**
    *   A) RUN
    *   B) EXECUTE or CALL
    *   C) START
    *   D) DO
    *   **Answer: B**

89. **Can a Trigger be manually executed?**
    *   A) Yes
    *   B) No (It only fires on events)
    *   **Answer: B**

90. **What is a "Scalar Function"?**
    *   A) A function that returns a table
    *   B) A function that returns a single value
    *   C) A function that calculates weight
    *   D) A function with no arguments
    *   **Answer: B**

---

### **Category 10: Performance, Security & DB Types**

91. **What is the purpose of `EXPLAIN` in SQL?**
    *   A) To show the database documentation
    *   B) To show the execution plan of a query for performance tuning
    *   C) To explain the meaning of a column
    *   D) To fix syntax errors
    *   **Answer: B**

92. **Which of the following helps prevent SQL Injection?**
    *   A) Using Prepared Statements (Parameterized Queries)
    *   B) Using `SELECT *`
    *   C) Giving all users admin access
    *   D) Disabling the firewall
    *   **Answer: A**

93. **What is "Denormalization"?**
    *   A) Deleting the database
    *   B) Intentionally adding redundancy to a database to improve read performance
    *   C) Fixing normalization errors
    *   D) Converting numbers to text
    *   **Answer: B**

94. **What is a "Clustered Index"?**
    *   A) An index that stores data in a separate file
    *   B) An index that determines the physical order of data in a table
    *   C) An index with many columns
    *   D) A temporary index
    *   **Answer: B**

95. **How many Clustered Indexes can a table have?**
    *   A) One
    *   B) Unlimited
    *   C) None
    *   D) One per column
    *   **Answer: A**

96. **What is "NoSQL"?**
    *   A) A language with no SELECT statement
    *   B) A non-relational database for distributed data
    *   C) A database that uses files instead of tables
    *   D) A SQL version that is free
    *   **Answer: B**

97. **Which SQL command is used to give a user permission to the database?**
    *   A) ALLOW
    *   B) GRANT
    *   C) PERMIT
    *   D) OPEN
    *   **Answer: B**

98. **Which SQL command is used to take away permissions?**
    *   A) REMOVE
    *   B) REVOKE
    *   C) DENY
    *   D) CLOSE
    *   **Answer: B**

99. **What is "Database Sharding"?**
    *   A) Deleting old data
    *   B) Horizontal partitioning of data across multiple servers
    *   C) Combining two databases
    *   D) Encrypting the database
    *   **Answer: B**

100. **What is a "Data Warehouse"?**
    *   A) A small local database
    *   B) A large system used for data analysis and reporting
    *   C) A place where servers are stored
    *   D) A backup folder
    *   **Answer: B**