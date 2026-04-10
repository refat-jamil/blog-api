# Blog API

A RESTful API built with Django REST Framework featuring JWT authentication.

## Features

- JWT Authentication (login, token refresh)
- Blog Post CRUD (Create, Read, Update, Delete)
- Category management
- Comment system
- Author-only edit/delete permission
- Search posts by title and content

## Tech Stack

- Python 3.12
- Django 6.0
- Django REST Framework
- SimpleJWT
- PostgreSQL

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/token/` | Get JWT token |
| POST | `/api/token/refresh/` | Refresh token |
| GET | `/api/posts/` | List all posts |
| POST | `/api/posts/` | Create a post |
| GET | `/api/posts/{id}/` | Get single post |
| PUT | `/api/posts/{id}/` | Update a post |
| DELETE | `/api/posts/{id}/` | Delete a post |
| GET | `/api/posts/{id}/comments/` | Get post comments |

## Setup

```bash
git clone https://github.com/<username>/blog-api.git
cd blog-api
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Environment Variables

Create a `.env` file:
```
SECRET_KEY=your_secret_key
DEBUG=True
DATABASE_URL=your_database_url
```