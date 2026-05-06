# EduTrak Classroom Student Management Portal

Portal is a backend class management system developed using **Java** and **Spring Boot**. It provides RESTful APIs for managing academic data such as students and courses, with **MongoDB** used for persistent storage. The application follows a layered architecture and all APIs are tested using **Postman** as the client. This project demonstrates backend development practices, REST API design, and NoSQL database integration.

## Project Overview
EduTrak Classroom Student Management Portal is a Java Spring Boot based web application developed for managing classroom and student-related activities efficiently. The system provides functionalities for handling batch information, student records, and classroom management through REST APIs.

This project demonstrates:
- Backend Web Development using Spring Boot
- REST API Development
- Database Integration using JPA
- Layered Architecture
- CRUD Operations
- Student & Batch Management

---

# Features
- Student Batch Management
- RESTful API Architecture
- Add New Batch Entries
- Retrieve Student/Batch Information
- Layered Project Structure
- Database Connectivity using Spring Data JPA
- Health Check API
- Scalable Backend Design

---

# Technologies Used
- Java
- Spring Boot
- Spring Data JPA
- REST API
- Maven
- Hibernate
- MySQL
- IntelliJ IDEA / VS Code

---

# Project Structure

```
EduTrakPortal/
│
├── Controller/
│   ├── BatchEntryController.java
│   └── HealthCheck.java
│
├── Entity/
│   └── BatchEntry.java
│
├── Repository/
│   └── BatchEntryRepository.java
│
├── Service/
│   └── BatchEntryService.java
│
├── PortalApplication.java
└── README.md
```

---

# Architecture Used

The project follows a layered architecture:

## Controller Layer
Handles HTTP requests and API endpoints.

## Service Layer
Contains business logic and processing.

## Repository Layer
Handles database operations using JPA repositories.

## Entity Layer
Represents database tables and models.

---

# Functionalities

## Student & Batch Management
- Add batch entries
- Store student-related information
- Retrieve records from database
- Manage academic data

---

## REST APIs
The application exposes REST APIs for:
- Creating records
- Fetching records
- Health check monitoring

---

# How to Run the Project

## Step 1: Clone the Repository

```
git clone <repository-url>
```

---

## Step 2: Open Project

Open the project in:
- IntelliJ IDEA
- Eclipse
- VS Code

---

## Step 3: Configure Database

Update database credentials inside:

```
application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/edutrak
spring.datasource.username=root
spring.datasource.password=yourpassword
```

---

## Step 4: Build the Project

```
mvn clean install
```

---

## Step 5: Run the Application

```
mvn spring-boot:run
```

OR run:

```
PortalApplication.java
```

---

# Sample API Endpoints

## Health Check

```
GET /health
```

---

## Batch Entry APIs

```
POST /batch
GET /batch
```

---

# Concepts Used
- Spring Boot Framework
- RESTful Web Services
- Dependency Injection
- Hibernate ORM
- JPA Repository
- MVC Architecture
- Backend Development
- CRUD Operations

---

# Learning Outcomes
Through this project, you can learn:
- Backend application development using Spring Boot
- Building REST APIs
- Database connectivity using JPA
- Layered architecture implementation
- Entity and repository management
- Service-based backend design

---

# Future Enhancements
- Student Authentication System
- Admin Dashboard
- Attendance Management
- Assignment Upload System
- Role-Based Access Control
- JWT Authentication
- Frontend Integration using React/Angular
- Email Notification System

---

# Author
Developed by Diksha Vispute as a Spring Boot backend project for classroom and student management.
