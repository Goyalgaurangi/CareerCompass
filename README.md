# CareerCompass

A beginner-friendly career exploration web app built with JavaScript, Python Flask and SQLite.

## Features in this starter version
- Browse and search sample careers
- Filter careers by category
- Read career descriptions, skills, education notes and salary context
- Take a simple interest-based career discovery quiz
- View learning roadmaps
- Register, log in, save careers and track roadmap steps

## Run locally (Windows PowerShell)

1. Install Python 3.10 or newer.
2. Open this folder in VS Code.
3. Create a virtual environment:

   ```powershell
   py -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

4. Install packages:

   ```powershell
   pip install -r requirements.txt
   ```

5. Start the app:

   ```powershell
   python app.py
   ```

6. Open http://127.0.0.1:5000 in your browser.

The SQLite database `careercompass.db` is created automatically the first time the app starts.

## Important before public deployment
- Change `app.secret_key` to a long random secret stored in an environment variable.
- Turn off Flask debug mode.
- Add CSRF protection, rate limiting, secure cookie settings and production hosting.
- Verify salary information using current, country-specific sources before publishing it.
- The quiz is a discovery aid, not a scientific or definitive career assessment.
