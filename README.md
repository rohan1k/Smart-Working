# Smart-Working

Smart-Working is a Django web project. The repository description identifies it as Python work from a 2018 smart-city hackathon. The Django project package is named `bengalore`. Comments in the generated settings and URL files refer to Django 1.11.

The site currently serves a single home page. The root URL (`/`) renders `templates/home.html` through the `home` view in `mysite/views.py`. That template's title is "Leanovate", and its heading reads "Welcome to lenovate". Django's admin site is mounted at `/admin/`.

## Structure

```
.
├── manage.py
├── db.sqlite3
├── bengalore/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── mysite/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── views.py
│   └── migrations/
│       └── __init__.py
└── templates/
    └── home.html
```

- `manage.py` is the Django command-line entry point. It uses the `bengalore.settings` settings module.
- `bengalore/` holds project settings, URL routing, and the WSGI application.
- `mysite/` is a Django app. `views.py` defines `home`, which renders `home.html`. `models.py`, `admin.py`, and `tests.py` contain only Django's default starter comments. `apps.py` defines `MysiteConfig`.
- `templates/home.html` is the home page template. `bengalore/settings.py` loads templates from the `templates` directory.
- `db.sqlite3` is the SQLite database configured in settings. It contains Django's built-in auth, admin, contenttypes, and sessions tables.

`INSTALLED_APPS` lists Django's admin, auth, contenttypes, sessions, messages, and staticfiles apps. The database engine is SQLite. `DEBUG` is enabled.

The repository also includes `__pycache__` bytecode compiled with CPython 3.6.

## Running

Django must be installed and available on the Python path. `manage.py` raises an error if Django cannot be imported.

From the repository root:

```bash
python manage.py runserver
```

Then open `http://127.0.0.1:8000/` for the home page and `http://127.0.0.1:8000/admin/` for the Django admin login.
