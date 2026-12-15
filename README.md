# PostgreSQL-Learning
My PostgreSQL learning journey with SQL queries, exercises, and practice problems.

## SELECT
```sql SELECT film_id FROM film; ```sql
"Retrieves particular column from table"

```sql SELECT title,rating FROM film; ```sql
"Retrieves multiple columns from table"

```sql SELECT * FROM film; ```sql
"Retrieves all columns and rows from table"

```sql SELECT first_name,last_name FROM actor; ```sql
"It Retrieves first_name and last_name columns from actor table"

SITUATION : We want to send out a promotional email to our existing customers

Solution - ```sql SELECT first_name,last_name,email FROM Customer; ```sql

## DISTINCT
1. Sometimes a table contains a column that has duplicate values, and you may find yourself in a situation where you only 2. want list of unique/distinct values.
The DISTINCT keyword can be used to return only the distinct values in a coumn.
3. It will work or without parenthesis.

```sql SELECT DISTINCT(coumn) FROM table ```sql - Query

```sql SELECT * FROM film; ```sql

```sql SELECT DISTINCT release_year,rental_rate FROM film; ```sql

SITUATION : Return only which type of rating in the movies

Solution - ```sql SELECT DISTINCT rating FROM film; ```sql

## COUNT
1. The Count function will return the number of input rows that match a specific condition of a query.

```sql SELECT COUNT (DISTINCT (amount)) FROM payment; ```sql
"Retrieves the number of distinct values of amount in the payment table"

## WHERE
1. The statement allows us to specify conditions on columns for the rows to be returned.
2. The WHERE Clause appears immediately after the FROM clause of the SELECT statement.
3. The conditions are used to filter the rows returned from the SELECT statement.
4. PostgreSQL provides a variety of standard operators to construct the conditions.
### COMPARISON OPERATORS :
- Compare a column value to something
  - Is the Price greater than $3.00?
  - Is the pet's name equal to "Sam"?
| Operator | Description |

| `=` | Equal to |

| `>` | Greater than |

| `<` | Less than |

| `>=` | Greater than or equal to |

| `<=` | Less than or equal to |

| `<>` or `!=` | Not equal to |

### LOGICAL OPERATORS :
- Allows us to combine multiple comparison operatorrs
1. AND
2. OR
3. NOT
  
Syntax - **SELECT column1,column2 FROM table WHERE Conditions**

Q1 - ```sql SELECT * FROM customer WHERE last_name='Ely'; ```sql
"Retrieves the row where the last_name equal to Ely.

Q2 - ```sql SELECT COUNT(title) FROM film WHERE rental_rate > 4 AND replacement_cost >= 19.99 AND rating = 'R'; ```sql
"Retrieves the number of rows where the rental_rate > 4 and AND replacement_cost >= 19.99 AND rating = 'R' of title column from film table

Q3 - ```sql SELECT * FROM film WHERE rating != 'R'; ```sql
"Retrieves the rows where the rating not equal to 'R' from film table

**Challenge Task**
- A customer forgot their wallet at our store! We need to track down their email to inform them.
- What is the email for the customer with the name Nancy Thomas?

Solution - ```sql SELECT email FROM customer WHERE first_name = 'Nancy' AND last_name = 'Thomas'; ```sql

**Challenge Task**
- A customer wants to know what the movie “Outlaw Hanky” is about.
- Could you give them the description for the movie “Outlaw Hanky”?

Solution - ```sql SELECT description FROM film WHERE title = 'Outlaw Hanky'; ```sql

**Challenge Task**
- A customer is late on their movie return, and we’ve mailed them a letter to their address at ‘259 Ipoh Drive’. We should also call them on the phone to let them know.
- Can you get the phone number for the customer who lives at ‘259 Ipoh Drive’?

Solution - ```sql SELECT phone FROM address WHERE address = '259 Ipoh Drive' OR address2 = '259 Ipoh Drive'; ```sql

