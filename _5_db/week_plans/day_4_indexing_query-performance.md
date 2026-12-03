## Part 1 - Interview Answers

# What is an index?

- An index is a separate data structure, usually a B-tree, managed by the database. It stores the column values in sorted order along with pointers to the actual rows, so the database can find rows efficiently instead of scanning the entire table. It is just like a book's index: if I want chapter nine, I use the page number to jump straight to it, and I don't have to turn every page.

# How does a database find rows without an index?
 
- Without an index, the database has to check every row one by one to find the matching ones. This is called a full table scan. It gets slower as the table grows, because the time grows with the number of rows.

# Why index is fast? Which data structure is used?

- An index is fast because it uses a B-tree. A B-tree keeps the values sorted, and each node has many children, so the tree stays very shallow. Searching takes O(log n) time, which means even millions of rows need only a few steps instead of scanning the whole table.

# How does a search work in a B-tree? Describe the path from the root to a leaf.

- In a B-tree, the search starts at the root and goes down to a leaf. At each node, I compare the key, for example 20, with the keys in that node and find the range it falls in. If it is smaller, I follow the left child, and if it is larger, I follow the right child, or a middle one if the node has more keys. I repeat this at every level until I reach the leaf, which holds the key and the pointer to the row.

# What is the relationship between a primary key and an index?

- When we create a primary key on a column, MySQL automatically creates a unique index on that column. In InnoDB it is the clustered index, which means the table rows themselves are stored in primary key order.

# What is the difference between clustered and non-clustered indexes?

- In a clustered index, the table data itself is stored in the index order, like a dictionary. In MySQL InnoDB, the primary key is the clustered index. A non-clustered index is a separate sorted structure, like a book's index at the back - it stores the column value with a pointer to the actual row.

# Which is the clustered index in InnoDB (your MySQL engine)?

- In InnoDB, the primary key is the clustered index.

# How many clustered indexes can a table have? Why?

- Only one clustered index is allowed, because the data is physically stored in one sorted order.

# Show how to create an index on the 'status' column of your 'tasks' table—provide the full 'CREATE INDEX' syntax.

- I created an index on the status column using CREATE INDEX. Before the index, EXPLAIN showed type ALL, which means a full table scan, and the key was NULL, so no index was used - all four rows were read. After creating the index, the type changed to ref, the key showed my index idx_status, and only two rows were read. This proves the query now uses the index.

# How will you check whether your query is using an index?

- I use EXPLAIN to check whether the query uses an index. I look at the key and type columns.

# One should know how to read the output of 'EXPLAIN': what do 'type', 'key', and 'rows' each indicate?

- In EXPLAIN, type tells how rows are read - ALL means a full table scan, ref means an index is used. key shows which index is used, or NULL if none. rows is the estimated number of rows examined - lower is better.

# What is a composite index? When would you create one?

- A composite index is an index on multiple columns. I create one when my queries filter on those columns together, for example an index on user_id and status instead of two separate indexes. The column order matters because of the leftmost prefix rule.

# Leftmost prefix rule: Given an index on (A, B, C), will the index be used for a query with a `WHERE B = ?` clause? Why or why not?

- No, the index will not be used for a query that filters only on b. A composite index on (a, b, c) follows the leftmost prefix rule. It is sorted by a first, then b within each a, then c. So it helps only when the query starts from the leftmost column: a, a and b, or a, b and c. If a is missing, MySQL cannot jump into the index, so it does a full scan. That is why the column order in a composite index should match the query patterns.

# The query is: WHERE a = ? AND b = ?. Will an index be used? The whole index or just a part of it?

- Yes, the index is used, but only partially. Since a is the leftmost column, MySQL uses the index to find the rows with that a value. But b is missing from the query, so the index cannot help with c. The c condition is checked after reading those rows.

# There is an index on (A, B) on the table. Query: `SELECT A, B FROM users WHERE A = ?`. Will MySQL read the actual rows from the table, or will the answer be retrieved directly from the index?

- No, MySQL does not need to read the table. All the columns in the query, a and b, are inside the index, so the result comes from the index itself. This is called a covering index, and it avoids extra table lookups.

# Why does an index not get used for `WHERE title LIKE '%task%'`, while it does get used for `WHERE title LIKE 'task%'`?

- With LIKE 'task%', the prefix is known, so MySQL can use the B-tree index to jump to that range. With LIKE '%task%', the leading wildcard means the value can start with anything, so the sorted order does not help and MySQL has to scan every row.

