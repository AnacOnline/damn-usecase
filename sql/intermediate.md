---
layout: default
title: Intermediate
parent: SQL
nav_order: 2
permalink: /sql/intermediate/
---

# SQL — Intermediate

Difficulty: Intermediate

## Objective

Combine tables, summarize groups of rows and use subqueries to answer real questions such as "how much has each customer spent?".

## Sample tables

Create the `users` table and an `orders` table linked to it. Each order belongs to one user through `user_id`.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    age INTEGER,
    city TEXT
);

INSERT INTO users (id, name, email, age, city) VALUES
    (1, 'Amina', 'amina@example.com', 21, 'Paris'),
    (2, 'Bruno', 'bruno@example.com', 34, 'Lyon'),
    (3, 'Chloé', 'chloe@example.com', 28, 'Paris'),
    (4, 'David', 'david@example.com', 17, 'Marseille'),
    (5, 'Emma', 'emma@example.com', 42, 'Lyon'),
    (6, 'Farid', 'farid@example.com', 29, NULL);

CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id),
    amount REAL NOT NULL,
    status TEXT NOT NULL,
    created_at TEXT NOT NULL
);

INSERT INTO orders (id, user_id, amount, status, created_at) VALUES
    (101, 1, 49.90, 'paid', '2026-01-05'),
    (102, 1, 120.00, 'paid', '2026-01-20'),
    (103, 2, 35.50, 'pending', '2026-02-02'),
    (104, 3, 89.99, 'paid', '2026-02-11'),
    (105, 3, 15.00, 'cancelled', '2026-02-14'),
    (106, 5, 240.00, 'paid', '2026-03-01'),
    (107, 2, 64.50, 'paid', '2026-03-08'),
    (108, 5, 18.25, 'pending', '2026-03-15');
```

David (id 4) and Farid (id 6) have no orders; that will matter for joins.

## JOIN: combine tables

`JOIN` (the same as `INNER JOIN`) returns only rows that have a match in both tables:

```sql
SELECT users.name, orders.amount, orders.status
FROM users
JOIN orders ON orders.user_id = users.id;
```

Use short aliases to keep queries readable:

```sql
SELECT u.name, o.id AS order_id, o.amount
FROM users AS u
JOIN orders AS o ON o.user_id = u.id
WHERE o.status = 'paid'
ORDER BY o.amount DESC;
```

`LEFT JOIN` keeps every row of the left table, even when there is no match on the right. Missing columns become `NULL`:

```sql
SELECT u.name, o.id AS order_id, o.amount
FROM users AS u
LEFT JOIN orders AS o ON o.user_id = u.id
ORDER BY u.name, o.id;
```

To find users who have never ordered, keep the `LEFT JOIN` and filter on the `NULL` produced by the missing match:

```sql
SELECT u.name
FROM users AS u
LEFT JOIN orders AS o ON o.user_id = u.id
WHERE o.id IS NULL
ORDER BY u.name;
```

A filter on the right table in the `WHERE` clause removes the unmatched rows and turns the `LEFT JOIN` back into an inner join for those rows. To keep users without orders while filtering orders, put the condition in the `ON` clause or use a `CASE` inside an aggregate (see below).

## GROUP BY and aggregates

`GROUP BY` groups rows that share a value and computes each aggregate once per group:

```sql
SELECT user_id, COUNT(*) AS order_count, ROUND(SUM(amount), 2) AS total
FROM orders
GROUP BY user_id
ORDER BY total DESC;
```

`HAVING` filters groups after grouping, while `WHERE` filters rows before grouping:

```sql
SELECT user_id, COUNT(*) AS order_count, ROUND(SUM(amount), 2) AS total
FROM orders
GROUP BY user_id
HAVING COUNT(*) >= 2
ORDER BY total DESC;
```

Aggregate on joined data. Counting `o.id` (instead of `*`) returns `0` for users without orders, because `COUNT(column)` ignores `NULL`:

```sql
SELECT
    u.name,
    COUNT(o.id) AS order_count,
    ROUND(COALESCE(SUM(o.amount), 0), 2) AS total_spent
