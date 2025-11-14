# Language School Management System

A comprehensive web-based management system for language schools built with Django and vanilla HTML/CSS/JavaScript.

## Features

### 1. Authentication
- User registration and login
- JWT-based secure authentication
- Role-based access control (Admin, Teacher, Student)
- Profile management with photo upload

### 2. User Management
- Multiple user roles (Admin, Teacher, Student)
- User profiles with personal information
- Role-specific dashboards

### 3. Course Management
- Create and manage language courses
- Multiple languages and proficiency levels
- Course duration and fee management
- Assign teachers to courses

### 4. Batch Scheduling
- Create class batches for courses
- Schedule management
- Student capacity tracking
- Batch start and end dates

### 5. Student Progress Tracking
- Student enrollment management
- Progress reports with skill-based scoring (Listening, Speaking, Reading, Writing)
- Overall grade calculation
- Teacher comments and feedback

### 6. Assignment & Assessment
- Create assignments (Homework, Quiz, Exam, Project)
- File attachments for assignments
- Student submissions
- Grading system with feedback

### 7. Fee Management
- Fee structure creation
- Payment tracking
- Multiple payment methods
- Payment status monitoring
- Installment support

### 8. Attendance Management
- Attendance session creation
- Mark attendance (Present, Absent, Late, Excused)
- Attendance history tracking
- Topic-wise session management

## Technology Stack

- **Backend**: Django 4.2.25
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Database**: SQLite (default, can be changed to PostgreSQL/MySQL)
- **Authentication**: JWT (Simple JWT)
- **REST Framework**: Django REST Framework

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Setup Instructions

1. **Clone or navigate to the project directory**
   ```bash
   cd /Users/shreyapawar10/Desktop/Figma
   ```

2. **Activate the virtual environment**
   ```bash
   source .venv/bin/activate  # On macOS/Linux
   # or
   .venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create a superuser (admin)**
   ```bash
   python manage.py createsuperuser
   ```
   Follow the prompts to create an admin account.

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Main site: http://127.0.0.1:8000/
   - Admin panel: http://127.0.0.1:8000/admin/
   - Login page: http://127.0.0.1:8000/accounts/login/
   - Register page: http://127.0.0.1:8000/accounts/register/

## Usage

### First Time Setup

1. **Create a superuser** (if not done during installation)
   ```bash
   python manage.py createsuperuser
   ```

2. **Access the admin panel** at http://127.0.0.1:8000/admin/
   - Login with your superuser credentials
   - The admin can manage all users, courses, batches, etc.

3. **Create initial data**
   - Add teachers and students through the admin panel
   - Create courses
   - Create batches
   - Enroll students in batches

### User Roles

#### Admin
- Full access to admin panel
- Manage all users, courses, batches
- View system-wide statistics
- Access all features

#### Teacher
- View assigned courses and batches
- Create assignments
- Grade submissions
- Mark attendance
- Create progress reports
- Manage enrolled students

#### Student
- View enrolled courses
- Submit assignments
- View grades and progress reports
- Check attendance records
- View payment status

## Project Structure

```
language_school/
├── accounts/           # User authentication and management
├── courses/           # Course management
├── batches/          # Batch scheduling
├── students/         # Student enrollment and progress
├── assignments/      # Assignment and submission management
├── fees/            # Fee and payment management
├── attendance/      # Attendance tracking
├── templates/       # HTML templates
│   ├── base.html
│   ├── dashboard.html
│   └── accounts/
├── static/          # CSS and JavaScript files
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── language_school/ # Main project settings
├── manage.py
└── requirements.txt
```

## Models Overview

- **User**: Custom user model with roles (Admin, Teacher, Student)
- **Course**: Language courses with levels and fees
- **Batch**: Class batches with schedules and capacity
- **Enrollment**: Student enrollment in batches
- **ProgressReport**: Student progress tracking
- **Assignment**: Assignments and assessments
- **Submission**: Student assignment submissions
- **FeeStructure**: Fee details for enrollments
- **Payment**: Payment tracking
- **AttendanceSession**: Class sessions
- **Attendance**: Student attendance records

## Development

### Creating Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### Running Tests
```bash
python manage.py test
```

### Collecting Static Files (for production)
```bash
python manage.py collectstatic
```

## Customization

### Changing Database
Edit `language_school/settings.py` and update the `DATABASES` configuration:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'your_database_name',
        'USER': 'your_database_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### Adding New Languages
Edit `courses/models.py` and update the `LANGUAGE_CHOICES` tuple in the `Course` model.

### Styling
Modify `static/css/style.css` to customize the appearance. CSS variables are defined at the top for easy theme customization.

## Security Notes

- Change the `SECRET_KEY` in `settings.py` for production
- Set `DEBUG = False` in production
- Use environment variables for sensitive data
- Configure `ALLOWED_HOSTS` for production
- Use HTTPS in production
- Regularly update dependencies

## Support

For issues or questions, please refer to:
- Django Documentation: https://docs.djangoproject.com/
- Django REST Framework: https://www.django-rest-framework.org/

## License

This project is created for educational purposes.

## Future Enhancements

- Email notifications
- SMS integration
- Video conferencing integration
- Certificate generation
- Advanced reporting and analytics
- Mobile app integration
- Multi-language support for the interface
- Payment gateway integration