# What is the difference between a unique index and a normal index? Which one is used in your 'title-unique' design?

- Both indexes make lookups fast. The difference is that a UNIQUE index also enforces a rule: it does not allow duplicate values, and the database returns an error if you try to insert one. A normal index only speeds up searches and allows duplicates. In my task table, the title_key column has a UNIQUE index, so a duplicate title returns 409 Task already exists.

# Why isn't the 'unique' constraint applied directly to the 'title' field? Why was it applied to 'title_key' instead?

- I put the UNIQUE index on title_key, not on title. title_key is a normalized copy of the title, in lowercase and trimmed. So 'Buy Milk' and 'buy milk' become the same key, and the database rejects the second one as a duplicate. The title column keeps the user's original text for display.

# When does MySQL itself choose to ignore an index? For instance, when a column contains very few distinct values ​​(such as 'break'/'done' in a 'status' column).

- MySQL may ignore an index when the column has low cardinality. For example, with a status column that has only two or three values, a query returns a large share of the rows. Using the index and then reading each row from the table costs more than a full scan, so the optimizer chooses the full scan. That is why I did not create an index on the status column.

# Indexes are not free—what is the impact on insert, update, and delete operations? Why?

- Indexes are not free. They speed up reads, but they slow down writes. Every INSERT, UPDATE or DELETE must also update every index on that table. So more indexes mean slower writes and more storage. That is why we create indexes only for columns we actually search, filter or join on.

# Why does an index require extra storage? Where is it actually stored?

- An index is a separate B-Tree structure stored on disk, alongside the table data. It holds a copy of the indexed column values and pointers to the actual rows. Because it duplicates part of the data, every extra index uses more disk space. Index pages also take space in memory when they are used.

# Why is it a bad idea to add an index to every column?

- Indexing every column is a bad idea for three reasons. First, every INSERT, UPDATE or DELETE must update all the indexes, so writes become slow. Second, each index takes extra disk space and memory. Third, too many indexes can confuse the query optimizer, and it may pick a poor one. So we index only the columns used in WHERE, JOIN or ORDER BY, and we avoid low-cardinality columns like gender.

# Mention 2–3 situations where an index should not be created?

- We should not create an index in these cases. First, when the table is small, because a full scan is already fast and the index only adds overhead. Second, when the column has low cardinality, like a status with only two or three values, because the database will often ignore the index. Third, when the table has very heavy writes and few reads, because every write has to update the index too.

# Why is the benefit of an index less significant on a very small table?

- If a table is very small, the database can read the whole table quickly. So an index does not help much. Using the index first can even take more time. Indexes are useful when the table is big.

# A query is running slowly. What steps would you take to address it?

- First, I run EXPLAIN on the query. I check whether it does a full table scan, which index it uses, and how many rows it scans. Second, I look at the query itself: the WHERE, JOIN and ORDER BY columns, and whether a function on a column or a LIKE '%text' is stopping the index. Third, I add an index or rewrite the query. Then I run EXPLAIN again to confirm it is faster. I always measure first, I do not guess.

# The table contains millions of rows. You need to filter by 'status' and also sort by 'created_at'. How would you approach indexing?

- I would create a composite index on (status, created_at). The query filters by status, so status comes first. Inside each status value, the rows are already sorted by created_at, so the database does not need a separate sort. A single index on status alone is weak because it has low cardinality, but combined with created_at it works well on a table with lakhs of rows. Then I check with EXPLAIN.

# 'Type=all' appeared in the explanation. What does that mean, and what will you do now?

- type ALL means a full table scan. MySQL reads every row, and no index is used. First, I check the WHERE column and whether it already has an index. If it does, I check why it is not used, for example a function on the column, a LIKE with a leading wildcard, or a low-selectivity column. If there is no index, I create one on the right column. Then I run EXPLAIN again and the type should change to ref or range with fewer rows. A full scan is fine on a small table, or when the query needs most of the rows.

# How does an index work internally?

- An index is a separate B-Tree data structure, and it stays sorted. Each node has keys, and the leaf level stores the values with pointers to the actual rows. When I search, the database starts from the root and at every level it skips most of the data, so even with one crore rows it needs only three or four jumps. In InnoDB, the primary key is the clustered index, which means the table data itself is stored in that order. A secondary index stores the primary key in its leaf, and from there the database goes to the row. The trade-off is that reads become fast, but writes become slower because the tree must be updated, and it also uses extra storage.

