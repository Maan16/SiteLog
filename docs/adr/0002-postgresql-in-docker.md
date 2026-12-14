# ADR 0002: PostgreSQL from day one, run in Docker

- Status: Accepted
- Date: 2026-12-14

## Context
Django defaults to SQLite. Production apps almost always use PostgreSQL, and later features need it (pgvector for the spec assistant, better concurrency).

## Decision
Use PostgreSQL in development, CI and production. Run it locally with Docker Compose so every machine has the same version.

## Consequences
- Development behaves like production; no surprises on deploy.
- Learning Docker is required from the first task.

## Alternatives considered
- SQLite in development: rejected, hides real database behaviour and blocks pgvector.
