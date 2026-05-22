# User Management App - Frontend

A modern React + Vite frontend application for managing users. This application provides a user-friendly interface to view, add, and manage user information with seamless integration to the backend API.

## Table of Contents

- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [Building for Production](#building-for-production)
- [API Integration](#api-integration)
- [Component Documentation](#component-documentation)
- [Development](#development)

## Project Overview

The User Management App is a full-stack application designed to manage user data efficiently. The frontend provides an intuitive interface for:

- Viewing all users in a list format
- Adding new users to the system
- Managing user information
- Responsive design for various screen sizes

## Technology Stack

- **React** - JavaScript library for building user interfaces
- **Vite** - Next generation frontend build tool
- **React Router** - Client-side routing (in components)
- **CSS** - Styling and layouts
- **ESLint** - Code quality and linting

## Project Structure

```
Frontend/
├── src/
│   ├── Components/
│   │   ├── AddUser.jsx          # Form component for adding new users
│   │   ├── Footer.jsx           # Footer component
│   │   ├── Header.jsx           # Navigation header component
│   │   ├── Home.jsx             # Home page component
│   │   ├── RootLayout.jsx       # Root layout wrapper
│   │   ├── User.jsx             # Individual user display component
│   │   └── UserList.jsx         # List of all users
│   ├── App.jsx                  # Main application component
│   ├── App.css                  # Application styles
│   ├── index.css                # Global styles
│   ├── main.jsx                 # Application entry point
│   ├── assets/                  # Static assets
│   └── index.html               # HTML template
├── package.json                 # Project dependencies
├── vite.config.js               # Vite configuration
├── eslint.config.js             # ESLint configuration
├── README.md                    # This file
└── public/                      # Static files served as-is
```

## Prerequisites

Make sure you have the following installed on your system:

- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**
- **Git** (optional, for cloning the repository)

## Installation & Setup

1. **Clone or navigate to the project directory**
   ```bash
   cd Frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```
   
   Or if you prefer yarn:
   ```bash
   yarn install
   ```

## Running the Application

### Development Mode

Start the development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (or another port if 5173 is in use).

### Building for Production

Create an optimized production build:

```bash
npm run build
```

The build output will be in the `dist/` directory.

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

## API Integration

The frontend connects to the backend API for user management operations.

### Backend API Endpoints

- **Get all users**: `GET /api/users`
- **Add new user**: `POST /api/users`
- **Update user**: `PUT /api/users/:id`
- **Delete user**: `DELETE /api/users/:id`

### Environment Configuration

Update API base URL in component files as needed. The backend is expected to run on `http://localhost:3000` (or configure as needed).

## Component Documentation

### Home.jsx
Main landing page component that displays the user management interface.

### UserList.jsx
Displays a list of all users fetched from the backend API.

### User.jsx
Individual user card/row component displaying user information.

### AddUser.jsx
Form component for creating and adding new users to the system.

### Header.jsx
Navigation header with branding and navigation links.

### Footer.jsx
Footer component for the application.

### RootLayout.jsx
Root layout wrapper component that provides consistent structure across pages.

## 💻 Development

### Code Quality

The project uses ESLint for code quality. Run linting:

```bash
npm run lint
```

### Hot Module Replacement (HMR)
During development, changes to your files are automatically reflected in the browser without a full page reload.

### Project Setup Details
- Built with Vite for fast development and optimized production builds
- Uses React for component-based UI development
- ESLint configured for code consistency
- Development server includes automatic dependency optimization

## 📝 Notes
- Ensure the backend server is running before making API calls
- Configure the backend API URL in the component files if using a different endpoint
- For production deployments, build the project and serve the `dist/` folder

## Contributing

When contributing to this project:
1. Follow the existing code structure
2. Maintain component organization
3. Use meaningful variable and function names
4. Test changes before committing

