---
layout: default
title: SQL
has_children: true
has_toc: false
nav_order: 5
permalink: /sql/
---

# SQL

Learn Structured Query Language step by step, from your first simple requests to advanced analytical queries.

## Lessons

1. [Beginner]({{ '/sql/beginner/' | relative_url }}) — simple requests: `SELECT`, `WHERE`, `ORDER BY`, `INSERT`, `UPDATE` and `DELETE`.
2. [Intermediate]({{ '/sql/intermediate/' | relative_url }}) — joins, `GROUP BY`, aggregates, subqueries and `CASE`.
3. [Advanced]({{ '/sql/advanced/' | relative_url }}) — CTEs, window functions, set operations, transactions and indexes.

## Security note

Building SQL queries by concatenating user input can lead to [SQL Injection]({{ '/exploits/sqli/' | relative_url }}). The Exploits section explains how the attack works and how prepared statements prevent it.
