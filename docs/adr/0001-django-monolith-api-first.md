# ADR 0001: Django monolith, API-first, with a services layer

- Status: Accepted
- Date: 2026-12-14

## Context
One developer, six months, learning Django. The web app comes first, and a React Native mobile app is planned later.

## Decision
Build one Django application. Put business rules in service functions. Server-rendered pages (templates and HTMX) and a Django REST Framework API both call the same services. Every web feature gets an API equivalent.

## Consequences
- Fast to build and deploy; one codebase to learn.
- The future mobile app reuses the backend and only adds screens.
- Discipline needed: no business logic in views or templates.

## Alternatives considered
- React or another single-page app front end with a Django API: rejected for now, doubles the learning load.
- Microservices: rejected, far too much operational overhead for an MVP.
