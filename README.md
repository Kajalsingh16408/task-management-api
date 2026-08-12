# Task Management API

A RESTful Task Management API built with Node.js, Express.js, MongoDB and Mongoose.

## Features

- User registration and login
- Password hashing with bcryptjs
- JWT authentication
- Protected task routes
- Task CRUD operations
- User-task relationship
- Pagination
- Filtering
- Searching
- Sorting
- MongoDB database integration
- Data validation

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcryptjs
- Postman

## Project Structure

task-management-api/
│
├── server.js
├── package.json
├── .env.example
├── README.md
│
└── src/
    ├── config/
    │   └── database.js
    ├── models/
    │   ├── User.js
    │   └── Task.js
    ├── controllers/
    │   ├── userController.js
    │   └── taskController.js
    ├── middleware/
    │   └── auth.js
    └── routes/
        ├── userRoutes.js
        └── taskRoutes.js

## Installation

Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

Go to the project folder:

cd task-management-api

Install dependencies:

npm install

Create a `.env` file:

PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task_management
JWT_SECRET=your_secret_key

Start development server:

npm run dev

## API Endpoints

### Authentication

POST /api/auth/register

POST /api/auth/login

### Tasks

POST /api/tasks

GET /api/tasks

GET /api/tasks/:id

PUT /api/tasks/:id

DELETE /api/tasks/:id

## Query Parameters

Pagination:

GET /api/tasks?page=1&limit=5

Filtering:

GET /api/tasks?status=pending

GET /api/tasks?priority=high

Search:

GET /api/tasks?search=MongoDB

Sorting:

GET /api/tasks?sort=oldest

## Authentication

Protected endpoints require a JWT token.

Authorization header:

Bearer YOUR_JWT_TOKEN

## Database

This project uses MongoDB with Mongoose ODM.

The application contains two main collections:

- Users
- Tasks

Each task is associated with a specific user.

## Author

Kajal Singh