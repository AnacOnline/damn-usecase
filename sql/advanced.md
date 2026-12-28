---
layout: default
title: Advanced
parent: SQL
nav_order: 3
permalink: /sql/advanced/
---

# SQL — Advanced

Difficulty: Advanced

## Objective

Write readable analytical queries with common table expressions, window functions and set operations, then protect data with transactions and keep queries fast with indexes.

## Sample tables

The queries below reuse the `users` and `orders` tables from [SQL — Intermediate]({{ '/sql/intermediate/' | relative_url }}), plus a small `employees` table to demonstrate recursive queries:

```sql
CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    manager_id INTEGER REFERENCES employees(id)
);

INSERT INTO employees (id, name, manager_id) VALUES
    (1, 'Claire', NULL),
    (2, 'Yassine', 1),
    (3, 'Mina', 1),
    (4, 'Leo', 2);
```

## Common table expressions (CTEs)

A CTE is a named subquery declared with `WITH`. It makes a long query easier to read and lets you reuse the same intermediate result:

```sql
WITH order_totals AS (
    SELECT user_id, COUNT(*) AS order_count, ROUND(SUM(amount), 2) AS total
    FROM orders
    GROUP BY user_id
)
SELECT u.name, t.order_count, t.total
FROM users AS u
JOIN order_totals AS t ON t.user_id = u.id
ORDER BY t.total DESC;
```

Several CTEs can be chained. Later CTEs can read the earlier ones:

```sql
WITH paid AS (
    SELECT user_id, ROUND(SUM(amount), 2) AS paid_total
    FROM orders
    WHERE status = 'paid'
    GROUP BY user_id
),
all_orders AS (
    SELECT user_id, COUNT(*) AS order_count
    FROM orders
    GROUP BY user_id
)
SELECT
    u.name,
    a.order_count,
    COALESCE(p.paid_total, 0) AS paid_total
FROM users AS u
JOIN all_orders AS a ON a.user_id = u.id
LEFT JOIN paid AS p ON p.user_id = u.id
ORDER BY paid_total DESC, u.name ASC;
```

### Recursive CTE

A recursive CTE references itself through `UNION ALL`. It is the standard way to walk a hierarchy such as an org chart:

```sql
WITH RECURSIVE org_chart (id, name, level) AS (
    -- Anchor: employees without a manager are at level 1
    SELECT id, name, 1
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: employees whose manager is already in the result
    SELECT e.id, e.name, org_chart.level + 1
    FROM employees AS e
    JOIN org_chart ON e.manager_id = org_chart.id
)
SELECT name, level
FROM org_chart
ORDER BY level, name;
```

The `RECURSIVE` keyword is required in PostgreSQL, MySQL and SQLite; SQL Server uses a plain `WITH`. Recursive CTEs need an anchor that stops the recursion and a join that moves one level closer to the leaves.

## Window functions

A window function computes a value over a set of rows related to the current row, without collapsing those rows like `GROUP BY` does. `OVER (...)` defines the window.

### Numbering rows

```sql
SELECT
    user_id,
    id AS order_id,
    amount,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC, id) AS position
FROM orders
ORDER BY user_id, position;
```

| Function | Ties receive | Example |
|---|---|---|
| `ROW_NUMBER()` | Different numbers (`1`, `2`, `3`) | Ranking with a deterministic order |
| `RANK()` | The same rank, then a gap (`1`, `1`, `3`) | Podium ranking |
| `DENSE_RANK()` | The same rank, no gap (`1`, `1`, `2`) | Tier lists |

### Running totals and previous rows

```sql
SELECT
    user_id,
    id AS order_id,
    created_at,
    amount,
    SUM(amount) OVER (
        PARTITION BY user_id
        ORDER BY created_at, id
    ) AS running_total
FROM orders
ORDER BY user_id, created_at, id;
```

`LAG()` and `LEAD()` read a value from a previous or next row in the same window:

```sql
SELECT
    user_id,
    created_at,
    amount,
    LAG(amount) OVER (PARTITION BY user_id ORDER BY created_at, id) AS previous_amount
FROM orders
ORDER BY user_id, created_at, id;
```

Unlike `GROUP BY`, window functions keep every row, so they are ideal for "top N per group" queries: number the rows inside a CTE, then filter on the position.

```sql
WITH ranked AS (
    SELECT
        user_id,
        id AS order_id,
        amount,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC, id) AS position
    FROM orders
)
SELECT user_id, order_id, amount
FROM ranked
WHERE position = 1
ORDER BY user_id;
```

## Set operations

Set operations combine the results of two queries. Both queries must return the same number of columns with compatible types:

```sql
-- UNION: all rows, duplicates removed
SELECT name FROM users WHERE city = 'Paris'
UNION
SELECT name FROM users WHERE age < 18
ORDER BY name;
```

