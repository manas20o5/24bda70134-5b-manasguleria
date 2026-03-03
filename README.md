# Student Management System

A Node.js/Express-based web application for managing student records with a MongoDB database and EJS templating engine.

## Features

- RESTful API for student management
- Web interface for viewing and managing students
- MongoDB database integration
- CORS-enabled for cross-origin requests
- Environment variable configuration
- Hot reload during development with Nodemon

## Tech Stack

- **Backend**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Template Engine**: EJS
- **Runtime**: Node.js
- **Development Tool**: Nodemon

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas connection string)
- npm or yarn package manager

## Installation

1. Clone or download the project directory

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory with the following variables:
   ```
   PORT=3000
   MONGO_URI=mongodb://localhost:27017/students
   ```
   - Replace `MONGO_URI` with your MongoDB connection string if using Atlas or a different server

## Project Structure

```
.
├── index.js                    # Main application entry point
├── package.json                # Project dependencies and scripts
├── config/
│   └── db.js                   # MongoDB connection configuration
├── controllers/
│   └── student.controller.js   # Student business logic and handlers
├── models/
│   └── student.model.js        # Mongoose schema definition
├── routes/
│   ├── student.routes.js       # API routes for students
│   └── student.view.routes.js  # View routes for EJS templates
└── views/
    └── students/
        ├── index.ejs           # Student list view
        └── edit.ejs            # Student edit form view
```

## Available Scripts

### Development
Run the application with hot reload:
```bash
npm run dev
```

### Production
Start the application:
```bash
npm start
```

## API Endpoints

The application provides the following endpoints under `/students`:
- `GET /students` - Retrieve all students
- `GET /students/:id` - Get a specific student
- `POST /students` - Create a new student
- `PUT /students/:id` - Update a student
- `DELETE /students/:id` - Delete a student

## View Routes

Web interface routes under `/view`:
- View and manage student records through the EJS templates

## Configuration

The application uses environment variables for configuration:

| Variable   | Description                  | Default |
|------------|------------------------------|---------|
| `PORT`     | Server port                  | 3000    |
| `MONGO_URI`| MongoDB connection string    | Required|

## Getting Started

1. Install dependencies: `npm install`
2. Configure environment variables in `.env`
3. Run development server: `npm run dev`
4. Access the application at `http://localhost:3000`

## License

ISC
