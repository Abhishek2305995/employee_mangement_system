# Employee Management System

A full-stack Employee Management System built using Java, Spring Boot, Spring MVC, MySQL, and Bootstrap.  
This project allows organizations to manage employee records efficiently with complete CRUD operations, REST APIs, authentication, and responsive UI.

---

# Features

## Employee Management
- Add new employees
- Update employee details
- Delete employees
- View employee list
- Search employees

## Department Management
- Assign employees to departments
- Manage department information

## Authentication & Authorization
- Secure login system
- Role-based access control
- JWT Authentication (Optional)

## REST APIs
- Create RESTful endpoints
- API-based communication
- JSON request/response handling

## Responsive UI
- Bootstrap-based responsive frontend
- Dynamic UI using JavaScript

## Database Management
- MySQL integration
- CRUD operations
- Relational database design

## Testing
- Unit testing using JUnit
- Mock testing using Mockito

---

# Tech Stack

## Backend
- Java
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- REST API
- Maven

## Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap
- Thymeleaf / JSP

## Database
- MySQL
- JDBC

## Testing
- JUnit
- Mockito

---

# Project Architecture

```text
Controller Layer
↓
Service Layer
↓
Repository Layer
↓
Database
```

---

# Project Structure

```text
src/main/java
│
├── controller
│   └── EmployeeController.java
│
├── service
│   └── EmployeeService.java
│
├── repository
│   └── EmployeeRepository.java
│
├── entity
│   └── Employee.java
│
├── dto
│
├── config
│
└── exception
```

---

# Database Schema

## Employee Table

| Column Name | Data Type |
|-------------|-----------|
| id | int |
| name | varchar |
| email | varchar |
| salary | double |
| department | varchar |

---

# REST API Endpoints

## Create Employee
```http
POST /employees
```

## Get All Employees
```http
GET /employees
```

## Get Employee By ID
```http
GET /employees/{id}
```

## Update Employee
```http
PUT /employees/{id}
```

## Delete Employee
```http
DELETE /employees/{id}
```

---

# Installation & Setup

## Prerequisites
- Java 17+
- Maven
- MySQL
- IDE (IntelliJ IDEA / Eclipse / VS Code)

---

## Clone Repository

```bash
git clone https://github.com/your-username/employee-management-system.git
```

---

## Configure Database

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ems
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## Build Project

```bash
mvn clean install
```

---

## Run Application

```bash
mvn spring-boot:run
```

Application will start on:

```text
http://localhost:8080
```

---

# Screenshots

## Dashboard
- Employee statistics
- Department overview

## Employee List
- View all employees
- Search and filter functionality

## Add Employee Form
- Add employee details
- Validation support

---

# Testing

Run unit tests using:

```bash
mvn test
```

---

# Future Enhancements

- JWT Authentication
- Spring Security
- Swagger API Documentation
- Docker Deployment
- Email Notifications
- Pagination & Sorting
- Advanced Search Filters
- CI/CD Integration

---

# Learning Outcomes

This project demonstrates:

- Java OOP Concepts
- Spring Boot Development
- MVC Architecture
- REST API Development
- CRUD Operations
- Database Integration
- Frontend Integration
- Layered Architecture
- Unit Testing

---

# Contribution

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

---

# License

This project is licensed under the MIT License.

---

# Author

Developed by Abhishek.

```
