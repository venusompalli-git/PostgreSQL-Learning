# PostgreSQL-Learning
My PostgreSQL learning journey with SQL queries, exercises, and practice problems.
SELECT :-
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

DISTINCT :-
Sometimes a table contains a column that has duplicate values, and you may find yourself in a situation where you only want list of unique/distinct values.
The DISTINCT keyword can be used to return only the distinct values in a coumn.
It will work or without parenthesis.

SELECT DISTINCT(coumn) FROM table - Query
SELECT * FROM film;
SELECT DISTINCT release_year,rental_rate FROM film;

SITUATION : See only which type of rating in the movies
SELECT DISTINCT rating FROM film;

COUNT :- The Count function will return the number of input rows that match a specific condition of a query.
SELECT * FROM payment;
SELECT COUNT (DISTINCT (amount)) FROM payment;
"Retrieves the number of distinct values of amount in the payment table"

WHERE :- 
