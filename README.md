# SQL-DATA_DIGGER-project
# SQL PROJECT – CUSTOMER ORDER MANAGEMENT SYSTEM

## 📌 Project Overview

This project is based on a **Customer Order Management System** using SQL and MySQL.

It contains four related tables: Customers, Orders, Products, and Order_Details. The project demonstrates how to store, manage, update, delete, and retrieve data using SQL queries.

## 🗂️ Database Tables

### 1. CUSTOMERS
Stores customer information.

- CUSTOMER_ID (Primary Key)
- NAME
- EMAIL
- ADDRESS

### 2. ORDERS
Stores customer order information.

- ORDER_ID (Primary Key)
- CUSTOMER_ID (Foreign Key)
- ORDER_DATE
- TOTAL_AMOUNT

### 3. PRODUCTS
Stores product information.

- PRODUCT_ID (Primary Key)
- PRODUCT_NAME
- PRICE
- STOCK

### 4. ORDER_DETAILS
Stores detailed information about ordered products.

- ORDER_DETAIL_ID (Primary Key)
- ORDER_ID (Foreign Key)
- PRODUCT_ID (Foreign Key)
- QUANTITY
- SUBTOTAL

## 🔗 Table Relationships

- CUSTOMERS → ORDERS (CUSTOMER_ID)
- ORDERS → ORDER_DETAILS (ORDER_ID)
- PRODUCTS → ORDER_DETAILS (PRODUCT_ID)

Foreign keys are used to establish relationships between the tables and maintain data integrity.

## ⚙️ SQL Operations Performed

- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE
- WHERE
- ORDER BY
- BETWEEN
- GROUP BY
- LIMIT
- MAX()
- MIN()
- AVG()
- SUM()
- COUNT()

## 🎯 Project Objectives

- Create and manage relational database tables.
- Insert sample records into tables.
- Retrieve specific and complete records.
- Update customer addresses and product prices.
- Delete selected records.
- Filter and sort data using SQL conditions.
- Perform calculations using aggregate functions.
- Understand Primary Keys and Foreign Keys.

## 🛠️ Technologies Used

- Database: MySQL
- Language: SQL

## 📚 Learning Outcomes

Through this project, I learned how to create relational databases, establish relationships between multiple tables, perform CRUD operations, and use aggregate functions to analyze data.

---

**Project Type:** SQL Database Practical Project