# There are a high number of duplicate values ​​in a column (low selectivity). Is it worth creating an index? Why?

- No, an index on a low-selectivity column is usually not worth it. Selectivity means distinct values divided by total rows. If one value is in about 50 percent of the rows, the index still makes the database read half the table, so the optimizer prefers a full scan. Such a column is useful only as part of a composite index, for example status with created_at.

# Your gate/tasks currently fetch all rows at once. What problems might arise if the number of tasks reaches 100,000, and how would you address them?

- If we have one lakh tasks, returning all of them in one response is a problem. The database has to read and send a lot of data, the JSON response becomes very heavy, the Go server uses a lot of memory, and the client becomes slow or may even crash. The fix is pagination. I would add page and limit parameters, for example GET /tasks?page=2&limit=50, and use LIMIT and OFFSET in the query. For very large data, I would use cursor or keyset pagination, like WHERE id is greater than the last seen id, ORDER BY id, LIMIT 50, because OFFSET gets slower as it grows. The id column is indexed, so this stays fast.

# Does an index store null values?

- Yes, B-Tree indexes store NULL values, and IS NULL queries can use them.

# If you apply a function to a column in a `WHERE` clause (e.g., `LOWER(title)`), what happens to the index?

- The index is bypassed, because MySQL has to run the function on every row, which means a full scan. I would apply the function to the value, not the column.

# Can a query use more than one index?

- Yes, MySQL can combine indexes using index merge, and different tables in a join can use different indexes.

# In InnoDB, is an index on a foreign key created automatically, or does it have to be created manually?

- InnoDB creates an index on the foreign key column automatically if there is none.

# 2. Why do we need indexes?

We use indexes to improve query performance, especially for frequently filtered, joined, sorted, or searched columns.

Example:

SELECT *
FROM orders
WHERE user_id = 100;

An index on user_id can make this lookup much faster on a large table.

# 3. How does an index improve query performance?

- Without a useful index:

   Query
   ↓
   Scan many/all rows
   ↓
   Find matching rows

- With an index:

   Query
   ↓
   Index
   ↓
   Find relevant location
   ↓
   Fetch row

So fewer rows may need to be examined.

# 4. Why can't we index every column?

Indexes improve read performance, but they consume storage and add overhead to INSERT, UPDATE, and DELETE operations because the indexes also need to be maintained. Therefore, I create indexes based on actual query patterns rather than indexing every column.

# 5. What is a B-tree index?

A B-tree index is a tree-based index structure that maintains values in an ordered form and supports efficient equality and range lookups, as well as ordered access.

Examples:

WHERE id = 100
WHERE price > 1000
ORDER BY created_at

# 6. What is a hash index?

A hash index uses a hash-based structure to locate values efficiently, mainly for equality lookups such as =. It is not designed for ordered or range access in the same way a B-tree is.

# 7. B-tree vs Hash index

| B-tree                              | Hash                            |
| ----------------------------------- | ------------------------------- |
| Equality                            | Equality                        |
| Range queries                       | Not suited to range queries     |
| Ordering                            | Not suited to ordered traversal |
| Common for general-purpose indexing | Specialized use cases           |

# 8. What is a composite index?

A composite index is an index created on multiple columns.

Example:

CREATE INDEX idx_orders_user_status
ON orders(user_id, status);

It can help queries that use:
WHERE user_id = ?

or:

WHERE user_id = ?
AND status = ?

depending on the query and optimizer.

# 9. Why does column order matter?

Because the database organizes the composite index according to the specified column order.

For:
INDEX(user_id, status)
user_id is the leading column.
Therefore it can efficiently support access patterns beginning with user_id.

Changing it to:
INDEX(status, user_id)
creates a different index with different useful query patterns.

# 10. What is the leftmost-prefix rule?

For:
INDEX(A, B, C)
the index can generally support prefixes such as:
A
A + B
A + B + C

but not necessarily:
B
C
B + C

as the primary index access path.

# 11. What is selectivity?

Selectivity describes how well a column distinguishes between rows.

Example:

email → usually high selectivity
gender → usually low selectivity

If almost every row has a different email, searching by email can narrow the result significantly.

# 12. What is a full table scan?

- A full table scan means the database examines rows across the table to find matching data.
- The database has to check every row one by one to find the matching ones. This is called a full table scan.

Example:

10 million rows
      ↓
check rows
      ↓
find matching rows

# 13. Is a full table scan always bad?

