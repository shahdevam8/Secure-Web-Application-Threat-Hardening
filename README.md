# 🔐 Secure Web App

A secure Flask-based authentication system with modern UI and dashboard.

------------------------------------------------------------------------

## ✅ Requirements

-   Python 3.10+
-   pip installed
-   Internet connection (for installing packages)

Check versions: python --version pip --version

------------------------------------------------------------------------

## 📦 Setup Instructions

### 1️⃣ Create Project Folder

mkdir secure_web_app cd secure_web_app

### 2️⃣ Create Virtual Environment (Recommended)

python -m venv venv

Activate: Windows: venv`\Scripts`{=tex}`\activate`{=tex} Mac/Linux:
source venv/bin/activate

### 3️⃣ Install Dependencies

Create requirements.txt:

Flask Flask-Login Flask-WTF Flask-SQLAlchemy email-validator

Install: pip install -r requirements.txt

------------------------------------------------------------------------

## 📁 Project Structure

```
secure_web_app/ 
│ ├── app.py 
├── config.py 
├── requirements.txt 
│ ├──templates/ 
│ ├── base.html 
│ ├── login.html 
│ ├── register.html 
│ ├──dashboard.html 
│ └── profile.html 
│ └── static/ 
├── css/ 
│ └── style.css
```
⚠ templates must be lowercase and in same directory as app.py.

------------------------------------------------------------------------

## 🚀 Run Application

python app.py

Open: http://127.0.0.1:5000

------------------------------------------------------------------------

## 🔑 Features

-   User Registration
-   User Login
-   Logout
-   Protected Dashboard
-   Profile Page
-   Password Hashing
-   CSRF Protection
-   Session Management
-   Security Headers
-   SQLite Database (auto-created)

------------------------------------------------------------------------

## 🗄 Database

users.db is automatically created on first run.

To reset: Delete users.db and run again.

------------------------------------------------------------------------

## 📌 Tech Stack

Python Flask Flask-Login Flask-WTF Flask-SQLAlchemy Bootstrap 5 SQLite
