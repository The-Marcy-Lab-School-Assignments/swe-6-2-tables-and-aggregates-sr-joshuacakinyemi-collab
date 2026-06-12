# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A **data type** is a kind of variable that a **column** accepts; the types range from `TEXT`, `INT`, `BOOLEAN`, etc. It's important to assign the right data type to a column to the database to perform operations correctly. if you store a price column as `TEXT` instead of `DECIMAL`, running **SUM(price)** will either throw an error or return incorrect results. Assigning the correct type is needed to ensures data integrity.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

**Constraints** are strict **conditions** that all data must meet to be **inserted** into a database. Two examples of constraints are `NOT NULL`: The value cannot be empty, and `UNIQUE`: The value cannot be the same as another row.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

`WHERE` filters rows by a condition **before** grouping. Only rows where the condition is true are returned. `HAVING` filters data **after** it is grouped, it filters which groups appear in the final result based on the **aggregate** result. Both can be used at the same time or used on their own.

Example: 

```sql
-- Among PC games only, show genres with avg rating above 9.0
SELECT genre, AVG(rating) AS avg_rating
FROM games
WHERE platform = 'PC'       -- filter rows first: only PC games
GROUP BY genre
HAVING AVG(rating) > 9.0;   -- then filter groups: only high-rated genres

--
```

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

A **Seed file** is a `.sql` file containing the **SQL** statements that allow you to **recreate** a database schema and populate it with starting data from scratch. This is important to ensures every developer has an **identical** local database without the need to **manually** run SQL commands to set up the local database if they ever add something new to the database. By running the seed file, it gives the whole team a **reliable**, **shared** starting point.


---

## Question 5

You have a **table** called `orders` with a `customer_name` column and a `total` column. Write a **SQL query** that shows each customer's `total` spending, but only includes customers who have spent more than `$100` in total.

```sql
-- Among PC games only, calculate each customer's total spending
SELECT customer_name, SUM(total) AS total_spent
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;   -- then filters out any customer whose total is $100 or under.
---
```
