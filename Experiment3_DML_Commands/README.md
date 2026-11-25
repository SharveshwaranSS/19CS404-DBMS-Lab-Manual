# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Write a SQL statement to Update the hire_date of employees in department 50 to 2024-01-24.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id

```sql
UPDATE EMPLOYEES
SET HIRE_DATE = '2024-01-24'
WHERE DEPARTMENT_ID = 50;
```

**Output:**

<img width="1222" height="361" alt="image" src="https://github.com/user-attachments/assets/7174c96d-290e-4867-875e-9b45abbb59fc" />


**Question 2**
---
Write a SQL statement to Increase quantity of all products by 10% to adjust for surplus stock counted

Products table

---------------
product_id
product_name
category
cost_price
sell_price
reorder_lvl
quantity
supplier_id

```sql
UPDATE Products
SET quantity = quantity * 1.10;
```

**Output:**

<img width="1250" height="697" alt="image" src="https://github.com/user-attachments/assets/434c7bd4-7d62-4db7-a164-0613d833facc" />


**Question 3**
---
Write a SQL statement to Change the category to 'Household' where product name contains 'Detergent' in the products table.

Products Table 

name          type       
----------    ---------- 
product_id     INT PRIMARY KEY        
product_name   VARCHAR(10) 
category       VARCHAR(50) 
cost_price     DECIMAL(10) 
sell_price     DECIMAL(10) 
reorder_lvl    INT        
quantity       INT        
supplier_id    INT   

```sql
update products
set category='Household'
where product_name like '%Detergent%';
```

**Output:**

<img width="1251" height="585" alt="image" src="https://github.com/user-attachments/assets/584ce795-2bb6-43e0-9c98-5c1fe1857c7c" />


**Question 4**
---
Write a SQL statement to Change the supplier name to 'A1 Suppliers' where the supplier ID is 8 in the suppliers table.

Table info

suppliers(supplier_id,supplier_name,contact_person,phone_number,email,address)

```sql
update suppliers
set supplier_name='A1 Suppliers'
where supplier_id like '%8%';
```

**Output:**

<img width="1232" height="507" alt="image" src="https://github.com/user-attachments/assets/da4ff95a-3ad8-4e62-b0c2-145c27718119" />


**Question 5**
---
Write a SQL statement to Increase the selling price by 10% for all products in the 'Bakery' category in the products table.

Products table

---------------
product_id
product_name
category
cost_price
sell_price
reorder_lvl
quantity
supplier_id

```sql
UPDATE Products
SET sell_price = sell_price * 1.10
WHERE category = 'Bakery';
```

**Output:**

<img width="1232" height="566" alt="image" src="https://github.com/user-attachments/assets/5e9df740-71b0-4136-91c2-0da7ab7c610b" />


**Question 6**
---
Write a SQL query to Delete customers from 'customer' table where 'OPENING_AMT' is between 4000 and 6000.

Sample table: Customer

```sql
delete from customer 
where OPENING_AMT BETWEEN 4000 AND 6000;
```

**Output:**

<img width="1237" height="680" alt="image" src="https://github.com/user-attachments/assets/824a24a9-7d43-4ec0-a29f-870958e17e96" />


**Question 7**
---
Write a SQL query to Delete customers from 'customer' table where 'WORKING_AREA' is 'New York'.

Sample table: Customer

```sql
DELETE from  customer 
where WORKING_AREA = 'New York'
```

**Output:**
<img width="1260" height="837" alt="image" src="https://github.com/user-attachments/assets/dd1d753a-2a1e-4ed4-b27c-5925c7c25518" />


**Question 8**
---
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is greater than or equal to 2.



```sql
delete from customer where grade >=2;
```

**Output:**

<img width="751" height="640" alt="image" src="https://github.com/user-attachments/assets/87956bc7-0c93-423c-9b61-603c7c45492d" />


**Question 9**
---
 Write a query to get information of Employees from EmployeeInfo1 table where the Employee is not assigned to any department.

EmpID

EmpFname

EmpLname

Department

Project

Address

DOB

Gender

1

Sanjay

Mehra

HR

P1

Hyderabad(HYD)

01/12/1976

M

2

Ananya

Mishra

Admin

P2

Delhi(DEL)

02/05/1968

F

```sql
select * from EmployeeInfo1 where Department is null;
```

**Output:**
<img width="1232" height="343" alt="image" src="https://github.com/user-attachments/assets/526e37d3-0cf4-4880-9a68-d0ee8b9badbf" />


**Question 10**
---
Write a SQL query to Select all patients whose name starts with A.

Table: Patients

name                  type
--------------------  ----------
patient_id            INT
first_name            VARCHAR(50)
last_name             VARCHAR(50)
date_of_birth         DATE
admission_date        DATE
discharge_date        DATE
doctor_id             INT

```sql
SELECT patient_id, 
       first_name, 
       last_name, 
       date_of_birth, 
       admission_date, 
       discharge_date, 
       doctor_id
FROM Patients
WHERE first_name LIKE 'A%';
```

**Output:**

<img width="1225" height="423" alt="image" src="https://github.com/user-attachments/assets/03516993-5625-4882-a6ed-dbf2cb75f976" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
