# Student Management System

A backend application developed using **Java, Spring Boot, Spring Data JPA, Hibernate, and MySQL** to manage student records and their associated course details through RESTful APIs.

## 1. Project Overview

The Student Management System provides functionality to create, retrieve, update, and delete student records. It also allows courses to be associated with students.

The project demonstrates practical implementation of Enterprise Java and backend development concepts.

## 2. Technologies Used

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- IntelliJ IDEA
- Postman / cURL

## 3. Application Workflow

The application follows a layered architecture:

**Client → Controller → Repository → Hibernate/JPA → MySQL Database**

1. The client sends an HTTP request through Postman or cURL.
2. The Controller receives and processes the request.
3. The Repository performs database operations using Spring Data JPA.
4. Hibernate manages object-relational mapping.
5. MySQL stores or retrieves the requested data.
6. The application returns the response in JSON format.

## 4. Main Features

- Add new student records.
- View all registered students.
- Retrieve student details by ID.
- Update existing student information.
- Delete student records.
- Associate courses with students.
- Validate incoming request data.

## 5. REST API Endpoints

| HTTP Method | Endpoint | Function |
|---|---|---|
| POST | `/students` | Add student |
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get student by ID |
| PUT | `/students/{id}` | Update student |
| DELETE | `/students/{id}` | Delete student |
| POST | `/students/{studentId}/courses` | Add course to student |

## 6. Database Configuration

The project uses MySQL for storing student and course information.

Create the database:

```sql
CREATE DATABASE studentdb;
```

Configure the database connection in `application.properties` with your MySQL credentials.

## 7. How to Run the Project

**Prerequisites:** Java JDK 21, MySQL, Maven, and IntelliJ IDEA.

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Student-Management-System.git
```

2. Open the project in IntelliJ IDEA.
3. Configure the MySQL database.
4. Build the application:

```bash
mvn clean install
```

5. Run the application:

```bash
mvn spring-boot:run
```

6. Test the APIs using Postman or cURL.

**Application URL:** `http://localhost:8081`

## 8. Learning Outcomes

Through this project, I gained practical experience in:

- Developing RESTful APIs using Spring Boot.
- Implementing CRUD operations.
- Connecting Java applications with MySQL.
- Understanding Spring Data JPA and Hibernate.
- Managing student-course relationships.
- Validating requests and testing APIs.

## 9. Future Enhancements

- User authentication and authorization.
- Frontend integration.
- Search and filtering functionality.
- Cloud deployment.

## 10. Author

**Name:** Tejasva  
**Course:** B.Tech – Computer Science and Engineering  
**Project:** Enterprise Java Laboratory  
**Academic Year:** 2026–2027

## Conclusion

This project helped me understand the practical implementation of Enterprise Java concepts, REST APIs, database connectivity, and backend application development using Spring Boot.
