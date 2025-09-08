## 📚 Library Management System (PostgreSQL)

A Database Management System project for managing a library using PostgreSQL. It includes tables, relationships, and SQL queries for handling books, students, staff, and transactions efficiently.

## 🚀 Features
Create and manage Books, Students, Staff, and Transactions tables
Perform CRUD operations (Insert, Update, Delete, Select)
Issue and return books with due dates
Track fines for late submissions
Query reports like issued books, available books, and student history

## 🛠 Tech Stack

Database: PostgreSQL
Tools: pgAdmin / psql

## ▶️ Usage
After importing, you can run SQL queries such as:
View all books:
SELECT * FROM books;

Issue a book:

INSERT INTO issue_records (student_id, book_id, issue_date, due_date)
VALUES (1, 5, CURRENT_DATE, CURRENT_DATE + INTERVAL '14 days');

Return a book and update fine:

UPDATE issue_records
SET return_date = CURRENT_DATE,
    fine = CASE WHEN CURRENT_DATE > due_date
                THEN (CURRENT_DATE - due_date) * 5
                ELSE 0 END
WHERE record_id = 1;

## 👨‍💻 Author

Developed by Rohit Rao
