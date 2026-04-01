# 🚀 User Authentication System

A full-stack **User Authentication System** built using **Spring Boot, Spring Security, JWT, and React**.
This project provides secure user authentication with features like login, registration, email verification, and password reset.

---

## 📌 Tech Stack

### 🔹 Backend

* Spring Boot
* Spring Security
* JWT (JSON Web Token)
* JavaMailSender (Email Service)
* MySQL
* Lambok

### 🔹 Frontend

* React.js
* Vite

---

## ✨ Features

* 🔐 User Registration & Login
* 🔑 JWT-based Authentication
* 🔒 Password Encryption using BCrypt
* 📧 Email Verification System
* 🔁 Forgot Password / Reset Password
* 👤 User Profile API
* 🛡️ Secure APIs using Spring Security & Filters

---

## 📁 Project Structure

```
User Authentication System/
 ┣ authify/        # Backend (Spring Boot)
 ┃ ┣ src/main/java/in/authify/
 ┃ ┃ ┣ config/
 ┃ ┃ ┣ controller/
 ┃ ┃ ┣ entity/
 ┃ ┃ ┣ filter/
 ┃ ┃ ┣ repository/
 ┃ ┃ ┣ service/
 ┃ ┃ ┗ util/
 ┃ ┣ resources/
 ┃ ┗ pom.xml
 ┣ client/         # Frontend (React)
 ┃ ┣ src/
 ┃ ┣ public/
 ┃ ┗ package.json
```

---

## ⚙️ Installation & Setup

### 🔹 Backend Setup

1. Navigate to backend folder:

```
cd authify
```

2. Configure database in `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/auth_db
spring.datasource.username=root
spring.datasource.password=yourpassword
```

3. Run the application:

```
mvn spring-boot:run
```

---

### 🔹 Frontend Setup

1. Navigate to client folder:

```
cd client
```

2. Install dependencies:

```
npm install
```

3. Run frontend:

```
npm run dev
```

---

## 🔌 API Endpoints

| Method | Endpoint              | Description      |
| ------ | --------------------- | ---------------- |
| POST   | /auth/register        | Register user    |
| POST   | /auth/login           | Login user       |
| GET    | /profile              | Get user profile |
| POST   | /auth/forgot-password | Send reset email |
| POST   | /auth/reset-password  | Reset password   |

---

## 🔐 Authentication Flow

1. User registers with email & password
2. Password is encrypted using BCrypt
3. JWT token is generated on login
4. Token is validated using a filter for protected APIs
5. Email verification and password reset handled via mail service

---

## 🧠 Learnings

* Implemented JWT authentication with Spring Security
* Secured REST APIs using filters
* Integrated email service for verification & password reset
* Built full-stack application using React + Spring Boot

---

