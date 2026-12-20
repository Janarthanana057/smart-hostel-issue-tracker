# Smart Hostel Issue Tracker

A Python Flask-based hostel management and issue tracking application designed to simplify communication between students, maintenance workers and hostel management.

The application provides a centralized platform for reporting hostel maintenance issues, assigning tasks to workers, tracking issue progress and managing hostel announcements.

## Project Overview

Traditional hostel maintenance processes often rely on manual complaints and informal communication.

This project introduces a digital issue tracking workflow where students can report problems, workers can manage assigned tasks and management can monitor hostel maintenance activities.

## Key Features

### Student Module
- Student login and dashboard.
- Report hostel maintenance issues.
- Select issue categories and priorities.
- Upload images related to reported issues.
- Track personal complaints.
- View public hostel issues.
- Access hostel announcements.
- Roommate information.
- Lost and Found reporting.

### Worker Module
- Dedicated worker dashboard.
- View assigned maintenance tasks.
- Track current workload.
- Update issue resolution status.
- Specialty-based task assignment.

### Management Module
- Management dashboard.
- View hostel maintenance complaints.
- Monitor pending and resolved issues.
- View maintenance workers.
- Add maintenance workers.
- Assign workers based on their specialty.
- Publish hostel announcements.
- Monitor overdue assigned issues.

### Additional Features
- Duplicate issue detection.
- Automatic worker assignment based on workload.
- Image upload support.
- Role-based dashboard access.
- SQLite database integration.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| Flask-SQLAlchemy | Database ORM |
| SQLite | Database |
| HTML | Frontend structure |
| CSS | Styling |
| JavaScript | Frontend interactions |
| Jinja2 | Template rendering |
| Werkzeug | File handling utilities |

## System Architecture

```text
             Users
               |
       Flask Web Application
               |
       Role-Based Login
               |
       -------------------
       |        |        |
     Student  Worker  Management
       |        |        |
       -------------------
               |
        Issue Management
               |
       Automatic Assignment
               |
        SQLAlchemy ORM
               |
          SQLite DB
```

## Project Structure

```text
smart-hostel-issue-tracker/
│
├── app.py
├── requirements.txt
├── .gitignore
│
├── static/
│   └── uploads/
│
└── templates/
    ├── login.html
    ├── student_dashboard.html
    ├── worker_dashboard.html
    ├── admin_dashboard.html
    ├── report_issue.html
    └── lost_found.html
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Janarthanana057/smart-hostel-issue-tracker.git

cd smart-hostel-issue-tracker
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Activate on Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open the application in your browser:

http://127.0.0.1:5000

## Database

The application uses SQLite with Flask-SQLAlchemy.

The database stores:

- User information and roles.
- Hostel maintenance issues.
- Worker assignments.
- Lost and Found records.
- Hostel announcements.

Database tables are initialized through SQLAlchemy.

## Application Workflow

1. Students log in to the application.
2. Students report maintenance issues.
3. The application checks for existing active issues in the same room and category.
4. Matching maintenance workers are considered for automatic assignment.
5. Workers view and update their assigned tasks.
6. Management monitors hostel issues and maintenance progress.

## Future Improvements

- Secure password hashing using Werkzeug.
- Environment-based application secrets.
- Improved role-based authorization.
- Email notifications for issue updates.
- Real-time complaint status notifications.
- PostgreSQL database integration.
- REST API development using FastAPI.
- Automated unit and integration testing.
- Improved analytics and reporting.

## Learning Outcomes

- Developed a web application using Flask.
- Implemented database models using SQLAlchemy.
- Practiced session-based authentication.
- Built role-specific dashboards.
- Implemented CRUD operations.
- Worked with file uploads.
- Developed automatic task assignment logic.
- Applied Python to a real-world hostel management problem.

## Author

**Janarthanan S.**

- GitHub: https://github.com/Janarthanana057
- Portfolio: https://janarthanan-vert.vercel.app/

---

This project is developed as a software engineering portfolio project.
