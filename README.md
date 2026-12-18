# PostgreSQL-Learning
My PostgreSQL learning journey with SQL queries, exercises, and practice problems.
## SECTION 1: SQL Statement Fundamentals
## SELECT
`SELECT film_id FROM film;`
"Retrieves particular column from table"

`SELECT title,rating FROM film; `
"Retrieves multiple columns from table"

`SELECT * FROM film;`
"Retrieves all columns and rows from table"

`SELECT first_name,last_name FROM actor;`
"It Retrieves first_name and last_name columns from actor table"

SITUATION : We want to send out a promotional email to our existing customers

Solution - `SELECT first_name,last_name,email FROM Customer;`

## DISTINCT
1. Sometimes a table contains a column that has duplicate values, and you may find yourself in a situation where you only
2. want list of unique/distinct values.
3. The DISTINCT keyword can be used to return only the distinct values in a coumn.
4. It will work or without parenthesis.

`SELECT DISTINCT(coumn) FROM table` - Query

`SELECT * FROM film;`

`SELECT DISTINCT release_year,rental_rate FROM film;`

SITUATION : Return only which type of rating in the movies

Solution - `SELECT DISTINCT rating FROM film;`

## COUNT
1. The Count function will return the number of input rows that match a specific condition of a query.

`SELECT COUNT (DISTINCT (amount)) FROM payment;`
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

Q1 - `SELECT * FROM customer WHERE last_name='Ely';`
"Retrieves the row where the last_name equal to Ely.

Q2 - `SELECT COUNT(title) FROM film WHERE rental_rate > 4 AND replacement_cost >= 19.99 AND rating = 'R';`
"Retrieves the number of rows where the rental_rate > 4 and AND replacement_cost >= 19.99 AND rating = 'R' of title column from film table

Q3 - `SELECT * FROM film WHERE rating != 'R';`
"Retrieves the rows where the rating not equal to 'R' from film table

**Challenge Task**
- A customer forgot their wallet at our store! We need to track down their email to inform them.
- What is the email for the customer with the name Nancy Thomas?

Solution - `SELECT email FROM customer WHERE first_name = 'Nancy' AND last_name = 'Thomas';`

**Challenge Task**
- A customer wants to know what the movie “Outlaw Hanky” is about.
- Could you give them the description for the movie “Outlaw Hanky”?

Solution - `SELECT description FROM film WHERE title = 'Outlaw Hanky';`

**Challenge Task**
- A customer is late on their movie return, and we’ve mailed them a letter to their address at ‘259 Ipoh Drive’. We should also call them on the phone to let them know.
- Can you get the phone number for the customer who lives at ‘259 Ipoh Drive’?

Solution - `SELECT phone FROM address WHERE address = '259 Ipoh Drive' OR address2 = '259 Ipoh Drive';`

## ORDER BY
1. Can use ORDER BY to sort based on a column value, in either ascending or descending order.
2. Can also ORDER BY multiple columns and This makes sense when one column has duplicate entries.

Syntax - `SELECT column_1,column_2 FROM table ORDER BY column_1ASC/DESC`

`SELECT * FROM customer ORDER BY first_name DESC;`
"Retrieves the data in the first_name Ascending order from the customer table"

`SELECT first_name,last_name FROM customer ORDER BY store_id DESC,first_name ASC;`
"It Retrieves the first_name,last_name column from table customer with order of store_id DESC and first_name ASC"


## LIMIT
1. The LIMIT command allows us to limit the number of rows returned for a query.
2. Useful for not wanting to return every single row in a table, but only view the top few rows to get an idea of the table layout.
3. LIMIT also becomes useful in combination with ORDER BY.
4. LIMIT goes at the very end of a query request and is the last command to be executed.

Q1 - `SELECT * FROM payment WHERE amount != 0 ORDER BY payment_date DESC LIMIT 10;`
"Retrieves the latest 10 payment records where the amount is not zero, sorted by payment date in descending order (newest first)"
Q2 - `SELECT * FROM payment LIMIT 1;`
"Retrieves the first row from the customer table"

