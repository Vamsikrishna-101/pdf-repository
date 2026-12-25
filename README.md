# PDF Repository

A Django app where signed-in users upload and download PDF files.

## Features
- Sign up, log in and log out
- Upload PDFs with a title
- List and download PDFs

## Tech stack
Python, Django, SQLite, Bootstrap

## Run it
```bash
pip install django
python manage.py migrate
python manage.py runserver
```
Then open http://127.0.0.1:8000/signup/

## Known limitation
Every signed-in user can see and download all uploaded files.
