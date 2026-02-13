Employee Management System
Project Overview

The Employee Management System is a web-based application developed using Spring Boot, Spring MVC, Thymeleaf, Hibernate (JPA), and MySQL. It enables administrators to efficiently manage employee records by performing CRUD operations through a structured web interface. The application follows the traditional MVC pattern and uses form-based data submission instead of JSON APIs.

Features
1. Employee CRUD Operations

The system allows administrators to:

Add new employees

View all employees

Update existing employee details

Delete employee records

2. Web Interface (Thymeleaf)

The application provides a clean and user-friendly interface built with Thymeleaf, including:

Employee List Page – Displays all employees in a structured table format.

Employee Form Page – Used to create or edit employee information.

Employee Details View – Displays detailed information for a selected employee.

3. Database Integration

The system uses MySQL to store employee data. Database operations are handled using Spring Data JPA with Hibernate as the ORM framework to manage persistence and entity mapping.

Technologies Used

Spring Boot – Application setup and configuration

Spring MVC – Handles HTTP requests and MVC architecture

Thymeleaf – Server-side HTML templating engine

Spring Data JPA (Hibernate) – Database interaction and ORM

MySQL – Relational database management system

Maven – Build and dependency management tool

Getting Started
Prerequisites

Ensure the following are installed:

JDK 17 or later

Maven

MySQL Server

Database Setup

Create a MySQL database named:

employee_management


Update the application.properties file with your database credentials:

spring.datasource.url=jdbc:mysql://localhost:3306/employee_management
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

Running the Application

Clone the repository:

git clone https://github.com/your-username/EmployeeManagementSystem.git


Navigate to the project directory:

cd EmployeeManagementSystem


Run the application using Maven:

mvn spring-boot:run


Open your browser and access:

http://localhost:8080/employees/list

Contributing

Fork the repository.

Create a feature branch:

git checkout -b feature-name


Commit your changes:

git commit -m "Add new feature"


Push to your branch:

git push origin feature-name


Submit a pull request.

License

This project is licensed under the MIT License. See the LICENSE file for more details.
