# README – ALX Book Store Project (MySQL + Python)

This project builds a complete MySQL database named `alx_book_store` using Python and SQL scripts.  
Below is a full explanation of each task and instructions on how to run every file.

------------------------------------------------------------
# How to Run Each File

### Run the Python script (Task 1)
This script creates the database:
    python3 MySQLServer.py

### Run SQL scripts (Tasks 2–6)
All SQL scripts should be executed using the MySQL command-line client.

General format:
    mysql -u <your_username> -p <database_name> < file.sql

Examples:

Run Task 2 (create tables):
    mysql -u root -p alx_book_store < task_2.sql

Run Task 3 (list tables):
    mysql -u root -p alx_book_store < task_3.sql

Run Task 4 (describe BOOKS table):
    mysql -u root -p alx_book_store < task_4.sql

Run Task 5 (insert one customer):
    mysql -u root -p alx_book_store < task_5.sql

Run Task 6 (insert multiple customers):
    mysql -u root -p alx_book_store < task_6.sql

------------------------------------------------------------

# Task 1 – Create the Database Using Python

You create a Python script (`MySQLServer.py`) that connects to the MySQL server and creates the database `alx_book_store` if it does not already exist.

The script:
- Connects to the server using mysql.connector
- Creates the database safely using a conditional statement
- Prints a success message
- Handles connection errors using try/except
- Always closes the cursor and connection in a finally block

You run this script using:
    python3 MySQLServer.py

------------------------------------------------------------

# Task 2 – Create All Database Tables

This SQL script (`task_2.sql`) creates all necessary tables:
- AUTHORS
- BOOKS
- CUSTOMERS
- ORDERS
- ORDER_DETAILS

Each table contains:
- Primary keys
- Foreign key constraints
- Appropriate data types

The script begins by selecting the database.

Run it with:
    mysql -u root -p alx_book_store < task_2.sql

------------------------------------------------------------

# Task 3 – List All Tables in the Database

This SQL script (`task_3.sql`) selects the correct database and lists all existing tables.

Run it with:
    mysql -u root -p alx_book_store < task_3.sql

------------------------------------------------------------

# Task 4 – Print Full Description of the BOOKS Table (Without DESCRIBE)

This script (`task_4.sql`) retrieves complete column information from the MySQL metadata table:
- Column names
- Types
- Null rules
- Key types
- Default values
- Extra attributes

It uses INFORMATION_SCHEMA.COLUMNS instead of DESCRIBE or EXPLAIN.

Run it with:
    mysql -u root -p alx_book_store < task_4.sql

------------------------------------------------------------

# Task 5 – Insert a Single Customer

This SQL script (`task_5.sql`) inserts exactly one row into the CUSTOMERS table.

Run it with:
    mysql -u root -p alx_book_store < task_5.sql

------------------------------------------------------------

# Task 6 – Insert Multiple Customers

This SQL script (`task_6.sql`) inserts three new customers into the CUSTOMERS table using one INSERT statement that contains multiple rows.

Run it with:
    mysql -u root -p alx_book_store < task_6.sql

------------------------------------------------------------

# Summary

You now have:
- A Python script that creates a database
- SQL scripts that create tables with proper relationships
- Commands to list and inspect database structure
- Scripts to insert single and multiple rows into tables

This forms a complete introductory database project that demonstrates Python–MySQL interaction and relational database setup.

