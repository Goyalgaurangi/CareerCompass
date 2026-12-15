# CareerCompass

**Explore careers. Discover your interests. Build your learning path.**

CareerCompass is a beginner-friendly career exploration web application built with **HTML, CSS, JavaScript, Python (Flask), and SQLite**. It helps students and other career explorers discover different job roles, understand the skills they may need, and organise their next learning steps.

> **Project status:** This is an educational starter project with sample career information. It is not yet a production-ready career counselling platform.

## Features

- **Explore careers:** Browse sample roles across different career fields.
- **Search and filter:** Find careers by name or category.
- **Career details:** Read an introduction, typical work, useful skills, and education notes.
- **Career discovery quiz:** Answer interest-based questions and view suggested career areas.
- **Learning roadmaps:** Follow a simple, step-by-step roadmap for a career.
- **User accounts:** Register, log in, and log out.
- **Save careers:** Keep a list of careers you want to explore further.
- **Learning tracker:** Mark roadmap steps as complete and view your progress on the dashboard.

## Technology used

| Part | Technology | Purpose |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Pages, layout, styling, and browser interactions |
| Backend | Python, Flask | Application routes and server-side logic |
| Database | SQLite | Stores user accounts, careers, saved careers, and learning progress |
| Password security | Werkzeug | Hashes passwords before they are stored |

## Run the project in GitHub Codespaces

1. Open the repository in **GitHub Codespaces**.
2. Open the terminal in VS Code (`Terminal` → `New Terminal`).
3. Check that Python is available:

   ```bash
   python3 --version
   ```

4. Create a virtual environment:

   ```bash
   python3 -m venv venv
   ```

5. Activate the virtual environment:

   ```bash
   source venv/bin/activate
   ```

6. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

7. Start the Flask application:

   ```bash
   python3 app.py
   ```

8. When Codespaces displays a notification that port **5000** is available, select **Open in Browser**. If no notification appears, open the **Ports** tab, find port `5000`, and open its forwarded address.

Keep the terminal running while you use the application. To stop the server, press `Ctrl + C` in the terminal.

## Run the project on your own computer

You need **Python 3.10 or newer**.

### Windows PowerShell

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Then visit <http://127.0.0.1:5000> in your browser.

### macOS or Linux

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

Then visit <http://127.0.0.1:5000> in your browser.

## Project structure

```text
CareerCompass/
├── app.py                  # Flask application, routes, and database setup
├── requirements.txt        # Python package dependencies
├── careercompass.db        # SQLite database (created automatically)
├── templates/              # HTML templates
│   ├── base.html
│   ├── index.html
│   ├── careers.html
│   ├── career_detail.html
│   ├── auth.html
│   ├── dashboard.html
│   ├── quiz.html
│   └── quiz_results.html
└── static/
    ├── app.js              # Frontend JavaScript
    └── style.css           # Application styles
```

## Database

The app uses SQLite. On its first run, it creates `careercompass.db` in the project folder and adds the sample career records. User registrations, saved careers, and roadmap progress are stored in this database.

If you want to start with a fresh database during development, stop the app and delete `careercompass.db`. The app will create a new one the next time it starts. **This permanently removes the accounts and progress stored in that local database.**

## Troubleshooting

### `python3: command not found`

Check whether Python is installed in the Codespace. Try:

```bash
python --version
```

If neither command works, check the Codespace's Python setup before continuing.

### `No module named flask`

Make sure the virtual environment is activated, then run:

```bash
pip install -r requirements.txt
```

### `venv` creation fails

Try installing the virtual-environment package in the Codespace:

```bash
sudo apt update
sudo apt install python3-venv
```

Then repeat the virtual-environment creation command.

### The website does not open

- Confirm that `python3 app.py` is still running.
- Open the **Ports** tab in Codespaces.
- Check that port `5000` is forwarded and open its address.
- Read the terminal output for any Python error messages.

## Notes and limitations

- The included career records and roadmaps are **sample content**. Review and expand them before using the app for real career decisions.
- Salary information is placeholder guidance and should not be treated as verified salary data. Add reliable, up-to-date sources and specify the country, currency, experience level, and date before publishing salary figures.
- The quiz is a simple interest-discovery activity, not a scientific test or a definitive recommendation. Use its results as a starting point for further research.
- Career requirements differ by country, employer, and education system. Verify entry requirements using current and trustworthy sources.

## Before deploying publicly

This starter app is intended for learning and local development. Before making it public:

- Replace the development secret key with a strong secret stored in an environment variable.
- Disable Flask debug mode.
- Add CSRF protection and appropriate login rate limits.
- Configure secure session-cookie settings and HTTPS.
- Use a production-ready server and hosting setup.
- Review privacy, data-retention, and account-deletion practices.
- Verify all career, education, and salary information with trustworthy sources.

## Future improvements

- Add more career fields and country-specific career information.
- Add trusted sources and regularly updated salary and job-market information.
- Improve the quiz with more questions and clearer explanations of recommendations.
- Allow users to customise roadmaps and set learning goals.
- Add progress charts, reminders, and links to learning resources.

## License

No license has been added yet. Add a `LICENSE` file before allowing others to reuse or distribute this project.
