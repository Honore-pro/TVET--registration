# TVET--registration

# Student Course Registration System - Backend

This repository contains the backend system for a TVET Student Course Registration System. It allows students to register, manage courses, and enroll students in courses. Built using **Node.js, Express, and MySQL**.

## Features

* Register students
* Add, update, and list courses
* Enroll students in courses
* View all enrollments
* RESTful API endpoints

## System Requirements

* Node.js (v14+)
* MySQL (v5.7+)
* npm (Node Package Manager)

## Database Design

### Tables

**Students**

* student_id (PK)
* name
* email
* phone

**Courses**

* course_id (PK)
* course_name
* description

**Enrollments**

* enrollment_id (PK)
* student_id (FK → Students)
* course_id (FK → Courses)
* enrolled_date

### Relationships

* **Students → Enrollments:** Registers (1:N)
* **Courses → Enrollments:** Contains (1:N)

## API Endpoints

### Students

* **POST /students**: Register a new student

  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890"
  }
  ```

  Response:

  ```json
  { "message": "Student registered", "student_id": 1 }
  ```

* **GET /students**: List all students

### Courses

* **POST /courses**: Add a new course

  ```json
  {
    "course_name": "Mathematics",
    "description": "Math course description"
  }
  ```

  Response:

  ```json
  { "message": "Course added", "course_id": 1 }
  ```

* **GET /courses**: List all courses

### Enrollments

* **POST /enrollments**: Enroll a student in a course

  ```json
  {
    "student_id": 1,
    "course_id": 1
  }
  ```

  Response:

  ```json
  { "message": "Student enrolled", "enrollment_id": 1 }
  ```

* **GET /enrollments**: List all enrollments

## Setup Instructions

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd <repo-folder>
   ```
2. Install dependencies:

   ```bash
   npm install
   ```
3. Create the MySQL database:

   ```sql
   CREATE DATABASE tvet_registration;
   ```
4. Run the SQL scripts to create tables.
5. Start the server:

   ```bash
   node server.js
   ```
6. Test APIs using Postman

## ERD

![ERD](link-to-your-ERD-image)

## Notes

* Insert students and courses before creating enrollments to avoid foreign key errors.
* Optional: Add authentication for admin and students.

## License

Educational use only (TVET course assessment).
