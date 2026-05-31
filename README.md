# Hostel Management System

## Overview

The Hostel Management System is a web-based application developed using Spring Boot, MySQL, HTML, CSS, and JavaScript. It helps automate hostel operations such as student registration, room allocation, hostel management, and record maintenance.

## Features

* Student Registration and Login
* Admin Login and Dashboard
* Room Allocation Management
* Student Details Management
* Hostel Information Management
* Secure Authentication and Authorization
* Database Integration with MySQL
* Responsive User Interface

## Technologies Used

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL
* HTML
* CSS
* JavaScript
* Maven

## Prerequisites

* JDK 17 or above
* Maven
* MySQL Server
* IDE (VS Code, IntelliJ IDEA, or Eclipse)

## Database Configuration

Update the `application.properties` file with your MySQL credentials:

spring.datasource.url=jdbc:mysql://localhost:3306/hms

spring.datasource.username=root

spring.datasource.password=your_password

## Installation and Setup

1. Clone the repository:
   git clone <repository-url>

2. Navigate to the project directory:
   cd hostel-management-system

3. Create the database:
   CREATE DATABASE hms;

4. Run the application:
   mvn spring-boot:run

5. Open the application in a browser:
   http://localhost:8888/

## Project Structure

* Controller Layer
* Service Layer
* Repository Layer
* Entity Layer
* Templates
* Static Resources

## Future Enhancements

* Online Fee Payment
* Hostel Attendance Tracking
* Email Notifications
* Room Availability Reports
* Student Complaint Management

## Author

Padmini Kondapalli
