# Student & Faculty Database Management System Using MySQL

A Python and MySQL based College Management System that allows users to manage student and faculty records through a menu-driven interface. The project demonstrates database connectivity, CRUD operations, and real-world data management using MySQL.

## Features

### Student Management

* Add Student
* View Students
* Search Student by ID
* Update Student Marks
* Delete Student

### Faculty Management

* Add Faculty
* View Faculty
* Delete Faculty

### Database Features

* MySQL Database Integration
* SQL CRUD Operations
* Persistent Data Storage
* Menu-Driven Interface

## Technologies Used

* Python 3
* MySQL
* mysql-connector-python

## Database Tables

### Students Table

| Column     | Type    |
| ---------- | ------- |
| student_id | INT     |
| name       | VARCHAR |
| age        | INT     |
| course     | VARCHAR |
| marks      | FLOAT   |

### Faculty Table

| Column        | Type    |
| ------------- | ------- |
| faculty_id    | INT     |
| faculty_name  | VARCHAR |
| subject       | VARCHAR |
| mobile_number | VARCHAR |
| salary        | FLOAT   |

## Project Structure

Student-Faculty-DB-Using-MySQL/

├── std_db.py

├── README.md

├── LICENSE

└── .gitignore

## Installation

1. Clone the repository

```bash
git clone https://github.com/Anish-Mangu09/Student-Faculty-DB-Using-MySQL
```

2. Install MySQL Connector

```bash
pip install mysql-connector-python
```

3. Create Database

```sql
CREATE DATABASE college_db;
```

4. Create Students Table

```sql
CREATE TABLE students(
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    age INT,
    course VARCHAR(100),
    marks FLOAT
);
```

5. Create Faculty Table

```sql
CREATE TABLE faculty(
    faculty_id INT PRIMARY KEY AUTO_INCREMENT,
    faculty_name VARCHAR(100),
    subject VARCHAR(100),
    mobile_number VARCHAR(20),
    salary FLOAT
);
```

6. Update MySQL credentials inside the Python file.

7. Run the project

```bash
python std_db.py
```

## Menu Options

```text
===== COLLEGE MANAGEMENT SYSTEM =====

1. Add Student
2. View Students
3. Search Student
4. Update Student Marks
5. Delete Student
6. Add Faculty
7. View Faculty
8. Delete Faculty
9. Exit
```

## Learning Outcomes

Through this project, I learned:

* Python Database Connectivity
* MySQL CRUD Operations
* SQL Queries
* Menu-Driven Application Development
* Database Management Concepts
* Problem Solving with Python

## Future Improvements

* Object-Oriented Design
* Faculty Search and Update
* Student Grade Calculation
* Exception Handling
* Data Validation
* GUI using Tkinter
* Flask + MySQL Web Application

## Author

Anish Mangu

Aspiring Python Developer | AI & ML Enthusiast
