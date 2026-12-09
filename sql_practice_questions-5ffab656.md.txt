# SQL Practice Questions: Sales Dashboard

22 questions built from the queries in `queries.sql` of the Sales Dashboard project. Each question matches exactly one query, and the order follows the way the queries were learned: from a simple `SELECT` up to subqueries and the derived table.

This file holds the questions only. The answers are in `sql_practice_answers.md`.

## Before you start

- The data is the table `orders` in the database `SalesDB`, loaded from `orders_cleaned.csv`. Keep that CSV in this repository so anyone can run the queries.
- `queries.sql` opens with `use [salesDB];`, which switches to that database. Run it once before you start.
- The queries are written for SQL Server (T-SQL), which is why they use `TOP`, `identity` and square brackets.
- From question 9 you create a `customer` table, and every question after it uses that table, so work through the list in order.
- Columns you need: `order_id`, `customer_name`, `region`, `city`, `category`, `sales`, `profit`, `profit_margin`, `year`, `month`, `month_name`.
- The CSV column is named `profit margin`, with a space, while the queries use `profit_margin`. Check the column name after you import.
- The `create table` statement in question 9 fails if you run the file a second time, because the table already exists.
- Questions 13 and 15 use the same order-count query on purpose: 15 runs it again after a test customer is added, to show what the inner join hides.

---

## 1. Start here: SELECT and TOP

**1.** Show the first 5 rows of `orders` so you can see what the data looks like.

**2.** Which 10 customers have the highest sales?

## 2. Filtering with WHERE

**3.** Same top 10 by sales, but only customers in the South region.

## 3. GROUP BY with aggregate functions

**4.** Total sales per category, highest first.

**5.** For each category: total sales and the average profit margin.

**6.** Total profit per region, highest first.

**7.** Which 10 customers have the highest total profit?

**8.** Total sales per month, in month order.

## 4. Building a second table and filling it

**9.** Create a table called `customer` with an id that generates its own values, the customer name, the city and the region.

**10.** Fill `customer` from `orders`, one row per customer.

**11.** Show every row of `orders`, as a quick check on the table.

## 5. INNER JOIN and LEFT JOIN

**12.** For each order: the customer name and the sales, by joining to `customer`.

**13.** Order count per customer, highest first.

**14.** Add a test customer to `customer` who has no orders.

**15.** Run the same order-count query again now that the test customer exists. Does it appear, and why not?

**16.** Show every customer with their order count, including the ones with zero orders.

**17.** Average order value per city, for the top 10 cities.

## 6. HAVING

**18.** Customers with more than one order.

**19.** Customers who bought from more than one category.

## 7. Subqueries and the derived table

**20.** Customers whose average order is above the average of all orders.

**21.** Each category's share of total sales.

**22.** Categories whose total sales are above the average category total.

---

<sub>Questions follow `queries.sql` from the Sales Dashboard project (Power BI + SQL).</sub>
