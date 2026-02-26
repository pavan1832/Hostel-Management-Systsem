# Hostel Management System (C++ & MySQL)

A **console-based Hostel Management System** developed in **C++** using **Object-Oriented Programming (OOPS)** concepts and **MySQL** as the backend database.  
The application allows hostel administrators to manage bed availability and reserve beds for students through a simple menu-driven interface.

---

## 📌 Features

- MySQL database connectivity using **MySQL C API**
- Object-Oriented Design (`Hostel` class)
- Insert hostel details into the database
- Check bed availability in real-time
- Reserve beds for students
- Automatic update of available beds
- Windows-based console interface

---

## 🛠️ Tech Stack

- **Language:** C++
- **Database:** MySQL
- **Database API:** MySQL C Connector
- **Platform:** Windows
- **Concepts Used:** OOPS, File Handling, Database Connectivity

---

## 📂 Project Structure


Hostel-Management-System/
│
├── main.cpp # Application source code
├── README.md # Project documentation


---

## 🗄️ Database Setup

### 1️⃣ Create Database
```sql
CREATE DATABASE mydb;
2️⃣ Create Table
CREATE TABLE hostel (
    Name VARCHAR(50),
    Bed INT,
    Fee INT
);
⚙️ Configuration

Update database credentials in the source code:

const char* HOST = "localhost";
const char* USER = "root";
const char* PW   = "your_password";
const char* DB   = "mydb";

⚠️ Note: Hardcoding passwords is acceptable only for learning or demo purposes.

▶️ How to Compile & Run
Prerequisites

Windows OS

MySQL Server installed and running

MySQL C Connector installed

C++ compiler (MinGW / Visual Studio)

Compile (MinGW example)
g++ main.cpp -o HostelApp.exe -lmysql
Run
HostelApp.exe
🧠 How It Works

Connects to the MySQL database

Inserts hostel details into the database

Displays a menu:

Reserve Bed

Exit

Checks available beds

Updates the database after successful reservation

📸 Sample Output
Welcome To Hostel Management System
***********************************
1. Reserve Bed
2. Exit
Enter Your Choice:
🚀 Future Enhancements

Input validation

Parameterized queries (SQL Injection protection)

Multiple hostels support

Student record management

GUI using Qt

Cross-platform support

Configuration file for credentials

📚 Learning Outcomes

Practical use of OOPS in C++

Real-world database connectivity

SQL query execution from C++

Console application deployment

👤 Author

Lokpavan P

GitHub: https://github.com/pavan1832
