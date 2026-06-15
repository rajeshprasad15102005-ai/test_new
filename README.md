# Online Examination System (Django)

Minimal online exam system using Django, SQLite, Bootstrap 5.

Quick start:

1. Create and activate a virtualenv with Python 3.10+
2. Install dependencies: `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and update values as needed
4. Run migrations: `python manage.py migrate`
5. Create superuser: `python manage.py createsuperuser`
6. Run server: `python manage.py runserver`

Then visit http://127.0.0.1:8000/ to view the app and /admin for admin.

Using `.env`
1. Copy `.env.example` to `.env`.
2. Update `SECRET_KEY` and any environment values you need.
3. Start the app normally; settings are loaded automatically from `.env`.

Developer setup
1. Create and activate a Python virtual environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and set `SECRET_KEY`, `DEBUG`, and any rate-limit values.
4. Run `python manage.py migrate` and `python manage.py createsuperuser`.
5. Start the development server with `python manage.py runserver`.

Environment and security
- Keep `.env` out of source control; a `.gitignore` file is included to ignore `.env`, `db.sqlite3`, `__pycache__/`, and other runtime artifacts.
- Use a strong `SECRET_KEY` in `.env` before deploying.
- For production, set `DEBUG=False` and configure `ALLOWED_HOSTS` in `.env`.

Admin bulk group assignment
- In the Django admin Users list you can now select users and use the actions to "Assign selected users to group 'Teacher'" or "Assign selected users to group 'Student'" and corresponding remove actions.

AJAX endpoint rate limiting
- The async user picker (`/admin/ajax-users/`) is rate-limited server-side to protect the server from abusive query volumes.
- Limits are tiered:
  - anonymous clients: 10 requests per minute
  - authenticated users: 30 requests per minute
  - staff users: 60 requests per minute
- Configure limits with environment variables:
  - `AJAX_USER_PICKER_RATE_LIMIT_ANON`
  - `AJAX_USER_PICKER_RATE_LIMIT_AUTH`
  - `AJAX_USER_PICKER_RATE_LIMIT_STAFF`
  - `AJAX_USER_PICKER_RATE_WINDOW_SECONDS`
- A `.env.example` file is included at the project root to show the default environment variables and settings.
- The project loads `.env` automatically from the project root using `python-dotenv`, so you can set `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, and rate-limit variables there.