FROM users AS u
LEFT JOIN orders AS o ON o.user_id = u.id
GROUP BY u.id, u.name
ORDER BY total_spent DESC, u.name ASC;
```

Every non-aggregated column in `SELECT` should appear in `GROUP BY`. Some databases accept omitting a column when grouping by a primary key; listing it keeps the query portable.

## CASE: conditional values

`CASE` returns a value based on conditions:

```sql
SELECT
    name,
    age,
    CASE
        WHEN age < 18 THEN 'minor'
        WHEN age < 30 THEN 'young adult'
        ELSE 'adult'
    END AS age_group
FROM users
ORDER BY age;
```

`CASE` can also run inside an aggregate, which is handy to compute several totals in one pass:

```sql
SELECT
    u.name,
    ROUND(COALESCE(SUM(CASE WHEN o.status = 'paid' THEN o.amount ELSE 0 END), 0), 2) AS paid_total
FROM users AS u
LEFT JOIN orders AS o ON o.user_id = u.id
GROUP BY u.id, u.name
ORDER BY paid_total DESC, u.name ASC;
```

## Subqueries

A subquery is a query inside another query. A scalar subquery returns a single value:

```sql
SELECT id, user_id, amount
FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders)
ORDER BY amount DESC;
```

A subquery with `IN` returns a list of values:

```sql
SELECT name
FROM users
WHERE id IN (
    SELECT user_id FROM orders WHERE status = 'paid'
)
ORDER BY name;
```

A derived table is a subquery used as a table in `FROM`:

```sql
SELECT u.name, stats.order_count, stats.total
FROM users AS u
JOIN (
    SELECT user_id, COUNT(*) AS order_count, ROUND(SUM(amount), 2) AS total
    FROM orders
    GROUP BY user_id
) AS stats ON stats.user_id = u.id
ORDER BY stats.total DESC;
```

Prefer `EXISTS` / `NOT EXISTS` when the subquery may contain `NULL`: `NOT IN` returns no rows at all if the list produced by the subquery contains a `NULL`. See [SQL — Advanced]({{ '/sql/advanced/' | relative_url }}) for `EXISTS` and CTEs.

## Common pitfalls

| Pitfall | Why | Fix |
|---|---|---|
| Using `WHERE` instead of `HAVING` | `WHERE` runs before grouping and cannot use aggregate results | Filter rows in `WHERE`, filter groups in `HAVING` |
| `COUNT(*)` on a `LEFT JOIN` | Unmatched users still have one row full of `NULL`, so they count as `1` | Count a right-table column: `COUNT(o.id)` |
| `= NULL` or `<> NULL` | Comparing with `NULL` returns unknown, not true | Use `IS NULL` / `IS NOT NULL` |
| `NOT IN` with a subquery | One `NULL` in the list makes the whole condition unknown | Use `NOT EXISTS` |
| Joining two "many" tables | Rows multiply and `SUM()` counts the same value several times | Aggregate each table in its own subquery or CTE before joining |

## Exercise

1. Show the customer name, order amount and date for paid orders, newest first.
2. List customers who have never placed an order.
3. Show the orders whose amount is above the average order amount.
4. For each customer, show their total paid amount (`0` when they have no paid order).

<details>
<summary>Show solution</summary>
<div markdown="1">

```sql
-- 1.
SELECT u.name, o.amount, o.created_at
FROM orders AS o
JOIN users AS u ON u.id = o.user_id
WHERE o.status = 'paid'
ORDER BY o.created_at DESC;

-- 2.
SELECT u.name
FROM users AS u
LEFT JOIN orders AS o ON o.user_id = u.id
WHERE o.id IS NULL
ORDER BY u.name;

-- 3.
SELECT id, user_id, amount
FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders)
ORDER BY amount DESC;

-- 4.
SELECT
    u.name,
    ROUND(COALESCE(SUM(CASE WHEN o.status = 'paid' THEN o.amount ELSE 0 END), 0), 2) AS paid_total
FROM users AS u
LEFT JOIN orders AS o ON o.user_id = u.id
GROUP BY u.id, u.name
ORDER BY paid_total DESC, u.name ASC;
```

</div>
</details>

## Related lessons

- [SQL — Beginner]({{ '/sql/beginner/' | relative_url }}) — `SELECT`, `WHERE`, `ORDER BY`, `INSERT`, `UPDATE` and `DELETE`.
- [SQL — Advanced]({{ '/sql/advanced/' | relative_url }}) — CTEs, window functions, set operations, transactions and indexes.
- [SQL Injection]({{ '/exploits/sqli/' | relative_url }}) — how untrusted input changes a query and how prepared statements stop it.
