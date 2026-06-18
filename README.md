# Personal Expense Tracker

## Overview
Personal Expense Tracker is a Spring Boot-based application that helps users manage their daily income and expenses efficiently. The application provides REST APIs for tracking financial transactions, categorizing expenses, and maintaining expense records.

## Features

- Add new income and expense records
- View all transactions
- Update existing transactions
- Delete transactions
- Category-wise expense management
- RESTful API implementation
- Input validation and exception handling
- MySQL database integration
- Layered Architecture (Controller, Service, Repository)

## Technologies Used

- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman

## Project Structure

```
src
 ├── controller
 ├── service
 ├── repository
 ├── entity
 ├── dto
 ├── exception
 └── config
```

## API Endpoints

| Method | Endpoint | Description |
|----------|----------|-------------|
| POST | /expenses | Add Expense |
| GET | /expenses | Get All Expenses |
| GET | /expenses/{id} | Get Expense By ID |
| PUT | /expenses/{id} | Update Expense |
| DELETE | /expenses/{id} | Delete Expense |

## Database

MySQL is used as the database.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## How to Run

1. Clone the repository

```bash
git clone https://github.com/DattuRathod/Personal-Expense-Tracker.git
```

2. Open the project in IntelliJ IDEA or Eclipse

3. Configure MySQL database in `application.properties`

4. Run the Spring Boot application

5. Test APIs using Postman

## Future Enhancements

- JWT Authentication
- User Registration and Login
- Expense Analytics Dashboard
- Monthly Reports
- Export Reports to PDF/Excel

## Author

**Dattu Rathod**

Java Full Stack Developer

GitHub: https://github.com/DattuRathod
