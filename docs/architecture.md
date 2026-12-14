# Architecture (draft for SITE-70)

## Overview
SiteLog is one Django application with one PostgreSQL database. Business rules live in service functions. Web pages and the REST API both call those services, so a future React Native app can reuse the whole backend.

```
Browser (desktop or phone)         Future React Native app
        |                                   |
   Web views (templates, HTMX)        REST API (DRF, token auth)
        \                                 /
              Services (business rules)
                        |
        PostgreSQL     File storage     AI provider API     OpenStreetMap APIs
```

## Django apps
| App | Owns |
|---|---|
| `accounts` | User, registration, email codes, login, password reset |
| `places` | City, PrimaryNode |
| `companies` | Company, which PNs a contractor covers |
| `defects` | DefectType, Defect, Photo, DefectEvent, lifecycle services, duplicate check |
| `ai` | Photo to draft, contractor suggestion, spec assistant (later) |
| `api` | DRF routers and serializers (calls the services) |

## Data model (MVP 1)

```mermaid
erDiagram
    CITY ||--o{ PRIMARY_NODE : contains
    CITY ||--o{ USER : "works in"
    COMPANY ||--o{ USER : employs
    COMPANY }o--o{ PRIMARY_NODE : "covers (contractors)"
    PRIMARY_NODE ||--o{ DEFECT : "located in"
    DEFECT_TYPE ||--o{ DEFECT : classifies
    USER ||--o{ DEFECT : raises
    COMPANY ||--o{ DEFECT : "assigned to"
    DEFECT ||--o{ PHOTO : has
    DEFECT ||--o{ DEFECT_EVENT : history
    USER ||--o{ DEFECT_EVENT : "acts in"
    USER ||--o{ EMAIL_CODE : receives

    CITY { int id string name }
    PRIMARY_NODE { int id string code "LON-PN-613" int city_id }
    COMPANY { int id string name string kind "client or contractor" }
    USER { int id string email string full_name date date_of_birth "open decision" int city_id int company_id string side "engineer or contractor" string role "member or supervisor" bool email_verified }
    DEFECT_TYPE { int id string name string category json field_schema }
    DEFECT { int id string ref "SL-0001" int type_id int primary_node_id decimal lat decimal lng string road_name int speed_limit json fields text description string severity string status int raised_by_id int contractor_id int duplicate_of_id datetime submitted_at datetime archived_at }
    PHOTO { int id int defect_id string image string label string kind "defect or evidence" int uploaded_by_id }
    DEFECT_EVENT { int id int defect_id int actor_id string action string from_status string to_status json changes text comment bool ai_suggested datetime created_at }
    EMAIL_CODE { int id int user_id string purpose "verify or reset" string code_hash datetime expires_at datetime used_at }
```

## Key rules
- Engineers see all defects in their city; contractors see only defects in PNs their company covers.
- Status changes happen only through lifecycle services, which check the actor's side and role and write a DefectEvent.
- Email codes are stored hashed, expire after 10 minutes and are single use.
- Contractor suggestion is a rule: the contractor this engineer picked most often for this defect type in this PN.

## Open decisions
- Date of birth: keep, or replace with an "I am 18 or over" confirmation (data minimisation under UK GDPR).
- Which fields are editable after submitting, and until when.
