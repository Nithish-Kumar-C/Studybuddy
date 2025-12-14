# StudyBuddy – Django Web Application

StudyBuddy is a Django-based web application that allows users to create and join topic-based study rooms. The platform enables learners to discuss topics, share messages, and collaborate in an organized environment.

This project was built to gain hands-on experience with Django authentication, database relationships, and full-stack web development.

---

## Features

- User registration, login, and logout
- Custom User model with email-based authentication
- Create, update, and delete study rooms
- Topic-based room organization
- Message-based discussions inside rooms
- Track participants in each room
- User profile with activity history
- Search rooms by topic or keyword

---

## Technologies Used

### Backend
- Python
- Django

### Frontend
- HTML
- CSS
- JavaScript
- Django Templates

### Database
- SQLite


---

## Authentication

- Custom User model extending Django’s `AbstractUser`
- Email used as the primary login field
- Secure password handling using Django’s authentication system
- CSRF protection enabled for form submissions

---

## Setup Instructions

### Clone the repository
```bash
git clone https://github.com/your-username/studybuddy.git
cd studybuddy


Create a virtual environment
python -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate

Install dependencies
pip install -r requirements.txt

Apply migrations
python manage.py makemigrations
python manage.py migrate

Run the development server
python manage.py runserver


