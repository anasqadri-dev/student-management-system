# Student Management System

> A full-stack Student Management System built with Spring Boot, Thymeleaf, Spring Data JPA, and MySQL — complete CRUD with proper MVC layered architecture.

## Demo

[▶ Watch Demo on LinkedIn](https://www.linkedin.com/posts/anasqadri-dev_springboot-java-thymeleaf-ugcPost-7476928590820061184-zJh7/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAE8RRcQBtsTyiGac-frD3FMvzvM_sHqzdk8)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend Framework | Spring Boot |
| Web Layer | Spring MVC |
| ORM | Spring Data JPA (Hibernate) |
| View | Thymeleaf |
| Database | MySQL 8 |
| Frontend Styling | Bootstrap 5.3.3 |
| Build Tool | Maven |

---

## Features

- List all students in a responsive table
- Add a new student (first name, last name, email)
- Edit an existing student's details
- Delete a student with a browser confirmation prompt
- Auto schema creation and updates via Hibernate `ddl-auto=update`
- Email uniqueness enforced at the database level via JPA `@Column(unique = true)`
- Clean layered architecture separating controller, service, and repository concerns

---

## Architecture

```
StudentController
       │
       ▼
StudentService (interface)
       │
       ▼
StudentServiceImpl
       │
       ▼
StudentRepository (JpaRepository<Student, Long>)
       │
       ▼
MySQL Database
```

---

## Project Structure

```
student-management-system/
├── src/main/
│   ├── java/dev/anasqadri/student_management_system/
│   │   ├── StudentManagementSystemApplication.java    # Entry point
│   │   ├── controller/
│   │   │   └── StudentController.java                 # MVC routes and model binding
│   │   ├── entity/
│   │   │   └── Student.java                           # JPA entity mapped to students table
│   │   ├── repository/
│   │   │   └── StudentRepository.java                 # JpaRepository — zero boilerplate
│   │   └── service/
│   │       ├── StudentService.java                    # Service interface
│   │       └── impl/
│   │           └── StudentServiceImpl.java            # Business logic implementation
│   └── resources/
│       ├── templates/
│       │   ├── students.html                          # Student list view
│       │   ├── create_student.html                    # Add student form
│       │   └── edit_student.html                      # Edit student form
│       └── application.properties                     # App and datasource config
└── pom.xml
```

---

## Prerequisites

- JDK 17 or higher
- MySQL 8+
- Maven 3.6+

---

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anasqadri-dev/student-management-system.git
cd student-management-system
```

### 2. Create the Database

```sql
CREATE DATABASE student_management_system;
```

The `students` table is created automatically by Hibernate on first run.

### 3. Configure Credentials

Update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_management_system
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```


### 4. Run

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

Open your browser at:

```
http://localhost:8080/students
```

---

## Routes

| Method | URL | Description |
|---|---|---|
| GET | `/students` | List all students |
| GET | `/students/add` | Show add student form |
| POST | `/students` | Save new student |
| GET | `/students/edit/{id}` | Show edit form for a student |
| POST | `/students/{id}` | Update existing student |
| GET | `/students/{id}` | Delete student by ID |

---

## What I Learned

- How Spring Boot autoconfiguration replaces the manual setup that Servlet/JSP required — web.xml, external Tomcat, manual JDBC, all gone
- Why the service layer exists — the controller should not touch the database, the repository should not know about HTTP, and the service sits between them owning the business logic
- How Spring Data JPA replaces raw JDBC — extending `JpaRepository` generates `findAll()`, `save()`, `deleteById()` without a single SQL query written
- How Thymeleaf binds model attributes to HTML cleanly using `th:object`, `th:field`, and `th:each` — much cleaner than JSP scriptlets
- Why constructor injection is preferred over field injection — it makes dependencies explicit, testable, and visible

---

## License

MIT