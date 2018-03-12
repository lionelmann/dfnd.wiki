I think it is an important distinction to say that SQL (Structured Query Language) is a language. Hence, the last word of SQL being language. 

### Entity Relationship Diagrams
An entity relationship diagram (ERD) is a common way to view data in a database. Below is the ERD for the database we will use from Parch & Posey. These diagrams help you visualize the data you are analyzing including:

* The names of the tables.
* The columns in each table.
* The way the tables work together.
* You can think of each of the boxes below as a spreadsheet.


### What to Notice
In the Parch & Posey database there are five tables (essentially 5 spreadsheets):

* web_events
* accounts
* orders
* sales_reps
* region

You can think of each of these tables as an individual spreadsheet. Then the columns in each spreadsheet are listed below the table name. For example, the region table has two columns: id and name. The web_events table has four columns.

The "crow's foot" that connects the tables together shows us how the columns in one table relate to the columns in another table.

## Why Do Data Analysts Use SQL?
There are some major advantages to using traditional relational databases, which we interact with using SQL. The five most apparent are:

* SQL is easy to understand.
* Traditional databases allow us to access data directly.
* Traditional databases allow us to audit and replicate our data.
* SQL is a great tool for analyzing multiple tables at once.
* SQL allows you to analyze more complex questions than dashboard tools like Google Analytics.

## Type of SQL Statements
The key to SQL is understanding **statements**. A few statements include:

* CREATE TABLE is a statement that creates a new table in a database.
* DROP TABLE is a statement that removes a table in a database.
* SELECT allows you to read data and display it. This is called a query.

### Every SQL Query
Every query will have at least a **SELECT** and **FROM** statement. The SELECT statement is where you put the columns for which you would like to show the data. The FROM statement is where you put the tables from which you would like to pull data.

You can SELECT everything from a table using `*` or SELECT specific tables using comma separated values such as 
`SELECT id, account_id, occurred_at FROM orders;`

### LIMIT Clause
The LIMIT statement is useful when you want to see just the first few rows of a table. This can be much faster for loading than if we load the entire dataset.

```
SELECT *
FROM orders
LIMIT 10;
```

or

```
SELECT occurred_at, account_id, channel FROM web_events LIMIT 15;
```

### ORDER BY Clause
The **ORDER BY** statement allows us to order our table by any row.

The ORDER BY statement is always **after** the SELECT and FROM statements, but it is before the LIMIT statement. If we are using the LIMIT statement, it will always appear last.

Remember **DESC** can be added **after** the column in your ORDER BY statement to sort in descending order, as the default is to sort in ascending order.

For example: Write a query to return the 10 earliest orders in the orders table. Include the id, occurred_at, and total_amt_usd.

```
SELECT id, occurred_at, total_amt_usd 
FROM orders 
ORDER BY occurred_at DESC 
LIMIT 10;
```

We can also ORDER BY more than one column at a time. The statement sorts according to columns listed from left first and those listed on the right after that.

Write a query that returns the top 5 rows from orders ordered according to newest to oldest, but with the largest total_amt_usd for each date listed first for each date. 

```
SELECT *
FROM orders
ORDER BY occurred_at DESC, total_amt_usd DESC
LIMIT 5;
```

### WHERE
Using the WHERE statement, we can subset out tables based on conditions that must be met. The WHERE clause goes after FROM but before ORDER BY and LIMIT.

Common symbols used within WHERE statements include:

* > (greater than)

* < (less than)

* >= (greater than or equal to)

* <= (less than or equal to)

* = (equal to)

* != (not equal to)

```
SELECT *
FROM orders
WHERE account_id = 4251
ORDER BY occurred_at
LIMIT 5
```

Pull the first 5 rows and all columns from the orders table that have a dollar amount of gloss_amt_usd greater than or equal to 1000.

```
SELECT *
FROM orders
WHERE gloss_amt_usd >= 1000
LIMIT 5
```

The WHERE statement can also be used with non-numerical data. We can use the `=` and `!=` operators here. You also need to be sure to use single quotes (just be careful if you have quotes in the original text) with the text data.

Commonly when we are using WHERE with non-numeric data fields, we use the LIKE, NOT, or IN operators. 

Filter the accounts table to include the company name, website, and the primary point of contact (primary_poc) for Exxon Mobil in the accounts table.

```
SELECT name, website, primary_poc
FROM accounts
WHERE name = 'Exxon Mobil'
```