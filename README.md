# Task 36 – JWT Authentication

A full-stack authentication application using React, Express,
MongoDB, Mongoose and JSON Web Tokens.

## Features

- User registration
- User login
- Password hashing using bcryptjs
- JWT token generation
- Protected backend API
- JWT storage in browser Local Storage
- Protected React dashboard
- Logout functionality
- Error handling and validation

## Technology Stack

Frontend:
- React
- React Router DOM
- Axios
- CSS

Backend:
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JSON Web Token
- bcryptjs

## Backend Setup

Open terminal inside backend:

npm install

Configure backend/.env with your MongoDB URI and JWT secret.

Start backend:

npm run dev

Backend URL:
http://localhost:5000

## Frontend Setup

Open another terminal inside frontend:

npm install

Start frontend:

npm run dev

Open the Vite URL displayed in terminal.

## API Endpoints

POST /api/auth/register
POST /api/auth/login
GET /api/auth/protected

The protected endpoint requires:

Authorization: Bearer YOUR_JWT_TOKEN

## Testing

1. Register a new account.
2. Login with the registered credentials.
3. Check that a JWT token is stored in Local Storage.
4. Open the dashboard.
5. Check the protected user information.
6. Logout.
7. Try accessing /dashboard without a token.

## Security

Passwords are hashed before database storage.
JWT tokens expire after the configured duration.
Protected API requests require a valid JWT.