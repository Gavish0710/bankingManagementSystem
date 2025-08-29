# ATM Banking Management System

A desktop-based **ATM Simulator** built with **Java Swing** and **MySQL**, designed to handle secure transactions, user onboarding, and real-time balance tracking with a persistent database.

---

## 🚀 Overview

This project simulates a real-world ATM, providing an end-to-end banking experience including account creation, authentication, and transaction handling. Built to practice **UI-DB integration**, **secure login flows**, and **stateful database operations**.

---

## 🔑 Highlights
- **Multi-step onboarding** with auto card & PIN generation  
- **Transaction ledger** with real-time balance updates  
- **Swing UI + JDBC integration** for smooth flows  
- Secure login and session management  

---

## 🔧 Tech Stack
- **Java SE** (Swing UI)  
- **JDBC** for database integration  
- **MySQL** for secure data persistence  
- **mysql-connector** & **jcalendar** for DB connectivity and date handling  
- **VS Code** as the development environment  

---

## 🚀 Core Features
- Automated sign-up with **16-digit card number** & **4-digit PIN** generation  
- Secure login & session flow (card number + PIN)  
- Transaction suite:
  - Deposit  
  - Withdrawal  
  - Fast Cash  
  - PIN Change  
- Real-time balance & mini-statement through transaction ledger  
- Persistent multi-table storage for **users**, **accounts**, and **transactions**

---

## 📦 Setup Instructions

### 1. Prerequisites
- Install **Java JDK 8+**
- Install **MySQL Server**
- Install **VS Code** or **IntelliJ IDEA** (optional)

### 2. Database Setup
- Create a MySQL database (e.g., `banking_db`)
- Import the provided SQL schema (if available)
- Update database credentials in `conn.java`:
```java
String url = "jdbc:mysql://localhost:3306/banking_db";
String username = "root";
String password = "your_password";
```

### 3. Running the Application
- Compile the project:
```bash
javac -d bin src/**/*.java
```
- Run the main application:
```bash
java -cp "bin;bin/mysql-connector-java-8.0.28.jar;bin/jcalendar-tz-1.3.3-4.jar" bankingManagementSystem.App
```

---

## 💡 Learning Outcomes
- Database design & integration with Java  
- Secure authentication flows  
- Real-time state management  
- Professional Swing UI design  

---

## 📈 Next Steps
- Migrate to **Spring Boot REST APIs**  
- Implement **secure PIN hashing**  
- Containerize using **Docker** & set up **CI/CD** for cloud deployment  

---

## 🤝 Contributing
Pull requests are welcome! Feel free to fork the repository and submit improvements.

---

## 📄 License
This project is licensed under the MIT License.

---

### #Java #MySQL #JavaSwing #SoftwareEngineering #LearningByBuilding

🧑‍💻 Author: Gavish Yarashi -- LinkedIn: https://www.linkedin.com/in/gavish-yarashi-891a6b2a3/
