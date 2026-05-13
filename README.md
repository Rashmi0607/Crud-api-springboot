# CRUD API - Spring Boot Project

## Overview

This is a simple CRUD API built using Spring Boot.
The project demonstrates basic REST API operations such as:

* Create User
* Read User
* Update User
* Delete User

The application follows a clean layered architecture using:

* Controller Layer
* Repository Layer
* Entity & Model Classes
* Exception Handling

---

# Tech Stack

* Java
* Spring Boot
* Spring Web
* Spring Data JPA
* Maven
* REST API

---

# Project Structure

```bash
spring-boot-main/
│── pom.xml
│── mvnw
│── mvnw.cmd
│
├── src/
│   ├── main/
│   │   ├── java/com/justcode/spring_boot_demo/
│   │   │
│   │   ├── controllers/
│   │   │   └── UserController.java
│   │   │
│   │   ├── entity/
│   │   │   └── UserEntity.java
│   │   │
│   │   ├── exceptions/
│   │   │   └── ResourceNotFoundException.java
│   │   │
│   │   ├── model/
│   │   │   └── User.java
│   │   │
│   │   ├── repository/
│   │   │   └── UserRepository.java
│   │   │
│   │   └── SpringBootDemoApplication.java
│   │
│   └── resources/
│       └── application.properties
```

---

# Features

* RESTful API Design
* CRUD Operations
* Layered Architecture
* Exception Handling
* Maven Build System

---

# API Endpoints

| Method | Endpoint      | Description     |
| ------ | ------------- | --------------- |
| GET    | `/users`      | Get all users   |
| GET    | `/users/{id}` | Get user by ID  |
| POST   | `/users`      | Create new user |
| PUT    | `/users/{id}` | Update user     |
| DELETE | `/users/{id}` | Delete user     |

---

# Installation & Setup

## Clone Repository

```bash
git clone https://github.com/Rashmi0607/Crud-api-springboot
```

## Navigate to Project

```bash
cd spring-boot-3-course-main
```

## Run Application

### Using Maven Wrapper

```bash
./mvnw spring-boot:run
```

### Windows

```bash
mvnw.cmd spring-boot:run
```

---

# Build Project

```bash
./mvnw clean install
```


