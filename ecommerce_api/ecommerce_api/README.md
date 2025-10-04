# E-Commerce Product API

## Description
A Django REST Framework-based API for managing products and users in an e-commerce platform.

## Features
- CRUD operations for Products and Users
- Search and filter products by name or category
- Token authentication for users
- Django ORM for database interactions

## Tech Stack
- Django
- Django REST Framework
- SQLite / PostgreSQL
- Python 3.11+
- Deployed on Heroku / PythonAnywhere

## Setup Instructions
```bash
git clone https://github.com/<your-username>/ecommerce-product-api.git
cd ecommerce-product-api
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py runserver