No.
For a tiny table: 50 rows
a full scan may be cheaper than using an index.
The optimizer considers the estimated cost.

So, a full table scan is not inherently bad; it becomes concerning when a large number of unnecessary rows are being scanned for a query that could benefit from a better execution strategy.

# 14. What is a query optimizer?

The query optimizer is the database component that determines an efficient execution plan for a SQL query based on factors such as indexes, statistics, estimated row counts, join strategies, and query conditions.

# 15. What is EXPLAIN?

EXPLAIN shows the execution plan MySQL expects to use for a query. I use it to understand how tables are accessed, which indexes may be used, estimated rows, and other execution details.

Example:

EXPLAIN
SELECT *
FROM orders
WHERE user_id = 100;

# 16. What does possible_keys mean?

possible_keys shows indexes that MySQL considers potentially usable for the query. It doesn't mean MySQL actually used them.

# 17. What does key mean?

key shows the index that MySQL actually chose to use for that table access, if any.

So:

possible_keys → candidates
key           → selected index

# 18. What does rows mean?

rows is MySQL's estimate of how many rows it expects to examine for that part of the execution plan.

# 19. Why might MySQL not use an available index?

Several reasons:

The table is small
The optimizer estimates a table scan is cheaper
The index has poor selectivity
The query doesn't match the index's leading columns
A function/transformation prevents effective use
Data distribution/statistics
A large percentage of rows matches

Interview answer:

The existence of an index doesn't guarantee that MySQL will use it. The optimizer chooses the plan it estimates to be cheapest.

# 20. How would you investigate a slow query?

First I'd reproduce the query and use EXPLAIN or EXPLAIN ANALYZE to understand the execution plan. I'd check whether appropriate indexes are being used, how many rows are being examined, whether joins or sorting are expensive, and whether the query is filtering efficiently. Then I'd optimize the query or indexes based on the evidence and measure the performance again.

# 21. What is a covering index?

A covering index is an index that contains all the columns needed to answer a query, so the database may be able to get the required information directly from the index without fetching the full table row.

Example:

CREATE INDEX idx_user_status
ON orders(user_id, status);

Query:

SELECT user_id, status
FROM orders
WHERE user_id = 100;

The index already contains the selected columns.

# 22. What is a clustered index?

For MySQL/InnoDB:

The clustered index determines how the table's rows are organized around the primary key. The primary key is normally the clustered index.

Conceptually:

Primary Key
     ↓
Clustered index
     ↓
Row data

This is more important to understand than memorize deeply for SD1.

# 23. What is a secondary index?

A secondary index is an index other than the clustered/primary index.

Example:

CREATE INDEX idx_orders_user_id
ON orders(user_id);

That's a secondary index.

In InnoDB, a secondary index also contains the primary key value so the database can locate the corresponding clustered record when needed.

# 24. Primary key index vs secondary index

| Primary/clustered index            | Secondary index                     |
| ---------------------------------- | ----------------------------------- |
| Based on primary key               | Other indexed columns               |
| In InnoDB, clustered with row data | Separate index structure            |
| One clustered primary index        | Multiple secondary indexes possible |

Example:

PRIMARY KEY(id)

and:

INDEX(user_id)
INDEX(status)

The latter two are secondary indexes.

# 25. What happens to indexes during INSERT/UPDATE/DELETE?

- INSERT

Database must:
   Insert row
   +
   Update relevant indexes

- UPDATE

If an indexed value changes:
   Update row
   +
   Update index entries

- DELETE

   Delete row
   +
   Remove corresponding index entries

Therefore indexes improve reads but add write overhead.

# 26. Should foreign-key columns be indexed?

Foreign-key columns are often good candidates for indexes because they are commonly used in joins and filtering, but I wouldn't blindly index every foreign key. I'd consider the actual query patterns and database behavior.

For example:

CREATE INDEX idx_orders_user_id
ON orders(user_id);

# 27. Composite index vs multiple single-column indexes

Suppose:

WHERE user_id = ?
AND status = ?

Option A:

INDEX(user_id)
INDEX(status)

Option B:

INDEX(user_id, status)

A composite index can be more appropriate when the application frequently queries using that specific combination.

But there's no universal winner.

Choose based on actual workload and query patterns.

# 28. How does LIKE affect index usage?

Generally:

LIKE 'aalia%'

can use a B-tree index more effectively because the pattern has a known beginning.

But:

LIKE '%gmail.com'

