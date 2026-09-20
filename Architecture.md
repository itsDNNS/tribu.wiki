# Architecture

This page explains Tribu at a module and runtime-boundary level. For exact request and response schemas, use the live API docs on your instance:

- Swagger UI: `/docs`
- ReDoc: `/redoc`

## Overview

Tribu is a self-hosted family organizer built as a modular monolith. The backend exposes a REST API consumed by a Next.js frontend. The standard deployment runs as a Docker Compose stack.

```text
Frontend (Next.js) -> Backend (FastAPI) -> PostgreSQL
                         |
                         +-> Valkey-compatible cache
```

## Core principles

- **Family isolation:** Household data is scoped to a family.
- **Role-aware access:** Admin, adult, parent, and child flows have different permissions.
- **Self-hosted first:** No required cloud service.
- **Module boundaries:** Each product area has its own router, models, schemas, hooks, and views where practical.
- **Safe shared display:** Wall display mode uses device identity, not a user account.
- **Integration-friendly:** DAV, Home Assistant, webhooks, PATs, and live docs make the system usable in self-hosted stacks.

## Runtime boundaries

| Boundary | Purpose | Notes |
|----------|---------|-------|
| Normal web app | Full logged-in UI | Uses httpOnly auth cookies |
| Display runtime | Read-only wall display | Uses dedicated display tokens, no user-session fallback |
| DAV | Phone calendar/contact sync | Uses Basic Auth with Tribu email and PAT |
| WebSocket | Shopping live sync | HTTP mutations stay source of truth |
| SSE | Notification stream | Real-time notification updates |
| Webhooks | Outbound integration events | Admin-managed endpoints and subscriptions |
| Home Assistant | Sensors, quick capture, automation | Uses PATs and optional webhook receiver |
| Backup system | Database backup and restore | UI, API, setup restore, and documented Compose operations |

## Backend modules

Current backend routers include:

| Module | Main prefix or surface | Purpose |
|--------|------------------------|---------|
| Auth | `/auth/*` | Registration, login, logout, current user, password change |
| Families | `/families/*` | Family members, roles, adult flags |
| Invitations | `/families/*`, public invite routes | Invite-based member onboarding |
| Calendar | `/calendar/*` | Events, recurrence, locations, icons, ICS |
| Birthdays | `/birthdays/*` | Family birthday entries |
| Contacts | `/contacts/*` | Contacts, CSV import, birthday extraction |
| Tasks | `/tasks/*` | Tasks, assignees, recurrence, status |
| Shopping | `/shopping/*` | Lists, items, checked state, templates |
| Shopping WebSocket | `/shopping/ws/*` | Live shopping update broadcasts |
| Dashboard | `/dashboard/*` | Household summary and daily data |
| Activity | `/activity/*` | Household activity feed |
| Quick Capture | `/quick-capture/*` | Inbox notes and conversion flows |
| Setup Checklist | `/setup-checklist/*` | First-week setup progress |
| Household Templates | `/household-templates/*` | Starter templates and household patterns |
| Rewards | `/rewards/*` | Currency, earning rules, catalog, transactions |
| Gifts | `/gifts/*` | Gift ideas and price history |
| Meal Plans | `/meal-plans/*` | Weekly meal planning |
| Recipes | `/recipes/*` | Recipes and ingredients |
| Search | `/search/*` | Cross-module search |
| Notifications | `/notifications/*` | Feed, preferences, SSE, push subscriptions |
| Navigation | `/nav/*` | User navigation order |
| Tokens | `/tokens/*` | Personal Access Tokens |
| Backup | `/admin/backup/*` | Admin backup config, trigger, list, download, delete |
| OIDC Admin | `/admin/oidc/*` | SSO provider config and discovery testing |
| OIDC Auth | `/auth/oidc/*` | SSO login and callback |
| Setup | setup surfaces | First-run restore/setup support |
| Display Admin | `/families/*/displays` | Pairing, revocation, layout config |
| Display Runtime | `/display/*` | Read-only display auth and dashboard data |
| Mobile | `/mobile/*` | Compact daily snapshot for clients |
| Webhooks | `/webhooks/*` | Endpoint subscriptions, test delivery, delivery status |

