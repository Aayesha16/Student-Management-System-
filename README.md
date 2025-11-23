# Student Management System 😎👨‍🎓🖥

**Tech Stack:** Python, Django, HTML, CSS, SQLite

**Created** a web-based Student Management System to manage student records, attendance, and academic details.  
Built using Django’s MVT architecture with secure form handling and database-driven CRUD operations.  
Implemented role-based access (Admin, Staff, Student), student listing, attendance recording, and result display.  
Used Django ORM for data storage and simple templates for a clean UI.

---

## Features
- Add / Edit / Delete student records  
- Display students in a table using Django templates and loops  
- Basic attendance marking and viewing  
- Role-based access placeholders (can be extended with Django auth)  
- Uses Django ORM and migrations (SQLite by default)

---

## Quick Start (Run locally)
1. Clone or add this repository to your machine.  
2. Create a virtual environment and activate it:
   ```bash
   python -m venv env
   # Windows
   env\Scripts\activate
   # macOS / Linux
   source env/bin/activate
3. Install dependencies:
   pip install django
4. Apply migrations and create a superuser:
   python manage.py makemigrations
   python manage.py migrate
   python manage.py createsuperuser
5. Run the dev server:
   python manage.py runserver
6. Open http://127.0.0.1:8000/ in your browser.

Project Structure :
studentproject/
├─ manage.py
├─ studentproject/
│  ├─ settings.py
│  └─ urls.py
└─ studentapp/
   ├─ admin.py
   ├─ models.py
   ├─ views.py
   ├─ urls.py
   └─ templates/
      └─ studentapp/
         ├─ base.html
         ├─ student_list.html
         ├─ student_form.html





