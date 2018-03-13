## Database Normalization
When creating a database, it is really important to think about how data will be stored. This is known as normalization. If you are in charge of setting up a new database, it is important to have a thorough understanding of database normalization.

There are essentially three ideas that are aimed at database normalization:

1. Are the tables storing logical groupings of the data?
2. Can I make changes in a single location, rather than in many tables for the same information?
3. Can I access and manipulate data quickly and efficiently?

## JOINS
The whole goal of JOIN statements is to allow us to pull from more than one table at a time. JOINs are useful for allowing us to pull data from multiple tables.

### Parts of a JOIN
In order to write a JOIN, we need a SELECT and FROM clause just like any other query. You will notice, we have introduced two new parts to our regular queries: JOIN and ON. The JOIN introduces the second table from which you would like to pull data, and the ON tells you how you would like to merge the tables in the FROM and JOIN statements together.

Joins are like a second FROM clause. It identifies the table where the data that we want to join lives. Finally, we need to specify the relationship between the two tables. This specifies a logical statement to combine the table in from the join table

```
SELECT orders.*
FROM orders
JOIN accounts
ON orders.account_id = accounts.id;
```

Let's break this down

We are able to pull data from two tables:

1. orders
2 .accounts

Above, we are only pulling data from the **orders** table since in the SELECT statement we **only reference columns from the orders table**.

**The ON statement holds the two columns that get linked across the two tables**.

If we wanted to only pull individual elements from either the orders or accounts table, we can do this by using the **exact same information in the FROM and ON statements**. However, in your SELECT statement, you will need to know how to specify tables and columns in the SELECT statement:

1. The table name is always before the period.
2. The column you want from that table is always after the period.

For example, if we want to pull only the** account name and the dates** in which that account placed an order, but none of the other columns, we can do this with the following query:

```
SELECT accounts.name, orders.occurred_at
FROM orders
JOIN accounts
ON orders.account_id = accounts.id;
```

This query only pulls **two columns**, not all the information in these two tables. 

Alternatively, the below query pulls all the columns from both the accounts and orders table.

```
SELECT *
FROM orders
JOIN accounts
ON orders.account_id = accounts.id;
```

And the first query pulls all the information from only the orders table:

```
SELECT orders.*
FROM orders
JOIN accounts
ON orders.account_id = accounts.id;
```

Joining tables allows you access to each of the tables in the SELECT statement through the table name, and the columns will always follow a `.` after the table name.

Example:
```
Try pulling all the data from the accounts table, and all the data from the orders table.

SELECT orders.*, accounts.*
FROM accounts
JOIN orders
ON accounts.id = orders.account_id;
```

```
Try pulling standard_qty, gloss_qty, and poster_qty from the orders table, and the website and the primary_poc from the accounts table.

SELECT orders.standard_qty, orders.gloss_qty, orders.poster_qty, accounts.website, accounts.primary_poc
FROM accounts
JOIN orders
ON orders.account_id = accounts.id;
```