**Challenge Task**
- We want to reward our first 10 paying customers.
- What are the customer ids of the first 10 customers who created a payment?
  - 

Solution - `SELECT customer_id FROM payment ORDER BY payment_date ASC LIMIT 10;`

**Challenge Task**
- A customer wants to quickly rent a video to watch over their short lunch break.
- What are the titles of the 5 shortest (in length of runtime) movies?

Solution - `SELECT title,length FROM film ORDER BY length ASC LIMIT 5;`

**Challenge Task**
- If the previous customer can watch any movie that is 50 minutes or less in run time, how many options does she have?

Solution - `SELECT COUNT(title) FROM film WHERE length <= 50;`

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

Q1 - `SELECT * FROM payment WHERE amount BETWEEN 8 and 9;`
"Retrieves all payment records where the amount is between 8 and 9, including both values"

Q2 - `SELECT * FROM payment WHERE payment_date BETWEEN '2007-02-01' AND '2007-02-15';`
"Retrieves the payment happen the first of the february month from the payment table"

## In
1. In certain cases you want to check for multiple possible value options, for example, if a user’s name shows up IN a list of known names.
2. We can use the IN operator to create a condition that checks to see if a value is included in a list of multiple options.
   - The general syntax is:
   - value IN (option1, option2,...,option_n)

Q1 - `SELECT COUNT(*) FROM payment WHERE amount IN (0.99,1.98,1.99);`
"Counts the total number of payment records where the amount is 0.99, 1.98, or 1.99"

Q2 - `SELECT * FROM customer WHERE first_name IN ('Jared','Jake','Julie');`
"Retrieves all customer records where the first name is Jared, Jake, or Julie"

## LIKE and ILIKE
1. We've already been able to perform direct comparisons against strings, such as:
   - `WHERE first_name = 'John'`
2. But what if we want to match against a general pattern in a string?
   - All emails ending in `@gmail.com`
   - All names that begin with an `A`
3. The `LIKE` operator allows us to perform pattern matching against string data with the use of wildcard characters:
   - Percent `%`
     -- Matches any sequence of characters
   - Underscore `_`
     -- Matches any single character
   - Examples :
     - All names that begin with an ‘A’
       -- WHERE name LIKE `'A%'`
     - All names that end with an ‘a’
       -- WHERE name LIKE `'%a'`
    - Note: LIKE is case-sensitive. We can use ILIKE for case-insensitive pattern matching
    - Using the underscore (_) allows us to replace just a single character :
       -- Get all Mission Impossible films
       -- WHERE title LIKE 'Mission Impossible _'
4. You can use multiple underscores.
5. Imagine we had version string codes in the format ‘Version#A4’, ‘Version#B7’, etc...
   - WHERE value LIKE `'Version#__'`
6. We can also combine pattern matching operators to create more complex patterns
   - WHERE name LIKE `'_her%'`
     -- Cheryl
     -- Theresa
     -- Sherri
7. https://www.postgresql.org/docs/12/functions-matching.html

Q1 - `SELECT * FROM customer WHERE first_name LIKE 'J%';`
"Retrieves all customers whose first name starts with 'J'"

Q2 - `SELECT * FROM customer WHERE first_name ILIKE 'j%' AND last_name ILIKE 's%';`
"Retrieves all customers whose first name starts with 'J' and last name starts with 'S', regardless of case"

Q3 - `SELECT * FROM customer WHERE first_name LIKE '%her%'`
"Retrieves all customers whose first name contains 'her' anywhere in the name (case-sensitive)"

Q4 - `SELECT * FROM customer WHERE first_name LIKE '%_her';`
"Retrieves all customers whose first name ends with any single character followed by 'her' (case-sensitive)"

Q5 - `SELECT * FROM customer WHERE first_name NOT LIKE '%_her';`
"Retrieves all customers whose first name does not end with any single character followed by 'her' (case-sensitive)"

