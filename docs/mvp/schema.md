# MVP 01 database schema

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : places
    SERVICES ||--o{ BOOKINGS : receives

    USERS {
        int id PK
        string email UK
        string full_name
        string password_hash
        string role
        datetime created_at
        datetime updated_at
    }
    SERVICES {
        int id PK
        string name
        string description
        decimal price
        boolean is_active
        datetime created_at
        datetime updated_at
    }
    BOOKINGS {
        int id PK
        int customer_id FK
        int service_id FK
        datetime starts_at
        string details
        string status
        datetime created_at
        datetime updated_at
    }
```

Each booking belongs to one user and one service. Foreign keys restrict deletion of a referenced user or service. Service deactivation preserves historical bookings. Email is unique; role and booking status have database checks; price must be nonnegative. Timestamps use timezone-aware PostgreSQL values.

**Scheduling assumption:** Each service has capacity for one booking at an exact `starts_at` value. A partial unique index blocks two bookings for the same service and instant while either is `PENDING`, `CONFIRMED`, or `IN_PROGRESS`. `COMPLETED` and `CANCELLED` bookings do not occupy that slot. This does not detect appointments whose durations overlap; no duration or staff availability is modeled. Customer cancellation eligibility and status transitions will be enforced in MVP 04.
