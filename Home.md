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

