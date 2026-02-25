# Delivery Ops SQL Database

A complete relational database implementation for a digital marketplace order management system.  
This project models customers, sellers, products, orders, payments, fulfillment, and order history using structured SQL with realistic seed data and analytical queries.

---

## 📌 Features

- Fully normalized relational schema (3NF)
- Referential integrity with foreign keys and constraints
- Realistic sample data for testing and demonstration
- Operational and analytical queries
- Supports:
  - Customers and sellers
  - Product catalog and categories
  - Orders with multiple items
  - Payment attempts and approvals
  - Fulfillment tracking
  - Order status history

---

## 🧱 Database Structure

Main entities included:

- `customers`
- `sellers`
- `categories`
- `products`
- `orders`
- `order_items`
- `payments`
- `fulfillments`
- `order_status_history`

Each table uses:
- Primary keys
- Foreign key relationships
- NOT NULL and UNIQUE constraints where appropriate


---

## ⚙️ Requirements

- PostgreSQL 14+ or MySQL 8+
- SQL client (DBeaver, pgAdmin, MySQL Workbench, etc.)

---

## ▶️ How to Run

1. Create a new database:
   ```sql
   CREATE DATABASE delivery_ops;
   schema.sql
   seed.sql
   queries.sql
