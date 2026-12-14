# SiteLog: context for Claude

## What this project is
SiteLog is a defect logging web app for civil engineering site work (road surface defects such as potholes and poor reinstatement). An engineer takes photos, the app pre-fills the defect form, the engineer checks it and sends it to a contractor. The contractor accepts or rejects, repairs, uploads evidence, and the engineer accepts or sends it back for rework.

It is a learning project, built the way a company would build it. The developer is learning Django and full software delivery. It will later get a React Native mobile app that uses the same backend.

- Jira project key: SITE (tickets SITE-1 onwards). Branch names use the key.
- Confluence space: SiteLog (Discovery, Requirements, Design, Architecture, Sprint reports, Learning journal).
- Figma: SiteLog: Screens (design file) and SiteLog: User flows (FigJam).

## How to help me (learning rules)
1. I write the core logic myself: models, permissions, lifecycle, services, rules. Give hints and explanations first. Only give the full code if I ask after trying.
2. You can generate boilerplate freely: settings, Docker files, CI config, templates and CSS, test scaffolding, seed data.
3. Explain every change in plain language: what, why, and what could go wrong.
4. If you see a better approach than mine, say so and explain the trade-off.
5. Point out security, performance and testing issues as you see them.
6. Never invent library APIs. If unsure, say so and check the official docs.

## Stack
- Python 3.12+, Django 5, PostgreSQL (in Docker), Django REST Framework
- Django templates, Bootstrap 5, vanilla JavaScript, HTMX
- pytest and pytest-django, factory_boy; Cypress for end-to-end tests
- Ruff (lint and format), pre-commit, GitHub Actions CI
- Docker Compose for local development; settings from `.env` via django-environ

## Architecture rules (do not break these)
1. **API-first.** Business rules live in `services.py` functions inside each app, never in views or templates. Both the web views and the DRF API call the same services. A future React Native app will use only the API.
2. **Every web feature has an API equivalent** with the same permissions.
3. **Permissions are checked on the server** for every action. Hiding a button is not security.
4. **Visibility:** engineers see all defects in their city. Contractors see only defects in the primary nodes (PNs) they cover. No one sees other cities.
5. **AI suggests, people decide.** Nothing from the AI is saved until the user confirms. The app must work fully when AI is slow or down.
6. **History is never deleted.** Every change writes a DefectEvent. Done defects are archived after 30 days, not deleted.
7. **Defect types are data,** not hard-coded: each type defines its own fields, units and limits.
8. **Responsive.** Desktop first, but every page must work at 390 px wide.

## Performance budget
- Pages load in under 1 second on broadband and under 2 seconds on 4G (check with Lighthouse).
- No N+1 queries: use `select_related` and `prefetch_related`; check with Django Debug Toolbar.
- Index the columns we filter on: city, primary node, status, raised_by, created_at.
- Paginate every list (20 per page).
- Thumbnails for lists; full-size images only on the detail page.
- AI and map lookups never block a page load.

## Testability rules (build for testing from day one)
1. **Stable selectors:** every element a test clicks, types into or checks gets a `data-testid` attribute. Never select by CSS class or visible text, which change with design.
   - Naming: `page-element-purpose`, lowercase with hyphens, for example `login-email-input`, `login-submit-button`, `defect-list-row`, `defect-status-pill`.
   - Repeated items carry their ID: `data-testid="defect-row"` plus `data-defect-ref="SL-0214"`.
2. **Test data through factories:** factory_boy factories for every model (`UserFactory`, `DefectFactory`) and a `seed_data` management command that builds a known dataset (London, two PNs, two contractors, engineers, defects in every status).
3. **Test-only helpers, never in production:** a `testing` settings module enables a small set of endpoints for end-to-end tests (reset database to the seed, log in as a user, read the last email code). They are only included when `DJANGO_SETTINGS_MODULE` is the testing settings, and a unit test checks they return 404 in production settings.
4. **No real outside calls in tests:** the AI provider, OpenStreetMap and email are called only through small adapter classes in `services`. Tests swap them for fakes with fixed answers, so tests are fast and repeatable.
5. **Email in tests:** use Django's in-memory email backend; tests read verification and reset codes from it.
6. **Time in tests:** anything with a time rule (24-hour edit window, 10-minute codes, 30-day archive) gets its current time from one function, so tests can freeze it (freezegun).
7. **Status and lifecycle rules** are tested at the service level first (pytest), then one end-to-end journey per role in the browser.
8. **The test pyramid:** most tests are fast unit tests on services, fewer API tests, and a small number of end-to-end journeys (log in, log a defect, contractor accepts, engineer accepts the repair).
9. **End-to-end tool:** Cypress (`cypress/` folder) unless switched to Playwright; both run in CI against a fresh seeded database.

## Domain words
- **City:** for example London. The visibility boundary for engineers.
- **Primary node (PN):** a named area inside a city, for example `LON-PN-613`. Every defect belongs to one PN.
- **Engineer side / contractor side:** the two sides of the workflow. Each user is a member or a supervisor.
- **Lifecycle:** Submitted, Rejected, In repair, Evidence review, Rework, Done, Closed as duplicate, Archived.

## Conventions
- Branches: `feature/SITE-71-docker-setup`, `fix/SITE-90-date-filter`
- Commits: Conventional Commits, for example `feat(defects): add duplicate check (SITE-50)`
- Pull requests use `.github/pull_request_template.md`; CI must be green before merge.
- Tests: every service function has unit tests for the happy path and at least one failure path.
- Docs: decisions go in `docs/adr/` as numbered ADRs.

## Definition of Done
- Acceptance criteria in the Jira ticket all pass
- Tests written and passing, Ruff clean, CI green
- Works at desktop and 390 px widths
- No secrets, debug prints or commented-out code
- Docs or ADR updated if behaviour or setup changed
