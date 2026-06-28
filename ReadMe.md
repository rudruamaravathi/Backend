# Library Management System

A RESTful backend application built using **Node.js**, **Express.js**, **MongoDB**, **JWT Authentication**, and **bcrypt**. The application allows librarians to manage books and members, while members can register, borrow books, and return them.

---

# Features

## Authentication

* Member Registration
* User Login
* JWT-based Authentication
* Password Hashing using bcrypt

## Librarian Features

* View all members
* Delete members
* Add books
* View all books
* View book details
* Update books
* Delete books

## Member Features

* View available books
* Borrow books
* Return books
* View borrowed books

## Security

* JWT Authentication
* Role-Based Authorization
* Password Hashing
* Input Validation
* Protected Routes
* Environment Variables

---

# Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcrypt
* express-validator
* dotenv

---

# Project Structure

```text
library-management-system/

├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   ├── bookController.js
│   └── memberController.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── roleMiddleware.js
│   └── validationMiddleware.js
│
├── models/
│   ├── User.js
│   ├── Book.js
│   └── Borrow.js
│
├── routes/
│   ├── authRoutes.js
│   ├── bookRoutes.js
│   └── memberRoutes.js
│
├── validations/
│
├── .env
├── .gitignore
├── app.js
├── package.json
└── README.md
```

---

# Installation

Clone the repository.

```bash
git clone <repository-url>
```

Move into the project directory.

```bash
cd library-management-system
```

Install dependencies.

```bash
npm install
```

---

# Environment Variables

Create a `.env` file in the project root.

```env
PORT=5000

MONGO_URI=mongodb://localhost:27017/library

JWT_SECRET=your_secret_key
```

> **Note:** Do not commit the `.env` file to the repository.

---

# Database Setup

1. Install MongoDB locally or use MongoDB Atlas.
2. Create a database named:

```
library
```

3. Update the `MONGO_URI` value inside the `.env` file.
4. Start the MongoDB server before running the application.

---

# Running the Project

Development Mode

```bash
npm run dev
```

Production Mode

```bash
npm start
```

The server will start on:

```
http://localhost:5000
```

---

# Authentication

All protected APIs require a JWT token.

Example header:

```
Authorization: Bearer <JWT_TOKEN>
```

---

# API Documentation

## Authentication

### Register

```
POST /api/auth/register
```

Request

```json
{
  "name": "Rohith Kumar",
  "email": "rohith@markanthony.com",
  "password": "password123",
  "role": "member"
}
```

---

### Login

```
POST /api/auth/login
```

Request

```json
{
  "email": "rohith@markanthony.com",
  "password": "password123"
}
```

---

## Librarian APIs

### Get All Members

```
GET /api/members
```

---

### Delete Member

```
DELETE /api/members/:id
```

---

### Add Book

```
POST /api/books
```

---

### Get All Books

```
GET /api/books
```

---

### Get Book Details

```
GET /api/books/:id
```

---

### Update Book

```
PUT /api/books/:id
```

---

### Delete Book

```
DELETE /api/books/:id
```

---

## Member APIs

### View Books

```
GET /api/books
```

---

### Borrow Book

```
POST /api/books/:id/borrow
```

Conditions:

* Book must be available.
* A member cannot borrow the same book twice without returning it.
* Available quantity decreases after borrowing.

---

### Return Book

```
POST /api/books/:id/return
```

Conditions:

* Member must have borrowed the book.
* Available quantity increases after returning.

---

### My Borrowed Books

```
GET /api/members/me/books
```

---

# Validation

The application validates all incoming requests.

Examples include:

* Required fields
* Valid email format
* Password length (minimum 6 characters)
* Duplicate email prevention
* Invalid MongoDB Object IDs
* Negative quantity checks
* Invalid role values

---

# Authorization Rules

## Members Cannot

* Add books
* Update books
* Delete books
* Delete members

## Librarians Cannot

* Borrow books
* Return books

---

# Error Response Format

Example:

```json
{
  "success": false,
  "message": "Book is currently unavailable."
}
```

---

# Sample Librarian Account

Librarian accounts are inserted directly into the database.

Example:

```json
{
  "name": "Admin",
  "email": "admin@library.com",
  "password": "<hashed_password>",
  "role": "librarian"
}
```

---

# Dependencies

```bash
npm install express mongoose bcrypt jsonwebtoken dotenv cors express-validator
```

Development dependency:

```bash
npm install --save-dev nodemon
```

---

# Assumptions

* Only members can register through the API.
* Librarian accounts are manually inserted into the database.
* Each member can borrow only one copy of the same book at a time.
* Books can only be borrowed if copies are available.
* JWT tokens are required for all protected routes.
* Passwords are stored as hashed values using bcrypt.

---

# Future Improvements

* Swagger API documentation
* Pagination and search
* Book reservation system
* Fine calculation for late returns
* Email notifications
* Unit and integration testing
* Docker support
* CI/CD pipeline

---

# Author

**Library Management System Backend**

Developed using **Node.js**, **Express.js**, **MongoDB**, **JWT**, and **bcrypt**.
