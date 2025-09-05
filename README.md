# 📚 Library Management System (SQL Project)

## 📖 Project Overview  
![Library System](images/library.webp)

**Project Title**: Library Management System  
**Database**: `library_db`  

This project implements a **Library Management System** using SQL. It covers **database design, CRUD operations, CTAS (Create Table As Select), and advanced SQL queries**. The goal is to simulate real-world library operations such as book issuance, returns, member tracking, and reporting, while showcasing strong SQL database management and analysis skills.  

---

## 🎯 Objectives  
1. **Database Setup** – Design and populate a relational database with entities like branches, employees, members, books, issued status, and return status.  
2. **CRUD Operations** – Perform Create, Read, Update, and Delete operations across different tables.  
3. **CTAS (Create Table As Select)** – Build new tables from existing queries for summarization and analysis.  
4. **Advanced SQL Queries** – Analyze library data through complex queries to extract insights.  

---

## 🏗️ Project Structure  

### 1️⃣ Database Setup  
- Database: `library_db`  
- Tables:  
  - **branch** – branch details and managers  
  - **employees** – staff details and assignments  
  - **members** – registered library members  
  - **books** – book inventory with categories, status, and publishers  
  - **issued_status** – records of issued books  
  - **return_status** – records of returned books  

  ![Library ER Diagram](images/library_erd.png)  


```sql
CREATE DATABASE library_db;
-- Full SQL scripts included in project
```

---

### 2️⃣ CRUD Operations  
Examples include:  
- Insert new book records  
- Update member information  
- Delete issued status entries  
- Retrieve books issued by a specific employee  
- Identify members who issued more than one book  

---

### 3️⃣ CTAS (Create Table As Select)  
- Generate **summary tables** like:  
  - `book_issued_cnt` → tracks how many times each book was issued  
  - `expensive_books` → lists books above a price threshold  
  - `active_members` → identifies members active within last 2 months  

---

### 4️⃣ Data Analysis & Reports  
Advanced queries and insights:  
- **Category reports** – rental income by book category  
- **Member trends** – new registrations within 180 days  
- **Overdue reports** – identify overdue books and fines  
- **Branch performance** – issued books, returned books, and revenue  

---

## ⚡ Advanced SQL Features  
- **Stored Procedures** for issuing and returning books  
- **Automated book status updates** when returned  
- **Branch performance reports** with revenue analysis  
- **High-risk member detection** (frequent damaged books)  
- **Employee performance tracking** based on processed issues  

---

## 📊 Reports Generated  
- **Database Schema** – table design and entity relationships  
- **Data Insights** – reading trends, popular categories, and revenue  
- **Summary Reports** – overdue books, high-demand books, branch-level summaries  

---

## ✅ Conclusion  
The **Library Management System** demonstrates practical SQL applications in database creation, data manipulation, and analytical reporting. It provides a **robust foundation in database management** for real-world systems such as educational institutions, public libraries, or enterprise resource centers.  

---

🚀 This project highlights **end-to-end SQL expertise** – from schema design to complex reporting.  
