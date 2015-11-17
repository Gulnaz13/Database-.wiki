 **Q NO 1: What are the difference between DDL, DML?**

**DDL**

Data Definition Language (DDL) statements are used to define the database structure or schema. Some examples:
 
o	CREATE - to create objects in the database

o	ALTER - alters the structure of the database

o	DROP - delete objects from the database

o	TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed

o	COMMENT - add comments to the data dictionary

o	RENAME - rename an object

**DML**

Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples:
 
o	SELECT - retrieve data from the a database

o	INSERT - insert data into a table

o	UPDATE - updates existing data within a table

o	DELETE - deletes all records from a table, the space for the records remain

o	MERGE - UPSERT operation (insert or update)

o	CALL - call a PL/SQL or Java subprogram

o	EXPLAIN PLAN - explain access path to data

o	LOCK TABLE - control concurrency

**Q NO 2: what are the data types in MYSQL?**

**Data types in mysql are:**

	1 Data Type Overview
	
	2 Numeric Types
     
	3 Date and Time Types 
    
	4 String Types  
   
	5 Extensions for Spatial Data  
   
	6 Data Type Default Values

	7 Data Type Storage Requirements

	8 Choosing the Right Type for a Column

	9 Using Data Types from Other Database Engines

**Q NO 3: What are the CHAR and VARCHAR in MYSQL?**

	CHAR and VARCHAR are almost same but both are different at
 
the stage of storing and retriving the data from the database.

	For both the datatypes we have to pass the length specifier,

 it indicates that how much data that fields can hold.

 For example char(30) and varchar(30) this means fields with these

 datatypes can hold upto 30 characters.