starts with a wildcard, making normal B-tree index usage for locating the beginning of the value ineffective.

# 29. How can functions on indexed columns affect performance?

Example:

WHERE YEAR(created_at) = 2026

Applying a function to the indexed column can prevent the database from using the index as effectively for a range lookup.

Often prefer:

WHERE created_at >= '2026-01-01'
AND created_at < '2027-01-01'

This preserves a searchable range on created_at.

# 30. How would you optimize a slow JOIN?

I'd follow a process:

Slow JOIN
   ↓
EXPLAIN
   ↓
Check JOIN conditions
   ↓
Check indexes on JOIN columns
   ↓
Check filtering
   ↓
Check number of rows examined
   ↓
Check unnecessary columns
   ↓
Check sorting/grouping
   ↓
Optimize
   ↓
Measure again

Example:

SELECT u.name, o.amount
FROM users u
JOIN orders o
    ON u.id = o.user_id;

An index on:

orders.user_id can be useful for the join.

## Part 2 - Technical Practice

Use this schema:

   users
   ----------------
   id
   name
   email
   created_at

   orders
   ----------------
   id
   user_id
   status
   amount
   created_at

Assume:

users → 10 million rows
orders → 50 million rows

# 1. Create an index to make this query faster:

SELECT *
FROM orders
WHERE user_id = 100;

- CREATE INDEX idx_orders_user_id
ON orders(user_id);

# 2. Create a composite index for:

SELECT *
FROM orders
WHERE user_id = 100
  AND status = 'PAID';

- CREATE INDEX idx_orders_user_id_status
ON orders(user_id, status);

# 3. Would this composite index be useful for:

INDEX(user_id, status)

Query:

SELECT *
FROM orders
WHERE status = 'PAID';

Answer yes/no + why.

- No, not necessarily. Because user_id is the first column in the composite index, a query filtering only on status generally cannot use this index as effectively as an index beginning with status.

# 4. Which is generally more index-friendly?

A
WHERE email LIKE '%gmail.com'
B
WHERE email LIKE 'aalia%'

Explain why.

- B is more index friendly because a leading % prevents a normal B-tree index from efficiently narrowing the search based on the beginning of the string.

# 5.
You have:

SELECT *
FROM orders
WHERE user_id = 100;

There is already:
INDEX(user_id)

but the query is still slow.
What would you investigate before blindly adding another index?

- EXPLAIN
 ↓
Check chosen index
 ↓
Check estimated rows
 ↓
Check filtering
 ↓
Check JOINs
 ↓
Check sorting/grouping
 ↓
Check table size/data distribution
 ↓
Optimize
 ↓
Measure again

# 6. Given:

SELECT *
FROM orders
WHERE user_id = 100
ORDER BY created_at DESC
LIMIT 20;

What composite index would you consider?

- CREATE INDEX idx_orders_user_created
ON orders(user_id, created_at);

Why?

user_id
   ↓
find this user's orders
   ↓
created_at
   ↓
support ordering

This is better than just:
INDEX(created_at)

because the query first filters by user_id.

# 7. Why can adding too many indexes make INSERT slower? Explain in your own words.

- Because indexes also need to be maintain, if I insert new rows and any column apply index need to maintain.

# 8. What is the difference between: Index lookup and Full table scan?

- An index lookup uses an index to locate matching rows without scanning the entire table, whereas a full table scan examines rows across the table to find matches.

## Part 3 - Design Exercise

Now imagine our e-commerce application has:
50 million orders

and this endpoint is slow:
GET /users/100/orders?status=PAID

The SQL is:

SELECT *
FROM orders
WHERE user_id = 100
  AND status = 'PAID'
ORDER BY created_at DESC
LIMIT 20;

Currently:

   orders
   -------
   id
   user_id
   status
   amount
   created_at

and only this index exists:
PRIMARY KEY(id)

Your job

Design the indexing strategy.

Think about:

# What index would you add?

- CREATE INDEX idx_orders_user_status_created
ON orders(user_id, status, created_at);

# What column should come first?

- user_id → status → created_at

# Why?

- user_id and status are used for equality filtering, and created_at is used for ordering. Putting them together can allow MySQL to efficiently locate the relevant user's paid orders and retrieve them in the required order.

# What about created_at?

- apply composite index.

# Would you create separate indexes on user_id, status, and created_at?

- No, I use composite index for all three.

# How would you verify whether your index actually improved the query?

- use EXPLAIN to know the information.