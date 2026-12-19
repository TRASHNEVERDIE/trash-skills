---
name: database-basics
description: Design tables and write safe SQL queries with backups and sensible indexes.
---

# Database Basics

Databases store structured data reliably: users, products, orders, scores. Good table
design and parameterised queries prevent most beginner disasters.

## When to use

- Storing app data beyond a single JSON file
- Designing tables for a shop, bot, or game leaderboard
- Writing reports with joins and aggregation
- Backing up and restoring data safely

## Workflow

1. **List entities and relationships.**
   Users have many orders; orders contain many products. Draw it before coding.
2. **Give every table a primary key.**
   Use an auto-increment or UUID id; never rely on names being unique.
3. **Normalise sensibly.**
   Store each fact once; reference other tables with foreign keys.
4. **Choose honest types.**
   Money as integer rupiah or DECIMAL, dates as DATE/TIMESTAMP, flags as BOOLEAN.
5. **Write queries incrementally.**
   Start with SELECT and WHERE, add JOINs one at a time, check row counts.
6. **Always parameterise.**
   Use placeholders from your driver; never build SQL by string concatenation.
7. **Index what you filter.**
   Index foreign keys and frequent WHERE/ORDER BY columns; verify with EXPLAIN.
8. **Use transactions.**
   Multi-step changes like payment plus stock update succeed or fail together.
9. **Back up and test restore.**
   Scheduled dumps stored elsewhere; an untested backup is a hope, not a plan.

## Quality checks

- [ ] Deleting a parent row cannot orphan children unnoticed
- [ ] Queries return correct results on empty and duplicate-heavy data
- [ ] Restore from backup tested on a throwaway database
- [ ] App account has only the permissions it needs

## Pitfalls

- Storing passwords in plain text instead of a strong hash
- Concatenating user input into SQL, enabling injection
- No backup before UPDATE or DELETE without WHERE
- Using floats for money and losing rupiah to rounding
