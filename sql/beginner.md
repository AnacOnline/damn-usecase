---
layout: default
title: Beginner
parent: SQL
nav_order: 1
permalink: /sql/beginner/
---

# SQL — Beginner

Difficulty: Beginner

## Objective

Read, filter, sort and modify the rows of a table with simple SQL requests. Every request on this page runs in a local database such as SQLite, MySQL, MariaDB or PostgreSQL.

## A small sample table

Create a `users` table and fill it with a few rows:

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
```

`NULL` means "no value known": Farid's city is missing, it is not an empty string.

## SELECT: read rows

`SELECT` asks the database to return rows. `*` means "all columns".

```sql
-- All rows, all columns
SELECT * FROM users;

-- Only the columns you need, in the order you list them
SELECT name, email FROM users;
```

SQL keywords are usually written in uppercase and table or column names in lowercase. SQL does not care about keyword case, but a consistent style makes queries easier to read.

## WHERE: filter rows

`WHERE` keeps only the rows that match a condition. Text values go between single quotes.

```sql
-- One condition
SELECT name, city FROM users WHERE city = 'Paris';

-- Numbers do not need quotes
SELECT name, age FROM users WHERE age >= 30;

-- Not equal: <> or !=
SELECT name, city FROM users WHERE city <> 'Paris';

-- Combine conditions
SELECT name, age FROM users WHERE city = 'Paris' AND age < 30;
SELECT name, city FROM users WHERE city = 'Lyon' OR city = 'Marseille';
```

A row where `city` is `NULL` matches neither `city <> 'Paris'` nor `city = NULL`. Use `IS NULL` and `IS NOT NULL`:

```sql
SELECT name FROM users WHERE city IS NULL;
SELECT name FROM users WHERE city IS NOT NULL;
```

## Useful conditions

| Condition | Matches | Example |
|---|---|---|
| `=` | Exact value | `city = 'Paris'` |
| `<>` | Different value | `city <> 'Lyon'` |
| `>` `<` `>=` `<=` | Number or date comparison | `age >= 18` |
| `AND` / `OR` | Combine conditions | `city = 'Paris' AND age < 30` |
| `LIKE` | Text pattern (`%` = any characters, `_` = one character) | `name LIKE 'A%'` |
| `IN` | Value in a list | `city IN ('Paris', 'Lyon')` |
| `BETWEEN` | Value in a range (inclusive) | `age BETWEEN 18 AND 30` |
| `IS NULL` | Missing value | `city IS NULL` |

Examples:

```sql
SELECT name FROM users WHERE name LIKE 'A%';
SELECT name, city FROM users WHERE city IN ('Paris', 'Lyon');
SELECT name, age FROM users WHERE age BETWEEN 18 AND 30;
SELECT name, city FROM users WHERE city IS NOT NULL ORDER BY name;
```

## ORDER BY and LIMIT: sort and limit

```sql
-- Youngest first (ASC is the default)
SELECT name, age FROM users ORDER BY age ASC;

-- Oldest first
SELECT name, age FROM users ORDER BY age DESC;

-- Sort by city, then by age inside each city
SELECT name, city, age FROM users ORDER BY city ASC, age DESC;

-- Only the first 3 rows of the result
SELECT name, age FROM users ORDER BY age DESC LIMIT 3;
```

## Simple aggregates

Aggregate functions turn many rows into a single number:

```sql
SELECT COUNT(*) AS total_users FROM users;
SELECT AVG(age) AS average_age FROM users;
SELECT MIN(age) AS youngest, MAX(age) AS oldest FROM users;
```

`AS` gives a name (an alias) to a result column. `COUNT(*)` counts rows, while `COUNT(city)` counts only rows where `city` is not `NULL`.

## INSERT, UPDATE, DELETE

```sql
-- Add a row
INSERT INTO users (id, name, email, age, city)
VALUES (7, 'Grace', 'grace@example.com', 26, 'Bordeaux');

-- Change one row (filter by a unique column such as id)
UPDATE users SET city = 'Nantes' WHERE id = 7;

-- Remove one row
DELETE FROM users WHERE id = 7;
```

> **Warning:** `UPDATE` and `DELETE` without `WHERE` apply to every row of the table. Run a `SELECT` with the same `WHERE` clause first, or use a transaction you can roll back.

## Quick reference

| Request | Purpose |
|---|---|
| `SELECT ... FROM ...` | Read rows |
| `WHERE ...` | Keep matching rows |
| `ORDER BY ...` | Sort the result |
| `LIMIT ...` | Return only the first rows |
| `INSERT INTO ... VALUES ...` | Add rows |
| `UPDATE ... SET ... WHERE ...` | Change existing rows |
| `DELETE FROM ... WHERE ...` | Remove rows |

## Exercise

Using the `users` table above:

1. Show the name and age of users older than 25, youngest first.
2. Show the email of users whose name starts with `C`.
3. Count how many users live in Lyon.
4. Add a user `(8, 'Hugo', 'hugo@example.com', 31, 'Lille')`, change his city to `Rouen`, then delete him.

<details>
<summary>Show solution</summary>
<div markdown="1">

```sql
-- 1.
SELECT name, age FROM users WHERE age > 25 ORDER BY age ASC;

-- 2.
SELECT email FROM users WHERE name LIKE 'C%';

-- 3.
SELECT COUNT(*) AS lyon_users FROM users WHERE city = 'Lyon';

-- 4.
INSERT INTO users (id, name, email, age, city)
VALUES (8, 'Hugo', 'hugo@example.com', 31, 'Lille');

UPDATE users SET city = 'Rouen' WHERE id = 8;

DELETE FROM users WHERE id = 8;
```

</div>
</details>

## Related lessons

- [SQL — Intermediate]({{ '/sql/intermediate/' | relative_url }}) — join tables, group rows and write subqueries.
- [SQL — Advanced]({{ '/sql/advanced/' | relative_url }}) — CTEs, window functions, transactions and indexes.
- [SQL Injection]({{ '/exploits/sqli/' | relative_url }}) — why user input must never be concatenated into a query.
