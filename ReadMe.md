# 📚 Online Bookstore Database Project

### 👨‍💻 Developed by: Md Zulkar Nain

## 🧠 Overview
This project is a **MySQL-based Online Bookstore Database** that manages books, customers, and orders efficiently.  
It demonstrates the use of **relational database design**, **data management**, and **SQL queries** for real-world business logic.


## 🗂️ Database Structure

The database consists of **3 main tables**:

| Table Name | Description |
|-------------|-------------|
| 📘 **Books** | Stores book information (title, author, price, stock) |
| 🧍 **Customers** | Contains customer details (name, email) |
| 🧾 **Orders** | Records orders with customer, book, quantity, and date |

## 🧩 Entity Relationship Diagram (ERD)
''''
    BOOKS ||--o{ ORDERS : contains
    CUSTOMERS ||--o{ ORDERS : places
    BOOKS {
        int book_id PK
        varchar title
        varchar author
        float price
        int stock
    }
    CUSTOMERS {
        int customer_id PK
        varchar name
        varchar email
    }
    ORDERS {
        int order_id PK
        int customer_id FK
        int book_id FK
        int quantity
        date order_date
    }

⚙️ Features

✅ View all books
✅ Add new books
✅ Register new customers
✅ Place new orders
✅ Track all orders with book & customer info

💻 Technologies Used

MySQL – Database

SQL – Query Language

CSV – Sample Data Files

Python (optional) – For connecting database (if used)

🚀 How to Run

🚀 How to Run

Clone the repository - git clone https://github.com/Md-zulkar/Onlinebookstore_SQL_project.git




🏆 Author

Md Zulkar Nain
🎓 B.Tech (CSE-AIML) | 🧠 Passionate about Machine Learning & Databases
📫 Connect on LinkedIn: linkedin.com/in/md-zulkar-nain




