Q6 - `SELECT * FROM customer WHERE first_name LIKE 'A%' ORDER BY last_name;`
"Retrieves all customers whose first name starts with 'A', sorted by last name in ascending order"

Q7 - `SELECT * FROM customer WHERE first_name LIKE 'A%' AND last_name NOT LIKE 'B%' ORDER BY last_name;`
"Retrieves all customers whose first name starts with 'A' and last name does not start with 'B', sorted by last name in ascending order"

**Challenge Task**
1. How many payment transactions were greater than $5.00?
   - `SELECT COUNT(amount) FROM payment WHERE amount > 5;`

3. How many actors have a first name that starts with the letter P?
   - `SELECT COUNT(*) FROM actor WHERE first_name LIKE 'P%';`

5. How many unique districts are our customers from?
   - `SELECT COUNT(DISTINCT(district)) FROM address;`

6. Retrieve the list of names for those distinct districts from the previous question?
   - `SELECT DISTINCT(district) FROM address;`

7. How many films have a rating of R and a replacement cost between $5 and $15?
   - `SELECT COUNT(rating) FROM film WHERE rating = 'R' AND replacement_cost BETWEEN 5 AND 15;`

8. How many films have the word Truman somewhere in the title?
   - `SELECT COUNT(film) FROM film WHERE title LIKE '%Truman%';`

## SECTION 2: GROUP BY STATEMENTS
1. GROUP BY will allow us to aggregate data and apply functions to better understand how data is distributed per category.
### AGGREGAION FUNCTIONS
1. SQL provides a variety of aggregate functions.
2. The main idea behind an aggregate function is to take multiple inputs and return a single output.
3. https://www.postgresql.org/docs/current/functions-aggregate.html
4. Most Common Aggregate Functions:
   - AVG() - returns average value
   - COUNT() - returns number of values
   - MAX() - returns maximum value
   - MIN() - returns minimum value
   - SUM() - returns the sum of all values
5. Aggregate function calls happen only in the SELECT clause or the HAVING clause.
6. Special Notes
   - AVG() returns a floating point value with many decimal places (e.g. 2.342418...)
     -- You can use ROUND() to specify precision after the decimal.
   - COUNT() simply returns the number of rows, which means by convention we just use COUNT(*).

Q1 - `SELECT MIN(replacement_cost) FROM film;`
"Returns the minimum replacement cost from the film table"

Q2 - `SELECT MAX(replacement_cost) FROM film;`
"Returns the maximum replacement cost from the film table"

Q3 - `SELECT MIN(replacement_cost),MAX(replacement_cost) FROM film;`
"Returns the minimum and maximum replacement costs from the film table"

Q4 - `SELECT AVG(replacement_cost) FROM film;`
"Returns the average replacement cost of all films in the film table"

Q5 - `SELECT ROUND(AVG(replacement_cost),2) FROM film;`
"Returns the average replacement cost of all films, rounded to 2 decimal places"

