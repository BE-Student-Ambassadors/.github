# BE Student Ambassadors App Organization Breakdown

BESA builds software systems for booking, operations, automation, and business workflow management for the purposes of Baskin Engineering Student Ambassadors Tour Organization.

This organization contains the core applications, services, APIs, and shared packages used across the BESA platform.

---

## Naming Convention

We use short two-letter codes to keep repositories, branches, services, and documentation clean.

| Code   | Name           | Purpose                                          |
| ------ | -------------- | ------------------------------------------------ |
| **BA** | BESA App       | Customer-facing frontend app                     |
| **BB** | BESA Backend   | Backend/API and core business logic              |
| **BD** | BESA Data      | Database schemas, migrations, and seed data      |

---

## Repository Naming

Repositories should be lowercase and use hyphens.

Recommended format:

```text
besa-<name>
```

Examples:

```text
besa-web
besa-service-backend
...more tbd
```

---

## Branch Naming

Use this branch format:

```text
<type>/<code>/<short-description>
```

Examples:

```text
feature/ba/booking-calendar
feature/bp/availability-engine
feature/bi/admin-booking-view
feature/bx/stripe-webhooks
feature/bs/customer-self-booking

bugfix/ba/mobile-date-picker
bugfix/bp/duplicate-time-slots

hotfix/bs/payment-webhook-failure

release/bs/v1.0.0
```

---

## Branch Types

| Type         | Use                                        |
| ------------ | ------------------------------------------ |
| `feature`    | New feature or capability                  |
| `bugfix`     | Normal bug fix                             |
| `hotfix`     | Urgent production fix                      |
| `release`    | Release preparation                        |
| `chore`      | Setup, tooling, config, cleanup            |
| `refactor`   | Code restructuring without behavior change |
| `docs`       | Documentation changes                      |
| `test`       | Test-only changes                          |
| `migration`  | Database/schema changes                    |
| `experiment` | Temporary research or prototype work       |

---

## Release Naming

System-wide releases should use `BS`.

```text
release-bs-Aug.v1
```

versioning:

```text
vMAJOR.MINOR.PATCH
```

Example:

```text
v1.0.0
```

Meaning:

```text
MAJOR = breaking/system-level changes
MINOR = new features
PATCH = bug fixes
```

---

## Commit Message Style

Use short, clear commit messages.

Recommended format:

```text
<type>: <message>
```

Examples:

```text
feature: add booking calendar
bugfix: fix duplicate time slots
hotfix: patch payment webhook failure
chore: update eslint config
docs: update branch naming guide
migration: add booking status column
```

---

## Pull Request Guidelines

Every pull request should include:

```text
Summary:
- What changed?

Testing:
- How was it tested?

Notes:
- Anything reviewers should know?
```

Example:

```text
Summary:
- Added customer booking calendar
- Connected calendar to availability API

Testing:
- Tested booking flow locally
- Verified unavailable slots are disabled

Notes:
- Payment confirmation is not included in this PR
```

---

## Main Branch Strategy

Default branches:

```text
main      = production-ready code
develop   = active development
staging   = pre-production testing
```

Typical flow:

```text
main
develop
feature/*
bugfix/*
hotfix/*
release/*
```

---

## Environment Naming

Use consistent environment names:

```text
local
development
staging
production
```

Environment variables should be uppercase and grouped by service when useful.

Examples:

```text
BA_PUBLIC_API_URL=
BP_DATABASE_URL=
BP_JWT_SECRET=
BX_WEBHOOK_SECRET=
BW_QUEUE_URL=
```

---

## API Naming

Use versioned API routes.

```text
/api/v1/bookings
/api/v1/customers
/api/v1/services
/api/v1/availability
/api/v1/payments
/api/v1/webhooks
```

Resource names should be lowercase and plural.

Good:

```text
/bookings
/customers
/time-slots
/service-areas
```

Avoid:

```text
/getBooking
/createCustomer
/bookingList
```

---

## Status Naming

Use lowercase snake_case for statuses.

Examples:

```text
draft
pending
confirmed
scheduled
in_progress
completed
cancelled
no_show
rescheduled
payment_pending
payment_failed
```

---

## Goal

Keep the codebase simple, readable, and scalable.

Names should be:

```text
short
clear
consistent
easy to search
easy to understand later
```
# .github
