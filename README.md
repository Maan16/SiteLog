# SiteLog

**Snap. Check. Send.** A defect logging web app for road and street works. Engineers take photos of a defect on site; SiteLog fills in the form; the engineer checks it and sends it to the contractor, then follows the repair through to done.

> Status: in development (MVP 1). Started December 2026.

## The problem
Site engineers log defects on phones, outdoors, often in rain and cold and often with no signal, using long forms built for an office desk. Locations go missing, dropdowns are long and incomplete, photo upload is unreliable and records cannot be corrected. Reports are slow and inconsistent.

**SiteLog's idea:** the engineer should not fill the form; they should check it.

## MVP 1 features
- Register with company email, email verification code, password reset by code
- City-wide defect list shared with colleagues; contractors see only their primary nodes
- New defect: many labelled photos, primary node from GPS, AI-suggested defect type with confirmation, contractor suggestion
- Full lifecycle: contractor accepts or rejects, repairs with evidence, engineer accepts or sends back
- Duplicate warning for the same defect type within about 25 m
- Full change history on every defect
- REST API for every feature (ready for a future React Native app)
- Offline quick capture that uploads when signal returns

## Tech stack
Python, Django 5, PostgreSQL, Django REST Framework, HTMX, Bootstrap 5, Docker, GitHub Actions, pytest, Cypress.

## Run it locally
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
Then open http://127.0.0.1:8000. Docker and PostgreSQL come in SITE-79.

## Documentation
- [Architecture](docs/architecture.md)
- [Architecture Decision Records](docs/adr/)
- Daily log: [docs/log.md](docs/log.md) · Learning journal: [docs/learning.md](docs/learning.md)

## How this project is run
Built like a company project: discovery, requirements and user stories, Figma designs, architecture, then two-week sprints in Jira with pull requests, CI and a Definition of Done.
