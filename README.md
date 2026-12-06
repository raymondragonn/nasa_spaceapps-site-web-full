# NASA Space Apps Hackathon

Starting point of a team project for the NASA Space Apps Challenge hackathon: a Django site set up with a Bootstrap 5 admin/landing template ("Scifi") as the base for the team's web app.

**Category:** Personal · NASA Space Apps Challenge hackathon project
**Status:** Prototype (initial scaffold)
**Stack:** Python · Django 5.0 · SQLite · Bootstrap 5 · esbuild

## What is in the repo

- Django project `scifi` with one app (`app`) and SQLite database
- Template pages (dashboards, charts, tables, forms, landing) routed through `app/urls.py`
- Front-end assets bundled with esbuild from the npm dependencies

## Getting started

Requirements: Python 3.12 and Node.js.

Set the `DJANGO_SECRET_KEY` environment variable before running the server.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
npm install
npm run build
python manage.py runserver
```

## Credits

Team project. Original repository: [Scurvybelt/NasaHackthon](https://github.com/Scurvybelt/NasaHackthon).
