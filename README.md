# Hireverse

Placement & recruitment management platform (Django project).

This repository contains a Django application for managing colleges, companies, students, placement rounds, quizzes, and communication tools used by training & placement cells and companies.

Quick start

1. Create a virtual environment and activate it:

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. Install dependencies (add your requirements if needed):

   ```powershell
   pip install -r requirements.txt
   ```

3. Apply migrations and run the dev server:

   ```powershell
   python manage.py migrate
   python manage.py runserver
   ```

Notes
- `api_key` and `db.sqlite3` are ignored by `.gitignore` to avoid leaking secrets.
- Consider adding a `requirements.txt` and a license file.

Contributions
- Open an issue or submit a pull request.

