# Task 34 – Schema Reference and Populate

## Project Overview
ConnectHub is a full-stack application built using React,
Node.js, Express.js, MongoDB and Mongoose.

It demonstrates how one Mongoose schema can reference
another schema and how populate() retrieves related data.

## Technologies
- React.js
- Node.js
- Express.js
- MongoDB
- Mongoose
- Axios
- CSS

## Features
1. Create users with name and email.
2. View all registered users.
3. Create posts with title and content.
4. Select an author for every post.
5. Store a MongoDB ObjectId reference to the User.
6. Retrieve posts with populated author information.
7. Display posts dynamically in React.

## Project Structure
- server/models: User and Post schemas
- server/routes: User and Post API routes
- server/server.js: Express server and MongoDB connection
- client/src: React frontend components and API calls

## Requirements
- Node.js and npm
- MongoDB Community Server or MongoDB Atlas

## Environment Configuration
Create server/.env:

PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task34_database

For MongoDB Atlas, use your Atlas connection string.

## Installation
From the root project directory:

npm install
npm run install:all

## Run the Project

npm run dev

Frontend:
http://localhost:5173

Backend:
http://localhost:5000

Health check:
http://localhost:5000/api/health

## API Endpoints

| Method | Endpoint | Description |
| POST | /users | Create a user |
| GET | /users | Get all users |
| POST | /posts | Create a post linked to a user |
| GET | /posts | Get all posts with user information |

## Schema Relationship

User Schema:
- name
- email

Post Schema:
- title
- content
- user (ObjectId reference to User)

The Post schema uses ref: "User".

The GET /posts route uses:

.populate("user", "name email")

This returns the author's name and email along with each post.

## Testing
1. Start MongoDB.
2. Run the backend and frontend.
3. Create a user.
4. Create a post and select that user.
5. Refresh the page.
6. Verify that the post and author information are displayed.

## Learning Outcomes
- Creating Mongoose schemas.
- Connecting MongoDB collections using ObjectId.
- Using schema references.
- Using Mongoose populate().
- Creating REST APIs with Express.
- Connecting a React frontend to a backend using Axios.