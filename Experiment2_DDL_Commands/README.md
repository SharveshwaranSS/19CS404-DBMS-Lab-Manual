# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Create a table named Invoices with the following constraints:
InvoiceID as INTEGER should be the primary key.
InvoiceDate as DATE.
Amount as REAL should be greater than 0.
DueDate as DATE should be greater than the InvoiceDate.
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```sql
CREATE TABLE Invoices(
InvoiceID INTEGER PRIMARY KEY,
InvoiceDate DATE NOT NULL,
Amount REAL CHECK (Amount>0),
DueDate DATE CHECK (DueDate>InvoiceDate),
OrderID INTEGER,
FOREIGN KEY (OrderID) REFERENCES
Orders(OrderID)
);
```

**Output:**
<img width="1236" height="380" alt="image" src="https://github.com/user-attachments/assets/7b7022b6-809a-4c0c-a847-f4539d626dad" />


**Question 2**
---
In the Student_details table, insert a student record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

RollNo      Name            Gender      Subject      MARKS
----------  ------------    ----------  ----------   ----------
205         Olivia Green    F
207         Liam Smith      M           Mathematics  85
208         Sophia Johnson  F           Science

```sql
insert into Student_details(RollNO,Name,Gender,Subject,MARKS)
values (205,'Olivia Green','F',NULL,NULL),(207,'Liam Smith','M','Mathematic',85),(208,'Sophia Johns','F','Science',NULL)
```

**Output:**

<img width="1230" height="375" alt="image" src="https://github.com/user-attachments/assets/6a6de8e2-5daf-4c44-be81-cba91d4b69c8" />


**Question 3**
---
Insert a student with RollNo 201, Name David Lee, Gender M, Subject Physics, and MARKS 92 into the Student_details table.

```sql
insert into Student_details values(201,"David Lee","M","Physics",92)
```

**Output:**

<img width="1206" height="316" alt="image" src="https://github.com/user-attachments/assets/85b97ea3-a230-4538-aa14-a56c680ea63b" />


**Question 4**
---
Create a new table named products with the following specifications:
product_id as INTEGER and primary key.
product_name as TEXT and not NULL.
list_price as DECIMAL (10, 2) and not NULL.
discount as DECIMAL (10, 2) with a default value of 0 and not NULL.
A CHECK constraint at the table level to ensure:
list_price is greater than or equal to discount
discount is greater than or equal to 0
list_price is greater than or equal to 0

```sql
create table products(
product_id integer primary key,
product_name text not null,
list_price decimal(10,2) not null,
discount decimal(10,20 ) not null default 0,
check(list_price>=discount AND discount>=0 AND list_price>=0)
);
```

**Output:**

<img width="1201" height="353" alt="image" src="https://github.com/user-attachments/assets/c7afa4e5-4ee6-4fda-a703-027aeda4a1a8" />


**Question 5**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

```sql
INSERT INTO Books(ISBN, Title, Author, Publisher, YearPublished)SELECT ISBN, Title, Author, Publisher, YearPublished FROM Out_of_print_books;
```

**Output:**

<img width="1247" height="382" alt="image" src="https://github.com/user-attachments/assets/16637a8c-960c-4a40-bf27-0cb212496983" />


**Question 6**
---
Write an SQL query to add two new columns, designation and net_salary, to the table Companies. The designation column should have a data type of varchar(50), and the net_salary column should have a data type of number.

```sql
ALTER TABLE Companies
ADD COLUMN designation varchar(50);
ALTER TABLE Companies
ADD COLUMN net_salary number;
```

**Output:**

<img width="1242" height="466" alt="image" src="https://github.com/user-attachments/assets/6ecf2f0f-454c-45cf-af8c-4830156406e8" />


**Question 7**
---
Create a table named Departments with the following columns:

DepartmentID as INTEGER
DepartmentName as TEXT

```sql
create table Departments(
DepartmentID INTEGER,
DepartmentName TEXT
);
```

**Output:**
<img width="1227" height="437" alt="image" src="https://github.com/user-attachments/assets/74c875de-14bd-4559-a76e-86ab666f2284" />


**Question 8**
---
Create a table named Department with the following constraints:
DepartmentID as INTEGER should be the primary key.
DepartmentName as TEXT should be unique and not NULL.
Location as TEXT.

```sql
CREATE TABLE Department(
DepartmentID  INTEGER PRIMARY KEY,
DepartmentName TEXT UNIQUE NOT NULL,
Location TEXT
);
 
```

**Output:**

<img width="1237" height="372" alt="image" src="https://github.com/user-attachments/assets/c76ff139-bad6-4a20-acdf-5726dcff5259" />


**Question 9**
---
Write a SQL query to Add a new column Mobilenumber as number in the Student_details table.

Sample table: Student_details

 cid              name             type             notnu  dflt_value  pk
---------------  ---------------  ---------------  -----  ----------  ----------
0                RollNo           int              0                  1
1                Name             VARCHAR(100)     1                  0
2                Gender           TEXT             1                  0
3                Subject          VARCHAR(30)      0                  0
4                MARKS            INT (3)          0                  0

```sql
alter table Student_details 
add column Mobilenumber number

```

**Output:**
<img width="1223" height="440" alt="image" src="https://github.com/user-attachments/assets/b859f164-4558-40df-b84a-6f5c5ae6f820" />


**Question 10**
---
Create a table named Orders with the following constraints:
OrderID as INTEGER should be the primary key.
OrderDate as DATE should be not NULL.
CustomerID as INTEGER should be a foreign key referencing Customers(CustomerID).

```sql
CREATE TABLE Orders(
OrderID INTEGER PRIMARY KEY,
OrderDate DATE NOT NULL,
CustomerID INTEGER,
FOREIGN KEY(CustomerID)REFERENCES Customers(CustomerID)
);
```

**Output:**

<img width="1233" height="376" alt="image" src="https://github.com/user-attachments/assets/4e711c37-e1b8-4df7-9c03-57a2c25387be" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
