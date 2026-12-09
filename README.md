
# SQL Practice Set: Sales Data

22 SQL questions on a sales dataset, each one a business question you would actually be asked. These came out of a real project, not a textbook.

## What's inside

- `sql_practice_questions.md.txt`: the 22 questions, no answers.
- `sql_practice_answers.md`: the same questions, each with the query and a short note on what it teaches or where people usually slip.

Work through the questions first, then check yourself against the answers.

## The data

The queries are written for SQL Server (T-SQL) and run against a table called `orders` in a database called `SalesDB`, loaded from `orders_cleaned.csv` in this repository.

Import the CSV as a table named `orders`, then run `use [salesDB];` before anything else.

Columns used:

`order_id`, `customer_name`, `region`, `city`, `category`, `sales`, `profit`, `profit_margin`, `year`, `month`, `month_name`

One thing to watch: the CSV header is `profit margin` with a space, while the queries use `profit_margin`. Rename the column after import or those queries will not run.

## How the questions are ordered

They follow the order the queries were learned, so work through them in sequence:

1. SELECT and TOP
2. Filtering with WHERE
3. GROUP BY with aggregates
4. Building and filling a second table
5. INNER JOIN and LEFT JOIN
6. HAVING
7. Subqueries and the derived table

From question 9 you create a `customer` table, and every question after it uses that table.

Two things that will stop you on a second run: `create table customer` fails once the table exists, and the `insert` is not idempotent, so running it again duplicates rows. The answers file shows a safe version of that insert.

## Why these questions

Most practice sets are abstract. These came out of real work on a sales dataset: totals by category, customers above the average, each category's share of total sales, and a derived table for the average category total.

That last one is the hardest and the most useful.

