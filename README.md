# Lab 1 - Basic Login System API

## Author

**Dewan Mahmud**  
Software Engineering Trainee - Per Scholas

## Description

This project is a basic authentication system built with **Node.js, Express, MongoDB, and JWT**.  
It allows users to register with a hashed password and log in securely using JSON Web Tokens (JWT).

The project also includes a simple frontend served from a `public` folder to visually document how to test the API using Postman.

## Technologies Used

- Node.js
- Express.js
- MongoDB (Mongoose)
- bcrypt
- jsonwebtoken
- dotenv

## Installation & Setup

1. Clone the Repository
   git clone github-repo-url
   cd to project

2. Install Dependencies
   npm init -y
   npm install express mongoose bcrypt jsonwebtoken dotenv

3. Environment Variables
   Create a .env file in the root directory and add:
   PORT=3000
   MONGO_URI=mongodb_connection_string
   JWT_SECRET=secret_key

4. Start the Server
   npm run dev
   The server will run at:
   http://localhost:3000

## Dependencies

These packages are required and installed via npm:
npm install express mongoose bcrypt jsonwebtoken dotenv

## API Endpoints

**Register User**

1. POST
   http://localhost:3000/api/users/register
   Body (JSON):
   {
   "username": "rocky",
   "email": "rocky@test.com",
   "password": "password123"
   }
   Response:

- 201 Created
- Returns user data (password is hashed and not exposed)

2. Login User
   POST
   http://localhost:3000/api/users/login
   Body (JSON):
   {
   "email": "rocky@test.com",
   "password": "password123"
   }
   Response:

- 200 OK
- Returns a signed JWT token and user data

3. Invalid Login
   POST
   http://localhost:3000/api/users/login
   Body (JSON):
   {
   "email": "rocky@test.com",
   "password": "wrongpassword"
   }
   Response:

- 400 Incorrect credentials

## Reflection

This lab helped me better understand the fundamentals of authentication and security in backend development.
I learned how to securely hash passwords using bcrypt, validate user credentials, and issue JWTs for authentication.
Implementing this project reinforced how Express routes, Mongoose models, and middleware work together in a real-world authentication flow.
Building this lab increased my confidence in backend development and security concepts.

## Special Thanks

Special thanks to the Per Scholas instructors and cohort for their guidance, support, and clear explanations throughout the Authentication and Authorization module.