Q6 - `SELECT SUM(replacement_cost) FROM film;'
"Returns the total replacement cost of all films in the film table"

### GROUP BY-PART ONE
1. GROUP BY is used to group rows that have the same values in a specified column.
2. We need to choose a categorical column to GROUP BY.
3. Categorical columns are non-continuous.
4. Categorical columns can also contain numerical values, such as Class 1, Class 2, and Class 3.
<img width="948" height="499" alt="image" src="https://github.com/user-attachments/assets/a1a05207-948c-4f28-9431-24d5f27ee214" />

syntax - `SELECT category_col, AGG(data_col) FROM table WHERE category_col != A GROUP BY category_col ORDER BY col name LIMIT 5;`
"The GROUP BY Clause must appear right after a FROM or WHERE statement"

5. In the SELECT statement, columns must either have an aggregate function or be in the GROUP BY call.

### GROUP BY-PART TWO
Q1 - `SELECT customer_id FROM payment GROUP BY customer_id;`
"Returns unique customer IDs from the payment table by grouping records based on customer_id"

Q2 - `SELECT customer_id FROM payment GROUP BY customer_id ORDER BY customer_id;`
"Returns unique customer IDs from the payment table, sorted in ascending order by customer_id"

Q3 - `SELECT customer_id,SUM(amount) FROM payment GROUP BY customer_id ORDER BY SUM(amount);`
"Returns each customer ID with their total payment amount, sorted by total amount in ascending order"

Q4 - `SELECT customer_id,COUNT(amount) FROM payment GROUP BY customer_id ORDER BY COUNT(amount);`
"Returns each customer ID with their total number of payments, sorted by payment count in ascending order"

Q5 - `SELECT customer_id,staff_id,SUM(amount) FROM payment GROUP BY customer_id,staff_id ORDER BY customer_id;`
"Returns each customer ID and staff ID with their total payment amount, sorted by customer ID in ascending order"

Q6 - `SELECT DATE(payment_date),SUM(amount) FROM payment GROUP BY DATE(payment_date) ORDER BY DATE(payment_date),SUM(amount);`
"Returns the total payment amount for each date, sorted by payment date in ascending order"

**Challenge Task**
1. We have two staff members, with Staff IDs 1 and 2. We want to give a bonus to the staff member that handled the most payments. (Most in terms of number of payments processed, not total dollar amount).
1. How many payments did each staff member handle and who gets the bonus?
   - `SELECT staff_id,COUNT(amount) FROM payment WHERE staff_id IN (1,2) GROUP BY staff_id; `

2. Corporate HQ is conducting a study on the relationship between replacement cost and a movie MPAA rating (e.g. G, PG, R, etc...).
2. What is the average replacement cost per MPAA rating?
2. Note: You may need to expand the AVG column to view correct results.
   - `SELECT rating,AVG(replacement_cost) FROM film GROUP BY rating;`
  
3. We are running a promotion to reward our top 5 customers with coupons.
3. What are the customer IDs of the top 5 customers by total spend?
   - `SELECT customer_id,SUM(amount) FROM payment GROUP BY customer_id ORDER BY SUM(amount) DESC LIMIT 5;`

### HAVING
1. The HAVING clause allows us to filter after an aggregation has already taken place.
2. HAVING allows us to use the aggregate result as a filter along with a GROUP BY.

Q1 - `SELECT customer_id,SUM(amount) FROM payment GROUP BY customer_id HAVING SUM(amount) > 100;`
"Returns customer IDs whose total payment amount is greater than 100"

Q2 - `SELECT store_id,COUNT(customer_id) FROM customer GROUP BY store_id HAVING COUNT(customer_id) > 300;`
"Returns store IDs with more than 300 customers, along with the total number of customers in each store"

**Challenge Task**
1. We are launching a platinum service for our most loyal customers. We will assign platinum status to customers that have had 40 or more transaction payments.
1. What customer_ids are eligible for platinum status?
   - `SELECT customer_id, COUNT(amount) FROM payment GROUP BY customer_id HAVING COUNT(amount) >= 40;`
  
2. What are the customer IDs of customers who have spent more than $100 in payment transactions with our staff_id member 2?
   - `SELECT customer_id, SUM(amount) FROM payment WHERE staff_id = 2 GROUP BY customer_id, HAVING SUM(amount) > 100;`
  
## ASSESSMENT 1
1. Return the customer IDs of customers who have spent at least $110 with the staff member who has an ID of 2?
   - `SELECT customer_id, SUM(amount) FROM payment WHERE staff_id = 2 GROUP BY customer_id HAVING SUM(amount) > 110;`
  
2. How many films begin with the letter J?
   - `SELECT COUNT(*) FROM film WHERE title LIKE 'J%';`
  
  3. What customer has the highest customer ID number whose name starts with an 'E' and has an address ID lower than 500?
     - `SELECT first_name,last_name FROM customer WHERE first_name LIKE 'E%' AND address_id < 500 ORDER BY customer_id DESC LIMIT 1;`
    





