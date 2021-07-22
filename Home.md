## Welcome to the IBM-Dataset-and-SQL-for-Data-Science-in-Python-Coursera wiki!
## Week - 4:

_**Question 1**_
_**Which API do you use to connect to a database from Python?**_
* Census API
* Watson API
* REST API
* **DB API such as ibm_db API**

Correct
Correct. A DB API such as ibm_db will enable you to connect to a database from Python to access and manipulate data.

***

_**Question 2**_
_**In the ibm_db API, what is the commit() method used for?**_
* The commit() method is used to open a database for connection.
* The commit() method is used to close a database connection.
* The commit() method is used to reverse any transactions that fail.
* **The commit() method is used to commit any pending transaction to the database.**

Correct
Correct. The commit() method is used to commit any pending transaction to the database.

***

_**Question 3**_
_**True or false: Resources used by the ibm_db API are released automatically when the program ends. There is no need to specifically close the connection.**_
* **False**
* True
Correct
Feedback: Correct. It is important to use the close() method to close connections and avoid unused connections taking up resources.

***

_**Question 4**_
_**To create a table from Python, you would use...**_
* You cannot create a table from Python.
* An ibm_db.exec_immediate function that includes connection information.
* An ibm_db.exec_immediate function that includes a SQL statement to create the table.
* **An ibm_db.exec_immediate function that includes connection information and a SQL statement to create the table.**

Correct
Correct. To create a table from Python, use the ibm_db.exec_immediate function and include connection information as the first parameter and a SQL statement to create the table as the second parameter.

***

_**Question 5**_
_**Which of the following is a correct example of the connect function?**_
* connect('database name', 'username', 'database type')
* **connect('database name', 'username', 'password')**
* connect('username', 'password')
* connect('database port', 'username', 'password')

Correct
Correct. You must pass the database name, username, and password parameters to connect to the database.

***

# Exercise 1: Create a View
In this exercise, you will create a View and show a selection of data for a given table.

Let's create a view called EMPSALARY to display salary along with some basic sensitive data of employees from the HR database. To create the EMPSALARY view from the EMPLOYEES table, copy the code below and paste it to the textbox of the Run SQL page. Click Run all.
```
CREATE VIEW EMPSALARY AS 
SELECT EMP_ID, F_NAME, L_NAME, B_DATE, SEX, SALARY
FROM EMPLOYEES; 
```

# Exercise 2: Update a View
In this exercise, you will update a View to combine two or more tables in meaningful ways.

It now seems that the EMPSALARY view we created in exercise 1 doesn't contain enough salary information, such as max/min salary and the job title of the employees. Let's update the EMPSALARY view:

combining two tables EMPLOYEES and JOBS so that we can display our desired information from the HR database.
including the columns JOB_TITLE, MIN_SALARY, MAX_SALARY of the JOBS table as well as excluding the SALARY column of the EMPLOYEES table.
Copy the code below and paste it to the textbox of the Run SQL page. Click Run all.

```
CREATE OR REPLACE VIEW EMPSALARY  AS 
SELECT EMP_ID, F_NAME, L_NAME, B_DATE, SEX, JOB_TITLE, MIN_SALARY, MAX_SALARY
FROM EMPLOYEES, JOBS
WHERE EMPLOYEES.JOB_ID = JOBS.JOB_IDENT;
```

# Exercise 3: Drop a View
In this exercise, you will drop a created View.

Let's delete the created EMPSALARY view. Copy the code below and paste it to the textbox of the Run SQL page. Click Run all.
```
DROP VIEW EMPSALARY;
```
