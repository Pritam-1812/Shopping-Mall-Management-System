# 🛒 Shopping Mall Management System

## 📌 Project Overview
The Shopping Mall Management System is a Java Swing-based desktop application designed to manage shop-level operations within a mall. The system provides a secure login interface for shop users and connects to a database to validate credentials. After successful authentication, users can access the product management interface.

---

## 🔐 Login System (Main Feature)
- Shop users log in using **username and password**
- Credentials are validated using a **database (SQL query)**
- If login is successful → user is redirected to the product dashboard
- If login fails → error message is displayed
- Includes **Show/Hide Password** functionality for better user experience

---

## 🎯 Features
- 🔐 Database-based authentication system
- 👁️ Show/Hide password toggle
- 🔄 Navigation between login and main pages
- 🖥️ Interactive GUI built using Java Swing
- 📦 Product module access after login
- ⚠️ Error handling for invalid credentials

---

## 🛠️ Technologies Used
- Java
- Swing (GUI Framework)
- JDBC (Database Connectivity)
- MySQL (or any relational database)
- Object-Oriented Programming (OOP)

---

## ▶️ How It Works
1. User enters username and password
2. Application connects to database
3. Executes SQL query:
   ```sql
   SELECT * FROM Shops WHERE Username=? AND Password=?
4. If match found → login successful
5. Else → error message shown

## How to Run

1. Clone the repository:

git clone https://github.com/your-username/Shopping-Mall-Management-System.git
cd Shopping-Mall-Management-System
2. Open in IDE:
NetBeans / Eclipse / IntelliJ
3. Configure database:
Create table Shops
Add sample user data

4. Run the project:

Run Shop_login.java

## Note
This project uses basic SQL queries for authentication
Passwords are stored in plain text (can be improved using encryption)
Suitable for academic/demo purposes

## Future Improvements
Add password encryption (bcrypt)
Implement role-based access
Add billing and inventory system
Improve UI/UX design
Prevent SQL injection using Prepared Statements

📄 License
This project is licensed under the MIT License.

📬 Contact

👤 Pritam Borate
📧 pritamborate14@gmail.com