## Domain model overview

Key persisted entities include:

- users, families, memberships, invitations
- calendar events, calendar subscriptions, birthdays, contacts
- tasks, shopping lists, shopping items, shopping templates
- notification preferences, push subscriptions, notifications, sent logs
- personal access tokens
- display devices
- household activity and quick-capture items
- setup checklist and household templates
- webhook endpoints and deliveries
- rewards, earning rules, reward catalog, reward transactions
- gift ideas and price history
- meal plans and recipes
- OIDC identities and system settings
- audit log and navigation preferences

## Frontend structure

The frontend uses Next.js and React with context, hooks, and view components.

Important user-facing views include:

- Dashboard
- Calendar
- Tasks
- Shopping
- Contacts
- Rewards
- Gifts
- Meal Plans
- Recipes
- Templates
- Weekly Plan
- Activity
- Settings
- Admin sections for invites, backups, SSO, audit log, and displays
- Shared Display dashboard

Settings opens with a four-card overview for appearance and family, date and display, data, and additional settings. Account, navigation, notifications, phone sync, API tokens, webhooks, household notifications, store searches, and data/security or about information remain available as detail pages with back navigation and a section selector. Available sections depend on the user's role and demo mode. Compact dashboard spacing and notification-count visibility are stored in the current browser, not in the family database.

## Authentication and security

| Concern | Implementation |
|---------|----------------|
| Password storage | bcrypt with legacy migration support |
| Session auth | httpOnly cookie with JWT |
| API/testing fallback | Bearer token where supported |
| OIDC | Authorization code flow with PKCE, discovery, nonce/state validation |
| PATs | Personal Access Tokens with scopes |
| Family isolation | Queries filter by family membership |
| Child restrictions | Children have limited write access |
| Display mode | Dedicated display tokens accepted only by display endpoints |
| Secrets | `DATABASE_URL` and `JWT_SECRET` required in real deployments |
| Containers | Non-root backend/frontend containers |

## Integrations

### Phone sync

CalDAV and CardDAV use DAV endpoints and PAT-based Basic Auth. See [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav).

### Home Assistant

The Home Assistant package uses REST sensors, quick capture, and optional webhook automations. See [Home Assistant](Home-Assistant).

### Webhooks

Webhook endpoints subscribe to specific household events and provide delivery status. See [Webhooks](Webhooks).

### Shared Home Display

Display devices use a separate runtime and token boundary. See [Shared Home Display](Shared-Home-Display).

## Deployment

The standard Compose stack contains:

| Service | Image | Notes |
|---------|-------|-------|
| `postgres` | `postgres:16-alpine` | Internal database |
| `valkey` | `valkey/valkey:8-alpine` | Cache, internal only |
| `backend` | `ghcr.io/itsdnns/tribu-backend` | FastAPI service |
| `frontend` | `ghcr.io/itsdnns/tribu-frontend` | Next.js service |

Published backend and frontend images support `linux/amd64` and `linux/arm64`.

## Where to change what

| Change type | Start here |
|-------------|------------|
| Product UI | `frontend/components/` and relevant hooks |
| API behavior | `backend/app/modules/*_router.py` |
| Data model | `backend/app/models.py`, schemas, and Alembic migrations |
| Translations | `frontend/i18n/` |
| Themes | `frontend/themes/` and CSS variables |
| Self-hosting behavior | `docker/`, docs, and relevant backend config |
| Wiki docs | this Wiki repository |

## Related pages

- [Plugin Manifest](Plugin-Manifest)
- [Self-Hosting](Self-Hosting)
- [Webhooks](Webhooks)
- [Shared Home Display](Shared-Home-Display)
- [Contributing](Contributing)
