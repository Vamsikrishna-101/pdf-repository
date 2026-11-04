# 🔐 Secure PDF Repository

<p align="center">
  A secure and user-friendly PDF management application built with Python and Django.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-Framework-092E20?logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## 📌 About The Project

**Secure PDF Repository** is a web-based document management application developed using Python and Django. It provides a platform for users to securely upload, store, view, organize, and manage PDF documents.

The application uses Django's built-in authentication mechanisms and ORM for database operations, providing secure access and efficient document management.

## ✨ Key Features

- 🔑 **User Authentication** – Secure user registration and login.
- 📤 **PDF Upload** – Upload and store PDF documents.
- 📂 **Document Management** – Manage and organize uploaded documents.
- 👁️ **PDF Viewing** – View uploaded PDF documents.
- 🔄 **CRUD Operations** – Create, retrieve, update, and delete document records.
- 🛡️ **Security** – Password hashing and CSRF protection.
- 🗄️ **Database Integration** – Store document information using SQLite and Django ORM.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend Programming |
| Django | Web Framework |
| SQLite | Database |
| HTML5 | Page Structure |
| CSS3 | Styling |
| Django ORM | Database Operations |

## 🏗️ Application Architecture

The project follows Django's **MVT (Model-View-Template)** architecture.

- **Model:** Handles database structure and document information.
- **View:** Manages application logic and user requests.
- **Template:** Handles the user interface and presentation.

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone https://github.com/Vamsikrishna-101/pdf-repository.git
```

**2. Navigate to the project directory**

```bash
cd pdf-repository
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install django
```

If you have a `requirements.txt` file, use:

```bash
pip install -r requirements.txt
```

**6. Apply database migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

**7. Start the development server**

```bash
python manage.py runserver
```

Open your browser:

```text
http://127.0.0.1:8000/
```

## 📚 Concepts Implemented

- Django MVT Architecture
- User Authentication
- Django Models and ORM
- Database Relationships
- CRUD Operations
- URL Routing and Views
- File Upload Handling
- Password Hashing
- CSRF Protection

## 🎯 Learning Outcomes

- Gained practical experience in Python and Django development.
- Understood how to build database-driven web applications.
- Implemented authentication and document management functionality.
- Learned database integration using Django ORM.
- Gained experience handling file uploads and CRUD operations.

## 👨‍💻 Author

**Macharla Vamsi Krishna**

- GitHub: [@Vamsikrishna-101](https://github.com/Vamsikrishna-101)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/vamsikrishna18/)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
