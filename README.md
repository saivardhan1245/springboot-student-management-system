# Student Management System

A RESTful backend application built using Spring Boot, Hibernate, JPA, and MySQL for managing student records.

## Features

* Add Student
* View All Students
* Get Student By ID
* Update Student Information
* Delete Student Record

## Tech Stack

* Java 17
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL
* Maven
* Postman

## Entity

Student

| Field       | Type   |
| ----------- | ------ |
| studentId   | Long   |
| studentName | String |
| email       | String |
| course      | String |
| marks       | Double |

## API Endpoints

| Method | Endpoint       |
| ------ | -------------- |
| POST   | /students      |
| GET    | /students      |
| GET    | /students/{id} |
| PUT    | /students/{id} |
| DELETE | /students/{id} |

## Learning Outcomes

* Spring Boot REST APIs
* Hibernate ORM
* CRUD Operations
* Repository Pattern
* MySQL Integration

## Author

Sai Vardhan
