# Employee Management REST API

A RESTful Employee Management System built using **Python, FastAPI, SQLAlchemy, SQLite, and JWT Authentication**.

This project provides secure APIs to manage employee information, including creating, viewing, updating, searching, and deleting employee records.

## Features

- User registration and login
- JWT-based authentication
- Secure password hashing
- Create new employee records
- Retrieve all employees
- Retrieve employee details by ID
- Update employee information
- Delete employee records
- Search employees
- Filter employees by department
- Pagination using skip and limit
- Automatic API documentation using Swagger UI

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| SQLAlchemy | ORM and database operations |
| SQLite | Database |
| Pydantic | Data validation |
| JWT | Authentication |
| Argon2 | Password hashing |
| Swagger UI | API documentation |

## Project Structure

```text
employee_management_fastapi/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── security.py
│   ├── dependencies.py
│   │
│   └── routers/
│       ├── auth.py
│       └── employees.py
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd employee_management_fastapi
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
uvicorn app.main:app --reload
```

## API Documentation

After starting the server, open:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Login and obtain an access token |

### Employee Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/employees/` | Create an employee |
| GET | `/employees/` | Retrieve employees |
| GET | `/employees/{employee_id}` | Retrieve employee by ID |
| PUT | `/employees/{employee_id}` | Update employee |
| DELETE | `/employees/{employee_id}` | Delete employee |

Employee endpoints require authentication.

## Example Employee Request

```json
{
  "name": "Asha Kumar",
  "email": "asha@example.com",
  "department": "Engineering",
  "role": "Python Developer",
  "salary": 45000
}
```

## Database

The application uses SQLite with SQLAlchemy ORM.

Employee and user records are stored in the database. Database tables are created when the application starts.

## Learning Outcomes

- Building REST APIs using FastAPI
- Implementing CRUD operations
- Working with relational databases
- Using SQLAlchemy ORM
- Implementing JWT authentication
- Validating request data using Pydantic
- Testing APIs using Swagger UI

## Future Enhancements

- MySQL database integration
- Role-based access control
- Automated testing using Pytest
- Docker support
- Cloud deployment

## Author

**Krishna Katta**

B.Tech – Computer Science and Engineering

