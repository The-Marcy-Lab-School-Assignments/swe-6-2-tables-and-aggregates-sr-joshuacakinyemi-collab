# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A **data type** is a kind of variable that a **column** accepts; the types range from `TEXT`, `INT`, `BOOLEAN`, etc. It's important to assign the right data type to a column to prevent adding the **wrong** value, causing an error. If you have a table of apartment rooms, and if you store the `Room Key Availability` as TEXT instead of BOOLEAN, you won’t be able to **easily sort** which room is available with text. 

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

A **Seed file** is a `.sql` file containing the **command statements** that allow you to rebuild a database from **scratch**. This allow team to recreate a table without the need to **manually** run SQL commands to set up the local database if they ever make a **mistake**.

---

## Question 5

You have a **table** called `orders` with a `customer_name` column and a `total` column. Write a **SQL query** that shows each customer's `total` spending, but only includes customers who have spent more than `$100` in total.

```sql
-- Among PC games only, show genres with avg rating above 9.0
SELECT customer_name, AVG(total) AS avg_total
FROM orders
GROUP BY customer_name
HAVING AVG(total) > 100;   -- then filter groups: only high-rated genres
---
```
