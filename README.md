# Generic Expense API

This project is a Django REST API for managing expenses, using Django REST Framework's generic views.

## Features

- List all expenses
- Create a new expense
- Retrieve, update, or delete a specific expense
- Combined generic views for flexible API endpoints

## Project Structure

```
genericproject/
    manage.py
    db.sqlite3
    genericapp/
        admin.py
        apps.py
        models.py
        serializers.py
        tests.py
        urls.py
        views.py
        migrations/
    genericproject/
        settings.py
        urls.py
        wsgi.py
        asgi.py
```

## Setup

1. **Install dependencies:**
    ```sh
    pip install django djangorestframework
    ```

2. **Apply migrations:**
    ```sh
    python manage.py migrate
    ```

3. **Run the development server:**
    ```sh
    python manage.py runserver
    ```

## API Endpoints

- `GET /expenses/` — List all expenses
- `POST /expensecreate/` — Create a new expense
- `GET /expense/<id>/` — Retrieve a specific expense
- `PUT /update/<id>/` — Update a specific expense
- `DELETE /destroy/<id>/` — Delete a specific expense

See [genericapp/urls.py](genericapp/urls.py) for all endpoints.

## Models

See [`genericapp.models.Expense`](genericapp/models.py) for the Expense model.

## Admin

You can manage expenses via the Django admin at `/admin/`.

---

**Author:** susanacharya  
**Framework:** Django 5.2.4,
