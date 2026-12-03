# Thiranex Task Management Application

A full-stack task manager built with React, Node.js, Express and MongoDB.

## Features
- User registration and login with JWT authentication
- Each user can access only their own tasks
- Create, read, update, delete tasks (CRUD)
- Task status: Pending, In Progress, Completed
- Search and status filtering
- Responsive layout for mobile and desktop
- Automatic refresh/polling for task list updates

## Requirements
- Node.js 18+
- MongoDB local installation or MongoDB Atlas connection

## Setup
1. Extract the ZIP and open this folder in VS Code.
2. Open a terminal in the project folder and run:
   ```bash
   npm install
   npm run install-all
   ```
3. Create `server/.env` using `server/.env.example` and set your MongoDB URL and a long random JWT secret.
4. Start the application:
   ```bash
   npm run dev
   ```
5. Open `http://localhost:5173`.

Backend API runs on `http://localhost:5000`.

## API
- `POST /api/auth/register` - create account
- `POST /api/auth/login` - login
- `GET /api/tasks` - list current user's tasks
- `POST /api/tasks` - create task
- `PATCH /api/tasks/:id` - update task
- `DELETE /api/tasks/:id` - delete task

All task endpoints require `Authorization: Bearer <token>`.

## Important
Never upload your `.env` file or JWT secret to GitHub. The app stores passwords as bcrypt hashes.
