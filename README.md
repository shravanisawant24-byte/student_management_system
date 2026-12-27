# Student Management System

A Django-based web application designed to manage student records and departments efficiently. This project demonstrates the implementation of Django models, forms, templates, function-based views, and class-based views using SQLite.

## Features

- Add new student records using Django forms.
- View a list of all registered students.
- View detailed information about individual students.
- Organize students according to their departments.
- Maintain unique email addresses for students.
- Store and manage data using SQLite.
- Render dynamic HTML pages using Django templates.
- Implement both function-based and class-based views.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Django 6.1.4 | Web development framework |
| SQLite | Database management |
| HTML | User interface |
| Django ORM | Database operations |
| Django Forms | Form handling and validation |
| python-dotenv | Environment variable management |
| Git & GitHub | Version control |

## Project Structure

```text
student_management/
│
├── manage.py
├── requirements.txt
├── .gitignore
│
├── student_management/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── students/
    ├── migrations/
    ├── templates/
    │   ├── student_detail.html
    │   ├── student_form.html
    │   └── student_list.html
    ├── admin.py
    ├── apps.py
    ├── forms.py
    ├── models.py
    ├── tests.py
    ├── urls.py
    └── views.py
```

## Database Models

### Department

| Field | Type |
|---|---|
| name | CharField |

### Student

| Field | Type |
|---|---|
| name | CharField |
| email | EmailField (Unique) |
| age | IntegerField |
| department | ForeignKey |

Each student is associated with a department through a foreign key relationship.

## Views Implemented

| View | Type | Functionality |
|---|---|---|
| student_create | Function-based view | Adds a new student |
| StudentListView | Class-based view | Displays all students |
| StudentDetailView | Class-based view | Displays individual student details |

## URL Patterns

The following routes are defined within the students application:

| Route | Description |
|---|---|
| `add/` | Add a new student |
| Empty route | Display student list |
| `<int:pk>/` | Display individual student details |

These routes are relative to the application's URL prefix.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/shravanisawant24-byte/student_management_system.git
cd student_management_system
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and generate a Django secret key:

```bash
python3 -c "from dotenv import set_key; from django.core.management.utils import get_random_secret_key; set_key('.env', 'DJANGO_SECRET_KEY', get_random_secret_key())"
```

### 5. Apply database migrations

```bash
python3 manage.py migrate
```

### 6. Create a superuser (optional)

```bash
python3 manage.py createsuperuser
```

### 7. Run the development server

```bash
python3 manage.py runserver
```

Open the application at:

```text
http://127.0.0.1:8000/
```

## Learning Outcomes

This project demonstrates practical implementation of:

- Django Model-View-Template (MVT) architecture.
- Database relationships using ForeignKey.
- Form validation and data persistence.
- Function-based and class-based views.
- Dynamic template rendering.
- URL routing.
- Environment variable management.
- Database migrations.
- Version control using Git and GitHub.

## Future Enhancements

- Update existing student records.
- Delete student records.
- Search and filter students.
- Pagination.
- Authentication and authorization.
- Improved user interface.
- Department management interface.

## Author

**Shravani Sawant**

GitHub: [@shravanisawant24-byte](https://github.com/shravanisawant24-byte)

## Project Purpose

This project was developed as a practical learning exercise to strengthen concepts in
