E-commerce Database Schema

This repository contains a well-structured SQL schema for an E-commerce Management System, created using MySQL Workbench as part of my internship task.

🔹 Project Overview

The schema is designed to handle the core operations of an online shopping platform. It demonstrates proper database normalization, use of primary & foreign keys, and includes sample data to test queries.

Key Features

Customer Management – Store customer details like name, email, phone, and address.

Product Catalog – Maintain product information including stock and price.

Order Management – Track customer orders with status and timestamps.

Order Items – Handle multiple products in a single order (many-to-many relationship).

Payments – Record payment details like method, amount, and transaction date.

🔹 Database Schema (Tables)

Customer – Stores customer details.

Product – Stores product information.

Orders – Stores order details (linked to Customer).

Order_Item – Junction table to link Products and Orders.

Payment – Stores payment details linked to Orders.

🔹 Relationships

A Customer can place many Orders (1-to-many).

An Order can have multiple Products via Order_Item (many-to-many).

An Order has one Payment (1-to-1).

🔹 How to Run

Open MySQL Workbench.

Create a database:

CREATE DATABASE ecommerce_db;
USE ecommerce_db;


Run the script ecommerce_db.sql (schema + data).

🔹 Sample Queries

Get all customers:

SELECT * FROM Customer;


Join orders with customer names:

SELECT o.order_id, c.name, o.status
FROM Orders o
JOIN Customer c ON o.customer_id = c.customer_id;


Get full order details with payments:

SELECT o.order_id, c.name, p.name AS product, oi.quantity, pay.amount, pay.method
FROM Orders o
JOIN Customer c ON o.customer_id = c.customer_id
JOIN Order_Item oi ON o.order_id = oi.order_id
JOIN Product p ON oi.product_id = p.product_id
LEFT JOIN Payment pay ON o.order_id = pay.order_id;

🔹 Outcome

✅ A well-structured E-commerce database schema with sample data and queries, demonstrating:

Relational database design

Normalization

Data integrity using constraints
