# README – ALX Book Store Project (MySQL + Python)

This project builds a complete MySQL database named `alx_book_store` using SQL scripts and a Python script.  
Each task focuses on a specific part of setting up and managing the database.

------------------------------------------------------------

## Task 1 – Create the Database Using Python

You write a Python script (`MySQLServer.py`) that connects to the MySQL server and creates the database `alx_book_store`.

Key points:
- Uses the Python MySQL connector to establish a connection.
- Creates the database only if it does not already exist.
- Prints a success message when the database is created.
- Handles errors using a try/except block.
- Ensures that the connection and cursor are properly closed in the finally block.

------------------------------------------------------------

## Task 2 – Create All Database Tables

This task requires an SQL script (`task_2.sql`) that creates all required tables inside the database:

- AUTHORS  
- BOOKS  
- CUSTOMERS  
- ORDERS  
- ORDER_DETAILS  

Each table includes:
- Primary Key definitions  
- Foreign Key relationships  
- Proper field types  
- The statement to select the database before creating tables  

The script uses `IF NOT EXISTS` to avoid errors if tables already exist.

------------------------------------------------------------

## Task 3 – List All Tables in the Database

This SQL script (`task_3.sql`) simply:
- Selects the correct database
- Lists all tables inside the database

It uses only a database selection command followed by a command to show the tables of the selected database.

------------------------------------------------------------

## Task 4 – Print Full Description of the BOOKS Table (Without DESCRIBE/EXPLAIN)

In this task, you create an SQL script (`task_4.sql`) that prints a complete description of the `BOOKS` table.

Since DESCRIBE and EXPLAIN are not allowed, the script uses the `INFORMATION_SCHEMA.COLUMNS` table to retrieve:
- Column names  
- Data types  
- NULL rules  
- Key information  
- Default values  
- Extra attributes

The script begins by selecting the correct database before querying the information schema.

------------------------------------------------------------

## Task 5 – Insert a Single Row into the CUSTOMERS Table

This task requires an SQL script (`task_5.sql`) that inserts exactly one row into the CUSTOMERS table.

You insert:
- customer_id = 1  
- customer_name = "Cole Baidoo"  
- email = "cbaidoo@sandtech.com"  
- address = "123 Happiness Ave."  

The script starts by selecting the correct database, then performs the insert.

------------------------------------------------------------

## Task 6 – Insert Multiple Rows into the CUSTOMERS Table

In this task, the SQL script (`task_6.sql`) inserts three separate rows into the CUSTOMERS table in a single INSERT statement.

Each row contains:
1. customer_id = 2, customer_name = "Blessing Malik", email, address  
2. customer_id = 3, customer_name = "Obed Ehoneah", email, address  
3. customer_id = 4, customer_name = "Nehemial Kamolu", email, address  

The script begins by selecting the database and then inserts all rows using multiple value sets in one statement.

------------------------------------------------------------

## Summary

This project covers the essentials of building and interacting with a MySQL database:

- Creating a database with Python  
- Building relational tables with proper constraints  
- Listing database tables  
- Inspecting table structure without DESCRIBE or EXPLAIN  
- Inserting single and multiple rows  

It provides a strong foundation for more advanced database operations and future application development.