## ORDER BY
1. Can use ORDER BY to sort based on a column value, in either ascending or descending order.
2. Can also ORDER BY multiple columns and This makes sense when one column has duplicate entries.

Syntax - ```sql SELECT column_1,column_2 FROM table ORDER BY column_1ASC/DESC ```sql

```sql SELECT * FROM customer ORDER BY first_name DESC; ```sql 
"Retrieves the data in the first_name Ascending order from the customer table"

```sql SELECT first_name,last_name FROM customer ORDER BY store_id DESC,first_name ASC; ```sql
"It Retrieves the first_name,last_name column from table customer with order of store_id DESC and first_name ASC"


## LIMIT
1. The LIMIT command allows us to limit the number of rows returned for a query.
2. Useful for not wanting to return every single row in a table, but only view the top few rows to get an idea of the table layout.
3. LIMIT also becomes useful in combination with ORDER BY.
4. LIMIT goes at the very end of a query request and is the last command to be executed.

Q1 - ```sql SELECT * FROM payment WHERE amount != 0 ORDER BY payment_date DESC LIMIT 10; ```sql
"Retrieves the latest 10 payment records where the amount is not zero, sorted by payment date in descending order (newest first)"
Q2 - ```sql SELECT * FROM payment LIMIT 1; ```sql
"Retrieves the first row from the customer table"

**Challenge Task**
- We want to reward our first 10 paying customers.
- What are the customer ids of the first 10 customers who created a payment?

Solution - ```sql SELECT customer_id FROM payment ORDER BY payment_date ASC LIMIT 10; ```sql

**Challenge Task**
- A customer wants to quickly rent a video to watch over their short lunch break.
- What are the titles of the 5 shortest (in length of runtime) movies?

Solution - ```sql SELECT title,length FROM film ORDER BY length ASC LIMIT 5;  ```sql

**Challenge Task**
- If the previous customer can watch any movie that is 50 minutes or less in run time, how many options does she have?

Solution - ```sql SELECT COUNT(title) FROM film WHERE length <= 50; ```sql

## BETWEEN
1. The BETWEEN operator can be used to match a value against a range of values:
   - value BETWEEN low AND high
3. The BETWEEN operator is the same as:
   - value >= low AND value <= high
   - value BETWEEN low AND high
3. You can also combine BETWEEN with the NOT logical operator:
   - value NOT BETWEEN low AND high
4. The NOT BETWEEN operator is the same as:
   - value < low OR value > high
   - value NOT BETWEEN low AND high
5. The BETWEEN operator can also be used with dates. Note that you need to format dates in the ISO 8601 standard format, which is YYYY-MM-DD
   - date BETWEEN '2007-01-01' AND '2007-02-01'
6. When using BETWEEN operator with dates that also include timestamp information, pay careful attention to using BETWEEN versus <=, >= comparison operators, due to the fact that a datetime starts at 0:00.
7. Later on we will study more specific methods for datetime information types.

Q1 - ```sql SELECT * FROM payment WHERE amount BETWEEN 8 and 9; ```sql
"Retrieves all payment records where the amount is between 8 and 9, including both values"

Q2 - ```sql SELECT * FROM payment WHERE payment_date BETWEEN '2007-02-01' AND '2007-02-15'; ```sql
"Retrieves the payment happen the first of the february month from the payment table"

## In
1. In certain cases you want to check for multiple possible value options, for example, if a user’s name shows up IN a list of known names.
2. We can use the IN operator to create a condition that checks to see if a value is included in a list of multiple options.
   - The general syntax is:
   - value IN (option1, option2,...,option_n)

Q1 - ```sql SELECT COUNT(*) FROM payment WHERE amount IN (0.99,1.98,1.99); ```sql
"Counts the total number of payment records where the amount is 0.99, 1.98, or 1.99"

Q2 - ```sql SELECT * FROM customer WHERE first_name IN ('Jared','Jake','Julie'); ```sql
"Retrieves all customer records where the first name is Jared, Jake, or Julie"

## LIKE and ILIKE
