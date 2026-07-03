# ClassmateAI-Smart Math

An AI-powered mathematics tutoring platform for students from Class 1 to Class 12, following NCERT, CBSE, and ICSE syllabi.

## Features

- **Smart Problem Solving**: Advanced SymPy-powered math engine
- **Adaptive Learning**: Class-level appropriate explanations
- **Step-by-Step Solutions**: Detailed solution breakdown
- **Progress Tracking**: Performance analytics and visualization
- **Multi-User Support**: Students, Teachers, Parents, and Admins
- **PDF Export**: Save solutions as PDF documents
- **Graph Visualization**: Mathematical graphs using Matplotlib

## Technology Stack

- **Backend**: Django 4.2.7
- **Math Engine**: SymPy, NumPy
- **Frontend**: HTML, CSS, Bootstrap 5, JavaScript
- **Database**: SQLite3
- **Visualization**: Matplotlib, Chart.js
- **Authentication**: Django Auth with secure sessions

## Supported Topics

- Arithmetic Operations
- Algebraic Equations
- Geometry Problems
- Trigonometry
- Probability & Statistics
- Calculus (Advanced classes)

## Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Step 1: Clone or Download

Download the project files to your local machine.

### Step 2: Create Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Database Setup

```bash
# Create database migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser (admin account)
python manage.py createsuperuser
```

### Step 5: Run the Application

```bash
# Start development server
python manage.py runserver
```

The application will be available at: `http://127.0.0.1:8000/`

## Usage Guide

### For Students

1. **Register**: Create an account with your class level and syllabus
2. **Ask Questions**: Enter math problems in natural language
3. **View Solutions**: Get step-by-step solutions with explanations
4. **Track Progress**: Monitor your performance across topics
5. **Export Solutions**: Save solutions as PDF for offline study

### For Teachers

1. **Monitor Students**: View student progress and activity
2. **Review Questions**: See what students are asking
3. **Track Performance**: Analyze class-wide performance metrics

### For Parents

1. **Monitor Progress**: Track your child's learning progress
2. **View Activity**: See recent questions and performance

### For Admins

1. **User Management**: Manage all user accounts
2. **System Overview**: View platform statistics
3. **Activity Monitoring**: Track system-wide activity

## Example Questions

- "What is 25 + 37?"
- "Solve x + 5 = 12"
- "Find the area of a rectangle with length 10 and width 5"
- "What is 15% of 200?"
- "Solve 2x² + 5x - 3 = 0"

## File Structure

```
school_maths_tutor/
├── manage.py
├── requirements.txt
├── README.md
├── school_maths_tutor/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── tutor_app/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── math_solver.py
│   └── migrations/
├── templates/
│   ├── base.html
│   ├── registration/
│   └── tutor_app/
├── static/
│   ├── css/
│   └── js/
└── media/
    └── graphs/
```

## Database Schema

### Models

1. **UserProfile**: Extended user information (user type, class level, syllabus)
2. **Question**: Math questions asked by users
3. **Solution**: Generated solutions with steps and answers
4. **ActivityLog**: User activity tracking
5. **Performance**: Topic-wise performance metrics

## API Endpoints

- `/` - Home page
- `/register/` - User registration
- `/login/` - User login
- `/dashboard/` - Main dashboard
- `/solve/` - Question solving interface
- `/solution/<id>/` - Solution detail view
- `/my-questions/` - User's question history
- `/performance/` - Performance analytics
- `/export/pdf/<id>/` - PDF export

## Security Features

- Password hashing with Django's built-in system
- CSRF protection
- Session-based authentication
- Input validation and sanitization
- SQL injection prevention through Django ORM

## Troubleshooting

### Common Issues

1. **Import Error**: Make sure all dependencies are installed
   ```bash
   pip install -r requirements.txt
   ```

2. **Database Error**: Run migrations
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

3. **Static Files Not Loading**: Collect static files
   ```bash
   python manage.py collectstatic
   ```

4. **Permission Denied**: Check file permissions and virtual environment

### Getting Help

1. Check the Django documentation: https://docs.djangoproject.com/
2. SymPy documentation: https://docs.sympy.org/
3. Bootstrap documentation: https://getbootstrap.com/docs/

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is for educational purposes. Please ensure compliance with your institution's policies.

## Support

For technical support or questions about the application, please contact the development team.

---

**ClassmateAI-Smart Math** - Your AI-powered mathematics learning companion!