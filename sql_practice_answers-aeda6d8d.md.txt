# SQL Practice Questions and Answers: Sales Dashboard

The same 22 questions, each followed by the query exactly as it appears in `queries.sql`, and one short sentence on what it teaches or where people usually slip.

Every query runs on `SalesDB`. The first questions use `orders`, and from question 9 on they also use the `customer` table.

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

### 1. Show the first 5 rows of `orders` so you can see what the data looks like.

```sql
select top 5 * from orders;
```

The first thing anyone does with a new dataset is look at its shape; `TOP 5` returns the first five rows as stored, with no ordering, so it does not mean the five biggest.

### 2. Which 10 customers have the highest sales?

```sql
select top 10 customer_name,city,sales
from orders
order by sales desc;
```

`TOP` only means something here because `ORDER BY ... DESC` sorted the rows first; without `ORDER BY` you get any 10 rows, not the highest.

## 2. Filtering with WHERE

### 3. Same top 10 by sales, but only customers in the South region.

```sql
select top 10 customer_name,city,sales
from orders
where region ='south'
order by sales desc;
```

`WHERE` filters rows before any grouping or sorting, in the order `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `TOP`.

## 3. GROUP BY with aggregate functions

### 4. Total sales per category, highest first.

```sql
select category,sum(sales) as total_sales
from orders
group by category
order by total_sales desc;
```

`GROUP BY` turns every row in the same category into one row, so each column in `SELECT` must either appear in `GROUP BY` or sit inside an aggregate.

### 5. For each category: total sales and the average profit margin.

```sql
select category,
ROUND(sum(sales),0)as total_sales,
ROUND(avg(profit_margin),2)as avg_profit_margin
from orders
group by category
order by total_sales desc;
```

More than one aggregate in the same query is fine, but the average of the margins is not the category's real margin, which is total profit divided by total sales.

### 6. Total profit per region, highest first.

```sql
select region, round(sum(profit),0) as total_profit
from orders
group by region
order by total_profit desc;
```

Same pattern as the last question on a different column: name the result with an alias, then sort by that alias.

### 7. Which 10 customers have the highest total profit?

```sql
select top 10 customer_name, round(sum(profit),0) as total_profit
from orders
group by customer_name
order by total_profit desc;
```

With `GROUP BY`, `TOP` runs last: group, sort, then cut, so the 10 rows come from the per-customer totals and not from the raw rows.

### 8. Total sales per month, in month order.

```sql
select  o.[month],month_name,round(sum(sales),0) as total_sales
from orders o
group by [month],month_name
order by [month] ;
```

Grouping on two columns makes each (month, month name) pair its own group; the brackets around `[month]` are there because `month` is a function name, and sorting by `[month]` orders 1 to 12 rather than by name.

## 4. Building a second table and filling it

### 9. Create a table called `customer` with an id that generates its own values, the customer name, the city and the region.

```sql
create table customer (
cust_id int identity(1,1) primary key,
customer_name varchar(100),
city varchar(50),
region varchar(50));
```

`identity(1,1)` generates the id starting at 1 and stepping by 1, `primary key` blocks duplicates, and running this a second time fails because the table already exists.

### 10. Fill `customer` from `orders`, one row per customer.

```sql
insert into customer( customer_name,city,region)
select customer_name,max(city),max(region)
from orders
group by customer_name;
```

`INSERT ... SELECT` copies rows from one table into another; `max(city)` and `max(region)` are there because `GROUP BY` requires every other column to sit in an aggregate, so a customer with two cities keeps only one.

His own note on that insert, exactly as it appears in the file:

```sql
-- NOTE: running this insert twice duplicates rows. Safe version:
-- insert into customer( customer_name,city,region)
-- select customer_name,max(city),max(region)
-- from orders
-- where customer_name not in (select customer_name from customer)
-- group by customer_name;
```

### 11. Show every row of `orders`, as a quick check on the table.

```sql
select * from orders;
```

A quick check that the table has data; `*` returns every column, while real work is better with the columns you actually need.

## 5. INNER JOIN and LEFT JOIN

### 12. For each order: the customer name and the sales, by joining to `customer`.

```sql
select order_id,o.customer_name , sales
from orders o join customer c
on o.customer_name=c.customer_name;
```

A plain `JOIN` is an `INNER JOIN`: only rows that match in both tables come back, and because the join is on a name rather than an id, a duplicated name would multiply that customer's orders.

### 13. Order count per customer, highest first.

```sql
select o.customer_name , COUNT(o.order_id) as cou_ord
from orders o join customer c
on o.customer_name=c.customer_name
group by o.customer_name
order by cou_ord desc;
```

`COUNT(o.order_id)` counts the orders in each group, and the grouping is on `o.customer_name` from `orders`, not on `c.customer_name`.

### 14. Add a test customer to `customer` who has no orders.

```sql
INSERT INTO customer (customer_name, city, region)
VALUES ('عميل تجريبي', 'القاهرة', 'القاهرة');
```

`INSERT ... VALUES` adds a row you write by hand instead of copying one from another table, so this customer exists in `customer` only; his name and city are written in Arabic, which is why they read right to left inside the block.

### 15. Run the same order-count query again now that the test customer exists. Does it appear, and why not?

```sql
select o.customer_name , COUNT(o.order_id) as cou_ord
from orders o join customer c
on o.customer_name=c.customer_name
group by o.customer_name
order by cou_ord desc;
```

This is the query from question 13 word for word, and that is the point: the test customer is missing because `INNER JOIN` drops rows with no match on the other side.

### 16. Show every customer with their order count, including the ones with zero orders.

```sql
select c.customer_name, COUNT(o.order_id) as cou_ord
from customer c
left join orders o
on o.customer_name = c.customer_name
group by c.customer_name
order by cou_ord asc;
```

`LEFT JOIN` keeps every row from the left table and fills `NULL` where nothing matches; the classic mistake is `COUNT(*)`, which would return 1 for the customer with no orders where `COUNT(o.order_id)` correctly returns 0.

### 17. Average order value per city, for the top 10 cities.

```sql
select  top 10 c.city, ROUND(avg(o.sales),0) as avg_sal
from orders o join customer c
on o.customer_name = c.customer_name
group by c.city
order by avg_sal desc;
```

`AVG` inside `GROUP BY` gives one average per city, `TOP 10` after the sort keeps the 10 highest, and the grouping column comes from the joined table.

## 6. HAVING

### 18. Customers with more than one order.

```sql
select o.customer_name , COUNT(o.order_id) as cou_ord
from orders o join customer c
on o.customer_name=c.customer_name
group by o.customer_name
Having COUNT(o.order_id) >1 ;
```

`HAVING` filters after grouping while `WHERE` filters before it, which is why only `HAVING` can test `COUNT`.

### 19. Customers who bought from more than one category.

```sql
select c.customer_name, count( DISTINCT o.category) as cat
from orders o join customer c
on o.customer_name = c.customer_name
group by c.customer_name
Having count( DISTINCT o.category) >1
order by cat desc;
```

`COUNT(DISTINCT ...)` counts different values only; without `DISTINCT` you would be counting orders, and almost every customer would look like a multi-category buyer.

## 7. Subqueries and the derived table

### 20. Customers whose average order is above the average of all orders.

```sql
select c.customer_name,avg(sales) as avg_ord
from orders o join customer c
on o.customer_name = c.customer_name
group by c.customer_name
Having avg(sales)>(select avg(sales) from orders);
```

The subquery returns a single number, the average of all orders, and each customer's average is compared against it; it is not tied to the outer query, so it is calculated once.

### 21. Each category's share of total sales.

```sql
select category,sum(sales) as tot_sales,
sum(sales) *100.0/ (select sum(sales)  from orders)as prc
from orders
group by category
order by tot_sales desc;
```

The subquery in `SELECT` totals the whole table once and every row divides by it; multiplying by `100.0` rather than `100` keeps the result decimal instead of integer.

### 22. Categories whose total sales are above the average category total.

```sql
select category,sum(sales) as sum_sales
from orders
group by category
Having sum(sales)>(select avg(tot) from (select sum(sales) as tot from orders group by category)
t)
order by sum_sales desc;
```

Comparing against the average category total means putting that total in a table inside `FROM`, which is a derived table, and the alias `t` is not optional because SQL Server rejects a derived table without a name.

---

<sub>Queries copied exactly from `queries.sql` in the Sales Dashboard project (Power BI + SQL).</sub>
