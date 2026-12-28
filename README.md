# Employee Management REST API

A beginner-friendly backend project using **Python, FastAPI, SQLAlchemy, SQLite and JWT authentication**.

## Features
- Register and log in users.
- JWT bearer-token authentication.
- Create, list, search, filter, view, update and delete employees.
- Input validation with Pydantic.
- Interactive Swagger documentation.
- SQLite database created automatically on first startup.

## Requirements
- Python 3.10+
- VS Code (recommended)

## Setup (Windows PowerShell)

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

If PowerShell blocks activation, use Command Prompt:
```cmd
venv\Scripts\activate.bat
```

Open:
- API: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## How to test in Swagger
1. Open `/docs`.
2. Run `POST /auth/register` with an email and password (minimum 8 characters).
3. Click **Authorize** and enter the same email as username and the password. The login form uses OAuth2 password flow.
4. Once authorized, test the employee endpoints.
5. Create an employee using `POST /employees/`.
6. Test listing, searching, filtering, updating and deleting.

Example employee JSON:
```json
{
  "name": "Asha Kumar",
  "email": "asha@example.com",
  "department": "Engineering",
  "role": "Python Developer",
  "salary": 45000
}
```

## API endpoints

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| GET | `/` | Welcome | No |
| GET | `/health` | Health check | No |
| POST | `/auth/register` | Register user | No |
| POST | `/auth/login` | Get JWT token | No |
| POST | `/employees/` | Create employee | Yes |
| GET | `/employees/` | List/search/filter | Yes |
| GET | `/employees/{id}` | Get one employee | Yes |
| PUT | `/employees/{id}` | Update employee | Yes |
| DELETE | `/employees/{id}` | Delete employee | Yes |

## Project structure
```text
employee_management_fastapi/
├── app/
│   ├── routers/
│   │   ├── auth.py
│   │   └── employees.py
│   ├── database.py
│   ├── dependencies.py
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   └── security.py
├── .env.example
├── .gitignore
└── requirements.txt
```

## Learning notes
- `models.py`: SQLAlchemy database tables.
- `schemas.py`: Pydantic request/response validation.
- `database.py`: database engine and session dependency.
- `security.py`: password hashing and JWT creation/verification.
- `dependencies.py`: authenticated-user dependency.
- `routers/`: API endpoints.
- `main.py`: application setup.

## Important
This is an educational starter project, not a production deployment template. Before production, configure secrets through environment variables, use HTTPS, add migrations (Alembic), rate limiting, logging, stronger authorization/roles, and database backups. The default SQLite database is suitable for local practice.
