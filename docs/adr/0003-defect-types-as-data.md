# ADR 0003: Defect types stored as data

- Status: Accepted
- Date: 2026-12-14

## Context
There are thousands of possible defect types, each with different fields (a pothole has depth and size; a poor reinstatement has a defect kind and a height difference). MVP 1 builds only two, but more must be easy to add.

## Decision
Store each DefectType in the database with a `field_schema` (JSON) describing its fields, units and limits. The form and validation are built from the schema. Each defect stores its values in a `fields` JSON column, validated against its type's schema.

## Consequences
- Adding a defect type is a data change in the admin, not a code change.
- Validation must be written carefully and tested, because the database does not enforce JSON shapes.
- Filtering on a type-specific field is harder; common fields (status, PN, severity) stay as real columns.

## Alternatives considered
- One model per defect type: rejected, means code changes and migrations for every new type.
