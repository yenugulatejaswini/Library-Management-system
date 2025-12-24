# 📚 Library Management System (SQL Project)

## 📌 Project Overview
The **Library Management System** is a SQL-based project designed to manage library operations efficiently.  
Traditional libraries often use manual registers or Excel sheets, which can lead to errors, delays, and difficulty in tracking books, borrowers, due dates, and fines.

This project automates library data management using **MySQL**, making operations faster, accurate, and reliable.

---

## 🎯 Objectives of the Project
- Store complete book and borrower details in a centralized database
- Track whether a book is **available or issued**
- Help students quickly search and find books
- Monitor **due dates and overdue books**
- Reduce manual work and avoid data entry errors
- Improve overall library efficiency

---

## 🧩 Database Tables Used
- `tbl_books`
- `tbl_authors`
- `tbl_publisher`
- `tbl_book_copies`
- `tbl_book_loans`
- `tbl_borrower`
- `tbl_library_branch`

These tables are connected using **primary keys and foreign keys** to maintain data integrity.

---

## 🗂 ER Diagram
The ER diagram represents the relationship between:
- Books and Authors  
- Books and Library Branches  
- Borrowers and Book Loans  

It helps visualize how data flows within the library system.

---

## 🔍 Key Analysis Questions
Some important business questions answered using SQL queries:

1. Which books are currently available and not issued?
2. Which borrowers have never borrowed any books?
3. Which books have the highest number of copies?
4. How many books are overdue based on today’s date?
5. Which authors have the maximum number of books?
6. How many books are loaned from each library branch?
7. Which borrowers have checked out more than 5 books?

---

## 🧪 SQL Concepts Used
- `SELECT`, `WHERE`, `GROUP BY`, `HAVING`
- `JOIN` (INNER JOIN)
- Aggregate functions (`COUNT`, `SUM`)
- Subqueries
- Date filtering
- Foreign key relationships

---

## 📊 Business Insights & Recommendations
- Popular books should have **more copies** to reduce waiting time
- Frequent late borrowers should be monitored to reduce overdue issues
- Some borrowers never use the library — awareness programs can help
- Books by popular authors should be evenly distributed across branches
- Loan data should be reviewed regularly for better planning

---

## ✅ Conclusion
- The system clearly tracks book availability and location
- Helps monitor issued books, borrowers, and due dates
- Identifies inactive and frequent borrowers
- Provides insights into popular books and authors
- Reduces manual effort and improves decision-making

Overall, this project demonstrates how **SQL can solve real-world problems** effectively.

---

## ⚙️ Tools & Technologies
- MySQL
- MySQL Workbench

---

## 🚧 Challenges Faced
- Writing correct **SQL JOINs** between multiple tables
- Understanding relationships between books, authors, and borrowers
- Query optimization for accurate results

These challenges helped strengthen my SQL skills and database understanding.

---

## 👩‍💻 Author
**Tejaswini Yenugula**  
🎓 B.Tech (ECE), 2025  
🔗 [LinkedIn](https://www.linkedin.com/in/tejaswini-yenugula-29569a276)  
🐙 [GitHub](https://github.com/yenugulatejaswini)

---

## ⭐ If you like this project
Give it a ⭐ on GitHub to support my learning journey!
