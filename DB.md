* http://www.agiledata.org/essays/relationalDatabases.html

* https://bytefish.de/blog/first_steps_with_sqlalchemy/

* A database is a relatively lightweight object in MySQL.
A single server can support many databases. In order to query or modify the
content of a particular database a user must **use or connect** to the particular database.

* To clear mysql console use 'CTRL + L'

* SHOW DATABASES; - shows all databases.

* SHOW PROCESSLIST; - shows all processes.

* CREATE DATABASE TWEETS; - creates a new database TWEETS.

* USE 'db_name'- switches to the database.

* CREATE TABLE TWEETS (time int(13), username varchar(20), tweet varchar(140));

* SHOW TABLES; - displays list of all tables.

* DESCRIBE TWEETS; - shows columns of table.

* INSERT INTO TWEETS VALUES (1529120455,"Basawaraj","Python Rocks!!");

* INSERT INTO TWEETS VALUES (1529120456,"Basawaraj","MySQL Rocks!!");

* SELECT * FROM TWEETS;

* UPDATE TWEETS SET username="Basawaraj Savalagi" WHERE username="Basawaraj";

* UPDATE TWEETS SET username="Basawaraj Savalagi" WHERE username="Basawaraj" LIMIT 1;

* DELETE FROM TWEETS WHERE username="Basawaraj" LIMIT 1;

* varchar is case [insensitive](https://stackoverflow.com/questions/6448825/sql-unique-varchar-case-sensitivity-question)

* Before running any delete commands, do a select and see how many rows are returned and make sure those are the rows you want to delete.



