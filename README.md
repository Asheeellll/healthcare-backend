# Healthcare Backend API

A RESTful healthcare backend built using Django, Django REST Framework, and PostgreSQL. It provides JWT-based authentication and APIs for managing patients, doctors, and patient-doctor assignments.

## Tech Stack

- Python
- Django
- Django REST Framework
- PostgreSQL
- JWT Authentication (SimpleJWT)

## Features

- User registration and login
- JWT access and refresh tokens
- Patient CRUD operations
- Doctor CRUD operations
- Assign doctors to patients
- Retrieve doctors assigned to a patient
- Remove patient-doctor assignments
- User-specific patient access
- Duplicate assignment prevention
- API authentication and validation

## Project Setup

### 1. Clone the repository

```bash
git clone https://github.com/Asheeellll/healthcare-backend.git
cd healthcare-backend
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a template.

Set your Django secret key and PostgreSQL credentials.

### 5. Create the PostgreSQL database

```sql
CREATE DATABASE healthcare_db;
```

### 6. Apply migrations

```bash
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

The API will be available at:

`http://127.0.0.1:8000/`

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register/` | Register a user |
| POST | `/api/auth/login/` | Obtain JWT tokens |
| POST | `/api/auth/token/refresh/` | Refresh access token |

### Patients

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/patients/` | List own patients |
| POST | `/api/patients/` | Create a patient |
| GET | `/api/patients/{id}/` | Retrieve a patient |
| PUT/PATCH | `/api/patients/{id}/` | Update a patient |
| DELETE | `/api/patients/{id}/` | Delete a patient |

### Doctors

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/doctors/` | List doctors |
| POST | `/api/doctors/` | Create a doctor |
| GET | `/api/doctors/{id}/` | Retrieve a doctor |
| PUT/PATCH | `/api/doctors/{id}/` | Update a doctor |
| DELETE | `/api/doctors/{id}/` | Delete a doctor |

### Patient-Doctor Mappings

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/mappings/` | List own patient mappings |
| POST | `/api/mappings/` | Assign a doctor to a patient |
| GET | `/api/mappings/{id}/` | Retrieve a mapping |
| DELETE | `/api/mappings/{id}/` | Remove a mapping |
| GET | `/api/mappings/patient/{patient_id}/` | List doctors assigned to a patient |

## Authentication

Protected endpoints require a JWT access token.

Add this HTTP header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Obtain the token using the login endpoint.

## Example Requests

### Register

```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "TestPass@123",
  "first_name": "Test",
  "last_name": "User"
}
```

### Create a patient

```json
{
  "name": "John Doe",
  "age": 30,
  "gender": "Male",
  "address": "Mangalore, Karnataka",
  "phone": "9876543210"
}
```

### Create a doctor

```json
{
  "name": "Dr. Jane Smith",
  "specialization": "Cardiology",
  "email": "jane@example.com",
  "phone": "9876543211",
  "address": "Bengaluru, Karnataka"
}
```

### Assign a doctor to a patient

```json
{
  "patient": 1,
  "doctor": 1
}
```

## Security

- JWT authentication protects API endpoints.
- Patients are accessible only to their owning user.
- Users cannot assign doctors to another user's patients.
- Environment variables are used for sensitive configuration.
- `.env` is excluded from version control.

## Testing

API endpoints were tested using PowerShell HTTP requests with `Invoke-RestMethod`, including authentication, CRUD operations, ownership restrictions, duplicate mapping prevention, and mapping deletion.

## Author

Asheel Bava Fakruddien