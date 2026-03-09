# Student Management System

A full-stack web application for managing student records with both REST API and web interface.

## Features

- **CRUD Operations**: Create, Read, Update, and Delete student records
- **REST API**: JSON-based API endpoints for programmatic access
- **Web Interface**: User-friendly web pages for managing students
- **MongoDB Integration**: Persistent data storage with Mongoose ODM
- **EJS Templating**: Server-side rendering for dynamic web pages

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Frontend**: EJS templates, HTML, CSS
- **Other**: CORS, dotenv for environment variables

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd 24bda70064-5b-manasguleria
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory with the following variables:
   ```
   MONGO_URI=mongodb://localhost:27017/studentdb
   PORT=3000
   ```

4. Start MongoDB service on your system.

5. Run the application:
   ```bash
   npm run dev  # For development with nodemon
   # or
   npm start    # For production
   ```

## Usage

### Web Interface

- Visit `http://localhost:3000/view/students` to view all students
- Use the web interface to add, edit, and delete students

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/students` | Get all students |
| POST | `/students` | Create a new student |
| GET | `/students/:id` | Get a specific student by ID |
| PUT | `/students/:id` | Update a student by ID |
| DELETE | `/students/:id` | Delete a student by ID |

### API Request Examples

**Create a student:**
```bash
curl -X POST http://localhost:3000/students \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "roll": 123}'
```

**Get all students:**
```bash
curl http://localhost:3000/students
```

## Project Structure

```
├── config/
│   └── db.js                 # Database connection
├── controllers/
│   └── student.controller.js # API controllers
├── models/
│   └── student.model.js      # Student data model
├── routes/
│   ├── student.routes.js     # API routes
│   └── student.view.routes.js # Web view routes
├── views/
│   └── students/
│       ├── index.ejs         # Students list page
│       └── edit.ejs          # Edit student page
├── index.js                  # Main application file
├── package.json              # Dependencies and scripts
└── README.md                 # This file
```

## Student Model

Each student record contains:
- `name`: String (required, 3-50 characters)
- `roll`: Number (required, unique, minimum 1)
- `createdAt`: Timestamp (auto-generated)
- `updatedAt`: Timestamp (auto-generated)

## Scripts

- `npm start`: Start the server in production mode
- `npm run dev`: Start the server in development mode with nodemon

## License

ISC