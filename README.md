# Smart-Working

Smart-Working is a Django web project. The repository description identifies it as Python work from a 2018 smart-city hackathon. The Django project package is named `bengalore`. Comments in the generated settings and URL files refer to Django 1.11.

The site currently serves a single home page. The root URL (`/`) renders `templates/home.html` through the `home` view in `mysite/views.py`. That template's title is "Leanovate", and its heading reads "Welcome to lenovate". Django's admin site is mounted at `/admin/`.

## Structure

```
.
├── .env.example
├── .gitignore
├── KEYS.md
├── README.md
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
- `bengalore/` holds project settings, URL routing, and the WSGI application. `settings.py` loads a private `.env` file from the repository root when that file exists, then reads `DJANGO_SECRET_KEY` from the environment.
- `mysite/` is a Django app. `views.py` defines `home`, which renders `home.html`. `models.py`, `admin.py`, and `tests.py` contain only Django's default starter comments. `apps.py` defines `MysiteConfig`.
- `templates/home.html` is the home page template. `bengalore/settings.py` loads templates from the `templates` directory.
- `db.sqlite3` is the SQLite database configured in settings. It contains Django's built-in auth, admin, contenttypes, and sessions tables.
- `.env.example` is a committed template with a placeholder `DJANGO_SECRET_KEY`. Copy it to `.env` and replace the placeholder before starting the app.
- `.env` is the private local keys file. It is listed in `.gitignore` and is not part of the repository.
- `KEYS.md` documents how to create and protect the local keys file.
- `.gitignore` keeps `.env` and `__pycache__` bytecode out of Git.

`INSTALLED_APPS` lists Django's admin, auth, contenttypes, sessions, messages, and staticfiles apps. The database engine is SQLite. `DEBUG` is enabled.

## Running

Django must be installed and available on the Python path. `manage.py` raises an error if Django cannot be imported.

The app also needs `DJANGO_SECRET_KEY`. `bengalore/settings.py` loads `.env` when that file exists, then reads `DJANGO_SECRET_KEY` from the environment. A value already set in the process environment overrides the file. Startup fails if `DJANGO_SECRET_KEY` is missing.

From the repository root:

1. Copy the template:

   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and set `DJANGO_SECRET_KEY` to a long random value. You can generate one with:

   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

3. Start the project:

   ```bash
   python manage.py runserver
   ```

`.env` must stay private. Do not commit it, and do not put a real key in `.env.example`. `KEYS.md` has the same local keys-file setup.

Then open `http://127.0.0.1:8000/` for the home page and `http://127.0.0.1:8000/admin/` for the Django admin login.
