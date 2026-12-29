# Python framework roadmap

My first steps with Python web frameworks, in the order I took them: three small REST APIs, first with FastAPI, then Django, then FastAPI again.

| Step | Folder | Built with | When | What it does |
|---|---|---|---|---|
| 1 | [`01-fastapi-customers`](01-fastapi-customers) | FastAPI, SQLAlchemy, SQLite | Oct 2024 | Customers, products, orders and payments |
| 2 | [`02-django-customers`](02-django-customers) | Django, Django REST framework, SQLite | Nov 2024 | Customers, products and orders, with the Django admin |
| 3 | [`03-fastapi-movies`](03-fastapi-movies) | FastAPI, SQLAlchemy, SQLite | Dec 2024 | Users, movies, reviews and bookings |

Each folder is a separate app. Its database is created on your machine and is not in the repo.

## Run them

Start each one from the root of the repo, in its own virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 1. Customers with FastAPI

```bash
cd 01-fastapi-customers
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Open <http://localhost:8000/docs>. Ready-made requests are in `api.http`.

### 2. Customers with Django

```bash
cd 02-django-customers
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # only for /admin
python manage.py runserver
```

Open <http://localhost:8000/api/customer/> or <http://localhost:8000/api/products/>.

Not finished: creating an order and listing a customer's orders return an error.

### 3. Movies with FastAPI

```bash
cd 03-fastapi-movies
pip install fastapi uvicorn sqlalchemy sqlmodel
uvicorn main:app --reload --port 8000
```

Open <http://localhost:8000/docs>. The goals of the exercise are in `goals.txt` (in Greek), and `extra.py` is a small test with SQLModel.

Not finished: the Docker files in `config/` need a `requirements.txt` that is not there yet.
