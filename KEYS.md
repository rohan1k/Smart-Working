# Local keys file

This project reads credentials from environment variables. For local development, put those values in a private `.env` file in the repository root.

The real `.env` file must stay private. This repository is public, so anything committed here is public. `.env` is listed in `.gitignore` and must not be committed.

## Setup

1. Copy the template:

   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and set `DJANGO_SECRET_KEY` to a long random value. You can generate one with:

   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

3. Start the project as usual:

   ```bash
   python manage.py runserver
   ```

`bengalore/settings.py` loads `.env` if the file exists, then reads `DJANGO_SECRET_KEY` from the environment. A value already set in the process environment overrides the file.

Do not put real keys in `.env.example`, source files, or commit messages.