| Operator | Result |
|---|---|
| `UNION` | Rows from both queries, duplicates removed |
| `UNION ALL` | Rows from both queries, duplicates kept (faster: no duplicate check) |
| `INTERSECT` | Only rows returned by both queries |
| `EXCEPT` | Rows returned by the first query but not the second |

```sql
-- Names of Paris users who are not minors
SELECT name FROM users WHERE city = 'Paris'
EXCEPT
SELECT name FROM users WHERE age < 18
ORDER BY name;
```

`ORDER BY` is written once, at the end, and applies to the combined result.

## EXISTS and correlated subqueries

A correlated subquery references a column from the outer query. `EXISTS` stops as soon as one matching row is found:

```sql
SELECT u.name
FROM users AS u
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id AND o.status = 'paid'
)
ORDER BY u.name;
```

`NOT EXISTS` is the safe way to find rows without a match. Prefer it to `NOT IN`, which returns nothing when the subquery contains a `NULL`.

## Transactions

A transaction groups several statements into one unit: either every change succeeds, or none of them is kept.

```sql
BEGIN;

UPDATE orders SET status = 'paid' WHERE id = 103;

INSERT INTO orders (id, user_id, amount, status, created_at)
VALUES (109, 4, 72.00, 'paid', '2026-03-20');

-- Check the result before making it permanent
SELECT * FROM orders WHERE user_id IN (2, 4);

-- COMMIT makes both changes permanent; ROLLBACK cancels everything since BEGIN.
COMMIT;
```

Transactions provide **atomicity** (all or nothing), **consistency** (constraints stay valid), **isolation** (concurrent transactions do not corrupt each other) and **durability** (committed changes survive a crash). Keep transactions short, and never leave one open while waiting for user input.

## Views

A view is a saved query that behaves like a read-only table:

```sql
CREATE VIEW paid_orders AS
SELECT u.name AS customer, o.id AS order_id, o.amount, o.created_at
FROM orders AS o
JOIN users AS u ON u.id = o.user_id
WHERE o.status = 'paid';

SELECT customer, order_id, amount
FROM paid_orders
ORDER BY amount DESC;
```

Views hide complexity and centralize business rules. They do not store data, so every query on a view runs its underlying query.

## Indexes and query plans

An index lets the database find rows without scanning the whole table, like the index at the back of a book:

```sql
CREATE INDEX idx_orders_user_id ON orders (user_id);

EXPLAIN SELECT * FROM orders WHERE user_id = 2;
```

`EXPLAIN` shows the plan chosen by the database (the exact output depends on the engine and version). Look for an index lookup or index scan instead of a full table scan.

- Index the columns used in `WHERE`, `JOIN`, `ORDER BY` and `GROUP BY`.
- Foreign key columns such as `orders.user_id` usually need an index; PostgreSQL does not create one automatically.
- Every index speeds reads but slows inserts, updates and deletes and takes disk space. Do not index every column.
- Keep conditions index-friendly: comparing a column directly (`created_at >= '2026-01-01'`) can use an index, while wrapping it in a function often prevents it.

## Safety reminder

Everything on this page builds SQL code from trusted identifiers and constants. As soon as a value comes from a user, send it as a bound parameter with a prepared statement; never concatenate it into the SQL text. Dynamic identifiers such as a sort column must be checked against an allowlist. See [SQL Injection]({{ '/exploits/sqli/' | relative_url }}) for examples and fixes.

## Exercise

1. Using a window function inside a CTE, return the most expensive order of each customer.
2. Show each order with a running total of the amounts for that customer, ordered by date.
3. Using a recursive CTE, list every employee with their level below Claire.

<details>
<summary>Show solution</summary>
<div markdown="1">

```sql
-- 1.
WITH ranked AS (
    SELECT
        user_id,
        id AS order_id,
        amount,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC, id) AS position
    FROM orders
)
SELECT user_id, order_id, amount
FROM ranked
WHERE position = 1
ORDER BY user_id;

-- 2.
SELECT
    user_id,
    id AS order_id,
    created_at,
    amount,
    SUM(amount) OVER (
        PARTITION BY user_id
        ORDER BY created_at, id
    ) AS running_total
FROM orders
ORDER BY user_id, created_at, id;

-- 3.
WITH RECURSIVE org_chart (id, name, level) AS (
    SELECT id, name, 1
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.name, org_chart.level + 1
    FROM employees AS e
    JOIN org_chart ON e.manager_id = org_chart.id
)
SELECT name, level
FROM org_chart
ORDER BY level, name;
```

</div>
</details>

## Related lessons

- [SQL — Beginner]({{ '/sql/beginner/' | relative_url }}) — simple requests on one table.
- [SQL — Intermediate]({{ '/sql/intermediate/' | relative_url }}) — joins, `GROUP BY`, aggregates and subqueries.
- [SQL Injection]({{ '/exploits/sqli/' | relative_url }}) — how untrusted input changes a query and how prepared statements stop it.
