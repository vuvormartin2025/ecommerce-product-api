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

🛍 E-Commerce Product API

A Django REST Framework (DRF) project that provides a backend API for managing products in an e-commerce system.
It allows users to create, read, update, and delete products — with authentication for secure access.

📋 Table of Contents

Project Overview

Features

Tech Stack

Installation & Setup

API Endpoints

Authentication

Example Requests

Project Structure

Future Improvements

Author

Project Overview

The E-Commerce Product API serves as the backend for an online store.
It enables product management through a RESTful API and secures sensitive actions like product creation or deletion using token-based authentication.
The API can be integrated with any frontend — React, Vue, or mobile apps.

Features

CRUD operations for products
Token-based authentication (DRF TokenAuth)
Search and filter products
Organized Django project structure
Admin dashboard for managing data
RESTful API responses (JSON format)

 Tech Stack

ComponentTechnologyBackend FrameworkDjango REST FrameworkDatabaseSQLite (default)AuthenticationToken AuthenticationLanguagePython 3API TestingPostman 

Installation & Setup

1. Clone the Repository

git clone https://github.com/yourusername/ecommerce_api.git cd ecommerce_api 

2. Create a Virtual Environment

python -m venv venv venv\Scripts\activate # On Windows # or source venv/bin/activate # On Mac/Linux 

3. Install Dependencies

pip install -r requirements.txt 

4. Run Migrations

python manage.py migrate 

5. Create a Superuser (Admin)

python manage.py createsuperuser 

6. Start the Server

python manage.py runserver 
Your app will run at:
 http://127.0.0.1:8000/

🔗 API Endpoints

MethodEndpointDescriptionAuth 
# Listing Products
1. Method: GET  
2. Endpoint: /api/products/
3. Description: List all products
# Retriving a single product
1. Method: GET
2. Endpoint: /api/products/<id>/
3. Description: Retrieve a single product
# Create a new product
1. Method: POST
2. Endpoint: /api/products/
3. Description: Create a new product
4. Auth Required
# Updating Product Details
1. Method: PUT
2. Endpoint: /api/products/<id>/
3. Description: Update product details
4. Auth Requires
# Deleting a Product
1. Method: DELETE
2. Endpoint: /api/products/<id>/
3. Description: Delete a product
4. Auth Required  

Authentication

The API uses Token Authentication.

Steps:

Register or log in via /api/token/

Copy your token from the response

Add it in Postman under: Key: Authorization Value: Token your_token_here 

Access protected routes (POST, PUT, DELETE)

Example Requests

Create a Product (POST)

{ 
    "name": "Wireless Mouse", 
    "description": "Bluetooth mouse with USB receiver", 
    "price": 85, 
    "category": "Accessories" 
    } 

Update a Product (PUT)

{ 
    "name": "Wireless Mouse", 
    "description": "Rechargeable Bluetooth mouse", 
    "price": 95, 
    "category": "Accessories" 
    } 

Project Structure

ecommerce_api/ │ ├── ecommerce_api/ # Main project settings │ ├── settings.py │ ├── urls.py │ ├── products/ # App for managing products │ ├── models.py │ ├── serializers.py │ ├── views.py │ ├── urls.py │ ├── manage.py ├── requirements.txt └── README.md 

🌱 Future Improvements

Add order and customer management

Implement product reviews & ratings

Add pagination and sorting

Deploy API to PythonAnywhere or Render

👨‍💻 Author

Name: Martinez
Project: E-Commerce Product API
Framework: Django REST Framework
GitHub: Vuvor Martin
