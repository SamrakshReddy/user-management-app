# User Management App

A full-stack web application for managing user data with a React + Vite frontend and Node.js/Express backend. This application provides a complete solution for viewing, adding, and managing user information with a modern, responsive interface.

##  Table of Contents

- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Backend Setup](#backend-setup)
- [Frontend Setup](#frontend-setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Features](#features)
- [Troubleshooting](#troubleshooting)

##  Project Overview

The User Management App is a complete full-stack solution designed to manage user data efficiently. It features:

- **Frontend**: Modern React-based UI with Vite build tool for fast development
- **Backend**: Node.js/Express REST API for handling user operations
- **Database**: MongoDB integration for data persistence
- **Architecture**: Client-server architecture with clear separation of concerns

The application allows users to:
- View a list of all users
- Add new users to the system
- Edit existing user information
- Delete users
- Responsive design for desktop and mobile devices

##  Technology Stack

### Frontend
- **React** - UI library for building user interfaces
- **Vite** - Next-generation build tool with HMR
- **React Router** - Client-side routing
- **CSS** - Styling and responsive design
- **ESLint** - Code quality linting

### Backend
- **Node.js** - JavaScript runtime environment
- **Express** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB (if used)

##  Project Structure

```
UserManagementApp/
├── Frontend/                    # React + Vite frontend application
│   ├── src/
│   │   ├── Components/
│   │   │   ├── AddUser.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── RootLayout.jsx
│   │   │   ├── User.jsx
│   │   │   └── UserList.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── App.css
│   │   └── index.css
│   ├── package.json
│   ├── vite.config.js
│   ├── eslint.config.js
│   └── README.md
│
├── Backend/                     # Node.js/Express backend API
│   ├── APIs/
│   │   └── userapi.js          # User API endpoints
│   ├── Models/
│   │   └── UserModel.js         # User data model
│   ├── server.js               # Express server setup
│   ├── package.json            # Backend dependencies
│   ├── req.http                # HTTP requests for testing
│   └── (README will be added)
│
└── README.md                    
```

##  Quick Start

### Prerequisites

Make sure you have installed:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn**
- **MongoDB** (local or cloud instance)

###  Setup

1. **Clone/Navigate to project directory**
   ```bash
   cd UserManagementApp
   ```

2. **Start Backend** (in one terminal)
   ```bash
   cd Backend
   npm install
   npm start
   ```
   Backend runs on: `http://localhost:3000`

3. **Start Frontend** (in another terminal)
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```
   Frontend runs on: `http://localhost:5173`

4. **Open in Browser**
   Navigate to `http://localhost:5173`

##  Backend Setup

### Installation

```bash
cd Backend
npm install
```

### Environment Configuration

Create a `.env` file in the Backend folder (if needed):
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/usermanagement
NODE_ENV=development
```

### Running the Backend

**Development Mode:**
```bash
npm start
```

**With Nodemon (auto-restart on changes):**
```bash
npm install --save-dev nodemon
npx nodemon server.js
```

### Backend File Structure

- **server.js** - Express server configuration and setup
- **APIs/userapi.js** - User CRUD endpoints
- **Models/UserModel.js** - MongoDB/Mongoose user schema
- **req.http** - REST client file for testing endpoints

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users |
| GET | `/api/users/:id` | Get user by ID |
| POST | `/api/users` | Create new user |
| PUT | `/api/users/:id` | Update user |
| DELETE | `/api/users/:id` | Delete user |

##  Frontend Setup

### Installation

```bash
cd Frontend
npm install
```

### Running the Frontend

**Development Mode (with HMR):**
```bash
npm run dev
```
Access at: `http://localhost:5173`

**Production Build:**
```bash
npm run build
```

**Preview Production Build:**
```bash
npm run preview
```

**Linting:**
```bash
npm run lint
```

### Frontend Configuration

Update the backend API URL in component files if using a different endpoint:
```javascript
const API_BASE_URL = 'http://localhost:3000';
```

##   Running the Application

### Complete Workflow

1. **Open Terminal 1 - Backend**
   ```bash
   cd Backend
   npm start
   ```
   Wait for: `Server running on port 3000`

2. **Open Terminal 2 - Frontend**
   ```bash
   cd Frontend
   npm run dev
   ```
   Wait for: `Local: http://localhost:5173`

3. **Open Browser**
   Navigate to `http://localhost:5173`

4. **Start Managing Users**
   - View existing users on the home page
   - Click "Add User" to create new user
   - Edit or delete users as needed

### Development Workflow

- **Frontend changes** reload automatically (HMR)
- **Backend changes** require manual restart (or use nodemon)
- **Check API** using `req.http` file with REST Client extension

##   API Documentation

### User Model Structure

```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  phone: String,
  address: String,
  createdAt: Date,
  updatedAt: Date
}
```

### API Response Format

**Success Response:**
```json
{
  "success": true,
  "data": { /* user data */ },
  "message": "Operation successful"
}
```

**Error Response:**
```json
{
  "success": false,
  "error": "Error message",
  "status": 400
}
```

### Example Requests

**Get All Users:**
```bash
curl http://localhost:3000/api/users
```

**Create User:**
```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "123-456-7890",
    "address": "123 Main St"
  }'
```

**Update User:**
```bash
curl -X PUT http://localhost:3000/api/users/:id \
  -H "Content-Type: application/json" \
  -d '{ "name": "Updated Name" }'
```

**Delete User:**
```bash
curl -X DELETE http://localhost:3000/api/users/:id
```

## Features

### Current Features
-  View all users in a list
-  Add new users
-  Display user details
-  Responsive design
-  Modern UI with React

### Planned Features
- Edit user information
- Delete users
- Search and filter users
- User authentication
- Data validation
- Error handling and notifications

## Troubleshooting

### Backend Issues

**Port 3000 already in use:**
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# macOS/Linux
lsof -i :3000
kill -9 <PID>
```

**MongoDB connection error:**
- Ensure MongoDB is running
- Check connection string in `.env`
- Verify database name and credentials

**Dependencies not found:**
```bash
rm -rf node_modules package-lock.json
npm install
```
