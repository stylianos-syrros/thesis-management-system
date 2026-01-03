# Thesis Management System

A full-stack **Spring Boot web application** for managing university thesis assignments.  
The system supports **role-based authentication**, **subject application workflows**, **strategy-based thesis assignment**, and **student evaluation**, using **Spring Boot, Spring Security, Thymeleaf, and MySQL**.

---

## 🚀 Features

### 👤 Student
- Register & login with secure authentication
- View and edit personal profile
- Browse available thesis subjects
- View subject details
- Apply for thesis subjects
- Track assigned thesis

### 👨‍🏫 Professor
- Secure login with role-based access
- Manage thesis subjects (create, update, delete)
- View student applications per subject
- Assign thesis using different **selection strategies**
- Evaluate students by grading:
  - Implementation
  - Report
  - Presentation
- Automatic calculation of final thesis grade

### 🧠 Strategy-Based Assignment
Professors can assign theses using different strategies:
- Random Choice Strategy
- Best Average Grade Strategy
- Fewest Remaining Courses Strategy
- Threshold-Based Strategy

(Strategy Pattern applied)

---

## 🏗️ Architecture

The application follows a clean **MVC architecture**:

- **Controller layer** – handles HTTP requests
- **Service layer** – business logic
- **DAO / Repository layer** – database access
- **Model layer** – domain entities
- **View layer** – Thymeleaf templates

Security is implemented using **Spring Security** with role-based authorization.

---

## 🛠️ Tech Stack

- Java 17
- Spring Boot 2.7.x
- Spring Security
- Spring Data JPA (Hibernate)
- Thymeleaf
- MySQL
- Maven

---

## Database Setup

Run the SQL script located at:
src/main/resources/DDL/ProjectTexnologies.sql

This will create the database schema and required tables.

---

## 🗄️ Database

The application uses a **MySQL** database.

Main tables:
- `users`
- `students`
- `professors`
- `subjects`
- `applications`
- `thesis`

Passwords are stored using **BCrypt hashing**.

---

## ▶️ How to Run

### Prerequisites
- Java 17
- Maven 3.x
- MySQL

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/stylianos-syrros/thesis-management-system.git
   cd thesis-management-system
   ```

2. Configure database connection in:
   ```
   src/main/resources/application.properties
   ```

3. Create the database:
   ```sql
   Run the SQL script: src/main/resources/DDL/ProjectTexnologies.sql
   ```

4. Run the application:
   ```bash
   mvn clean spring-boot:run
   ```

5. Open in browser:
   ```
   http://localhost:8080
   ```

---

## 🔐 Demo Roles

- **Student**
  - Can apply for available thesis subjects
- **Professor**
  - Can manage subjects, assign theses, and evaluate students

Authorization is strictly enforced based on roles.

---

## 📌 Notes

- The project demonstrates real-world **software engineering practices**
- Emphasis on clean architecture, separation of concerns, and design patterns
- Suitable as a **portfolio project** for Software Engineer / Backend roles

---

## 📄 License

This project is for educational and portfolio purposes.
