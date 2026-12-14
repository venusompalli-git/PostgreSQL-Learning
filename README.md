# PostgreSQL-Learning
My PostgreSQL learning journey with SQL queries, exercises, and practice problems.

**SELECT**
SELECT film_id FROM film;
"Retrieves particular column from table"

SELECT title,rating FROM film;
"Retrieves multiple columns from table"

SELECT * FROM film;
"Retrieves all columns and rows from table"

SELECT first_name,last_name FROM actor;
"It Retrieves first_name and last_name columns from actor table"

SITUATION : We want to send out a promotional email to our existing customers
SELECT first_name,last_name,email FROM Customer;

**DISTINCT**
1. Sometimes a table contains a column that has duplicate values, and you may find yourself in a situation where you only 2. want list of unique/distinct values.
The DISTINCT keyword can be used to return only the distinct values in a coumn.
3. It will work or without parenthesis.

SELECT DISTINCT(coumn) FROM table - Query
SELECT * FROM film;
SELECT DISTINCT release_year,rental_rate FROM film;

SITUATION : Return only which type of rating in the movies
SELECT DISTINCT rating FROM film;

COUNT :- The Count function will return the number of input rows that match a specific condition of a query.
SELECT * FROM payment;
SELECT COUNT (DISTINCT (amount)) FROM payment;
"Retrieves the number of distinct values of amount in the payment table"

**WHERE**
1. The statement allows us to specify conditions on columns for the rows to be returned.
2. The WHERE Clause appears immediately after the FROM clause of the SELECT statement.
3. The conditions are used to filter the rows returned from the SELECT statement.
4. PostgreSQL provides a variety of standard operators to construct the conditions.
COMPARISON OPERATORS :
- Compare a column value to something
  - Is the Price greater than $3.00?
  - Is the pet's name equal to "Sam"?
<img width="950" height="541" alt="image" src="https://github.com/user-attachments/assets/842f192c-d840-4cec-871b-234f1faa73af" />
LOGICAL OPERATORS :
- Allows us to combine multiple comparison operatorrs
  - AND
  - OR
  - NOT
Syntax - **SELECT column1,column2 FROM table WHERE Conditions**
Q1 - SELECT * FROM customer WHERE last_name='Ely';
"Retrieves the row where the last_name equal to Ely.
Q2 - **SELECT COUNT(title) FROM film WHERE rental_rate > 4 AND replacement_cost >= 19.99 AND rating = 'R';**
"Retrieves the number of rows where the rental_rate > 4 and AND replacement_cost >= 19.99 AND rating = 'R' of title column from film table
Q3 - SELECT * FROM film WHERE rating != 'R';
"Retrieves the rows where the rating not equal to 'R' from film table
**SITUATION**
<img width="1419" height="702" alt="image" src="https://github.com/user-attachments/assets/c08af079-b7e2-406c-9499-ddb9b87579c0" />
Query - SELECT email FROM customer WHERE first_name = 'Nancy' AND last_name = 'Thomas';
**SITUATION**
<img width="1411" height="600" alt="image" src="https://github.com/user-attachments/assets/aefb14de-935f-473b-837c-90ad366375cb" />
Query - SELECT description FROM film WHERE title = 'Outlaw Hanky';
**SITUATION**
<img width="1798" height="966" alt="image" src="https://github.com/user-attachments/assets/058966f0-37cf-4f2a-94e9-a60bb70a570d" />
Query - SELECT phone FROM address WHERE address = '259 Ipoh Drive' OR address2 = '259 Ipoh Drive';

**ORDER BY**
1. Can use ORDER BY to sort based on a column value, in either ascending or descending order.
2. Can also ORDER BY multiple columns and This makes sense when one column has duplicate entries.
Syntax - **SELECT column_1,column_2 FROM table ORDER BY column_1ASC/DESC**
