### COUNT
Counts how many **rows** are in a particular column

### SUM
Adds all the **values** in a particular column

### MIN and MAX
Returns the **lowest** and **highest** values in a column

### AVERAGE
Calculates the **average of all the values** in a particular column

These functions operate down columns NOT across rows.


***


### NULLs
NULLs are a datatype that specifies where no data exists in SQL. They are often ignored in our aggregation functions.

It's different from a zero or space. Nulls could exist because of poorly logged data or based on the data design itself.

There are two common ways in which you are likely to encounter NULLs:

1. NULLs frequently occur when performing a LEFT or RIGHT JOIN.

2. NULLs can also occur from simply missing data in our database.

When identifying **NULLs** in a **WHERE** clause, we write **IS NULL** or **IS NOT NULL**. We don't use =, because NULL isn't considered a value in SQL. Rather, it is a property of the data.

### Example:

```
SELECT *
FROM accounts
WHERE primary_pos IS NULL
```

***

### COUNT
COUNT the Number of Rows in a Table. Find all the rows in the accounts table.

```
SELECT COUNT(*)
FROM accounts;
```

But we could have just as easily chosen a column to drop into the aggregation function:

```
SELECT COUNT(accounts.id) AS "Account ID"
FROM accounts;
```

Notice that COUNT does not consider rows that have NULL values. Therefore, this can be useful for quickly identifying which rows have missing data.

You can find the number of rows that have NULL.

### Example

```
SELECT *
FROM accounts
WHERE primary_pos IS NULL
```

***


### SUM
Unlike **COUNT**, you can only use **SUM** on numeric columns. However, **SUM** will ignore NULL values. 

_NOTE: you cannot use SUM(*) like you can with COUNT(*)
NOTE: SUM will treat NULLs as 0_

### Example

```
SELECT SUM(standard_qty) AS standard,
       SUM(gloss_qty) AS gloss,
       SUM(poster_qty) AS poster
FROM orders
```

The result will be 1 row with 3 columns with the SUM of each specified column.


