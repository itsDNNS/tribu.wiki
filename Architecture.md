# Architecture

This page explains Tribu at a module and runtime-boundary level. For exact request and response schemas, use the backend's live API documentation:

- Swagger UI: `/docs`
- ReDoc: `/redoc`
- OpenAPI schema: `/openapi.json`

These are backend paths. With the reference Compose file they are not reachable through the public frontend; [Self-Hosting: API documentation](Self-Hosting#api-documentation) shows how to open them through an SSH tunnel.

## Overview

Tribu is a self-hosted family organizer built as a modular monolith. The backend exposes a REST API consumed by a Next.js frontend. The standard deployment runs as a Docker Compose stack.

```text
Browser -> Frontend (Next.js) -> Backend (FastAPI, 1-2 workers) -> PostgreSQL
                                         |
                                         +-> Valkey (cache, rate limits, live shopping relay)
```

The frontend proxies API, live shopping, DAV, and SSO callback requests to the backend and renders the e-ink display picture itself.

## Core principles

- **Family isolation:** Household data is scoped to a family. The web app ignores late responses from a family you switched away from.
- **Role-aware access:** Instance admin, family admin, adult, and child flows have different permissions. The backend enforces them.
- **Self-hosted first:** No required cloud service. Optional outbound calls are listed under [Outbound requests](#outbound-requests).
- **Module boundaries:** Each product area has its own router, models, schemas, hooks, and views where practical.
- **Safe shared display:** Wall display mode uses device identity, not a user account.
- **Integration-friendly:** DAV, Home Assistant, webhooks, PATs, the MCP endpoint, and the backend's API documentation make the system usable in self-hosted stacks.

## Runtime boundaries

| Boundary | Purpose | Notes |
|----------|---------|-------|
| Normal web app | Full logged-in UI | httpOnly access and refresh cookies |
| Display runtime | Read-only wall display | Dedicated display tokens, no user-session fallback |
| E-ink picture | PNG of the display stage for frames without a browser | Rendered by the frontend at `/display/image.png` with a display token |
| DAV | Phone calendar, contact, and task sync | Basic Auth with Tribu email and PAT; sync tokens for incremental sync |
| WebSocket | Shopping live sync | `/ws/shopping/{list_id}`; HTTP mutations stay the source of truth; relayed between workers through Valkey |
| SSE | Notification stream | Real-time notification updates |
| Push actions | Reminder buttons | Signed, short-lived action tokens, no session needed |
| Webhooks | Outbound integration events | Adult-managed endpoints and subscriptions |
| Home Assistant | Sensors, quick capture, automation | PATs and optional webhook receiver |
| MCP | AI assistants, local models first | `/mcp` (`/api/mcp` through the frontend), PAT only, stateless JSON over `POST` |
| Backup system | Database backup and restore | UI, API, setup restore, and documented Compose operations |

## Backend processes

With Valkey configured, the backend runs two uvicorn workers. Scheduled jobs (reminders, backups, calendar feed refreshes, the hourly cleanup of read and expired notifications) run in exactly one worker, chosen through a lock; another worker takes over if it stops. Request rate limits and shopping live events are shared through Valkey. `TRIBU_WORKERS` overrides the number of workers.

Each process records a heartbeat in the database. Processes that stop without shutting down are counted as crashes and shown under **Manage your family → System**.

## Backend modules

Current backend routers include:

| Module | Main prefix or surface | Purpose |
|--------|------------------------|---------|
| Auth | `/auth/*` | Registration, login, refresh, logout, current user, password change |
| Families | `/families/*` | Members, roles, adult flags, family areas, shopping category switch, weather place |
| Invitations | `/families/*`, public invite routes | Invite-based member onboarding |
| Calendar | `/calendar/*` | Events, recurrence and changed occurrences, locations, icons, ICS import, export, and feed subscriptions, per-user reminder mutes (`PUT`/`DELETE /calendar/events/{id}/reminder-mute`, scope `calendar:write`, also offered over MCP) |
| Birthdays | `/birthdays/*` | Birthday index derived from contacts and member profiles |
| Contacts | `/contacts/*` | Contacts with birthdays, CSV import, duplicates, member links |
| Tasks | `/tasks/*` | Tasks, assignees, recurrence, status |
| Shopping | `/shopping/*` | Lists, items, trips and shopper presence, categories, templates, store links |
| Shopping WebSocket | `/ws/shopping/{list_id}` | Live shopping update broadcasts |
| Dashboard | `/dashboard/*` | Household summary used by Home Assistant and clients |
| Activity | `/activity/*` | Household activity feed |
| Quick Capture | `/quick-capture/*` | Inbox notes, children's suggestions, and conversion |
| Setup Checklist | `/setup-checklist/*` | First-week setup progress |
| Household Templates | `/household-templates/*` | Starter templates and household patterns |
| Rewards | `/rewards/*` | Stars, earning rules, wishes, goals, family goals, praise, transactions |
| Gifts | `/gifts/*` | Ideas, wishes, occasions, budgets, link previews |
| Meal Plans | `/meal-plans/*` | Weekly meal planning and ingredient handoff |
| Recipes | `/recipes/*` | Recipes, ingredients, and import from a link |
| School Timetables | `/school-timetables/*` | Periods, lessons, and assigned children. Adults manage family timetables; children can read only their own assigned plans and cannot see who else shares them |
| Search | `/search/*` | Cross-module search |
| Notifications | `/notifications/*` | Feed, delete all (`DELETE /notifications`, optionally `up_to_id` and `user_id`), preferences, SSE, push subscriptions, reminder actions |
| Notification Destinations | `/notification-destinations/*` | Apprise destinations for household notifications |
| Navigation | `/nav/*` | Page order within the navigation areas, and UI preferences such as language |
| Tokens | `/tokens/*` | Personal Access Tokens |
| Backup | `/admin/backup/*` | Backup config, trigger, list, download, delete |
| System | `/admin/system/*` | Server health for the instance admin |
| Admin Settings | `/admin/settings/*` | Instance settings such as the base URL |
| OIDC Admin | `/admin/oidc/*` | SSO provider config and discovery testing |
| OIDC Auth | `/auth/oidc/*` | SSO login and callback |
| Setup | `/setup/*` | First-run restore and setup support |
| Display Admin | `/families/{family_id}/display-devices` | Pairing, revocation, display configuration |
| Display Runtime | `/display/*` | Read-only display auth and dashboard data |
| Mobile | `/mobile/*` | Compact daily snapshot for clients |
| Webhooks | `/webhooks/*` | Endpoint subscriptions, test delivery, delivery status |
| MCP | `/mcp` | Model Context Protocol gateway with four tools over the REST operations a PAT may use |
| DAV | `/dav`, `/.well-known/caldav`, `/.well-known/carddav` | CalDAV and CardDAV, stored in PostgreSQL |
| Health | `/health` | Container health check and service info |

The former dashboard layout endpoints were removed in September 2026.

## Domain model overview

Key persisted entities include:

- users, families (with hidden areas and the shopping category switch), memberships, invitations
- calendar events (with changed occurrences and the event data DAV clients add), calendar subscriptions
- contacts with birthdays, the derived birthday index, contact duplicate and member link dismissals
- tasks, shopping lists (with shopper presence), shopping items (with their recipe or meal source), shopping templates, store links
- notification preferences, push subscriptions, notifications (with read time and expiry), sent logs, reminder snoozes, event reminder mutes
- personal access tokens
- display devices and the family weather place
- household activity and quick-capture items, including children's suggestions
- setup checklist and household templates
- webhook endpoints and deliveries
- reward currency, earning rules, wishes and family goals, transactions, praise
- gift ideas and wishes, price history, budgets
- meal plans, recipes, school timetables
- OIDC identities and system settings
- DAV sync snapshots
- backend process runs for crash detection
- audit log and navigation order

Profile pictures and shopping photos are stored as WebP of at most 1024 px without metadata, with 192 px and 512 px profile sizes derived from them.

## Frontend structure

The frontend uses Next.js and React with context, hooks, and view components.

Navigation groups the views into four areas (`frontend/lib/navigation.js`):

- **Today**: Today, with a separate view for children
- **Plan**: Calendar, Meal plan, Recipes, School timetables, Week at a glance
- **Lists**: Shopping, Tasks, Templates
- **Family**: the family hub, Contacts, Rewards, Gifts; Activity opens from the hub

Settings, **Manage your family** (admin), and notifications open from the header. The shared display has its own page (`/display`) and its own app manifest.

Settings are grouped by level: this device (stored in the browser), my account, and the family. See [Settings and Administration](Settings-and-Administration).

Some rules are described by case files with expected results, so tests and any other client can be checked against the same cases: the Today timeline (`lib/today/todayCases.json`), the capture parser (`lib/capture/captureCases.json`), the family hub (`lib/family/familyCases.json`), and activity sentences (`lib/activity/activityCases.json`).

Design tokens live in `frontend/design/tokens.json`; `npm run tokens:generate` writes `styles/tokens.css`, and tests check that both match and that text roles meet WCAG AA contrast. See [Design and Frontend Guidelines](Design-and-Frontend-Guidelines) for tokens, themes, layout, and accessibility rules.

## Authentication and security

| Concern | Implementation |
|---------|----------------|
| Password storage | bcrypt with legacy migration support |
| Session auth | httpOnly access cookie with JWT, plus a revocable refresh cookie |
| API/testing fallback | Bearer token where supported |
| OIDC | Authorization code flow with PKCE, discovery, nonce/state validation |
| PATs | Personal Access Tokens with scopes |
| Family isolation | Queries filter by family membership |
| Child restrictions | Children have limited write access; they suggest instead of creating |
| Instance admin | The first registered owner account; required for backups, SSO, system health, and instance settings |
| Display mode | Dedicated display tokens accepted only by display endpoints |
| Push actions | Action tokens signed with a key derived from `JWT_SECRET`, valid for two days, retired by signing out everywhere |
| Secrets | `DATABASE_URL` and `JWT_SECRET` required in real deployments |
| Containers | Non-root frontend container; backend drops privileges where supported |

## Outbound requests

Tribu calls outside services only for features you turn on:

- calendar feed subscriptions you add
- recipe imports and gift link previews, fetched by the server with the feed rules: http and https only, public addresses unless `SUBSCRIPTIONS_ALLOW_PRIVATE_NETWORKS` is set, size and time limits
- weather from Open-Meteo, when a family admin chooses a place for displays
- browser push services, notification destinations, and webhooks you configure

## Integrations

### Phone sync

CalDAV and CardDAV use DAV endpoints and PAT-based Basic Auth. See [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav).

### Home Assistant

The Home Assistant package uses REST sensors, quick capture, and optional webhook automations. See [Home Assistant](Home-Assistant).

### Webhooks

Webhook endpoints subscribe to specific household events and provide delivery status. See [Webhooks](Webhooks).

### AI assistants (MCP)

The MCP endpoint offers four tools (`whoami`, `list_operations`, `describe_operation`, `call_operation`) instead of one tool per route. The operation list is built from the app's own OpenAPI schema; only PAT-authenticated JSON routes with one scope and not on a denylist are offered. `call_operation` sends the request to the same app in-process with the caller's token, so scopes, family checks, roles, validation, and rate limits apply unchanged. See [AI Assistants (MCP)](AI-Assistants-%28MCP%29).

### Shared Home Display

Display devices use a separate runtime and token boundary. See [Shared Home Display](Shared-Home-Display).

## Deployment

The standard Compose stack contains:

| Service | Image | Notes |
|---------|-------|-------|
| `postgres` | `postgres:16-alpine` | Internal database |
| `valkey` | `valkey/valkey:8-alpine` | Cache, rate limits, live shopping relay; internal only |
| `backend` | `ghcr.io/itsdnns/tribu-backend` | FastAPI service, health check at `/health`, not published by default |
| `frontend` | `ghcr.io/itsdnns/tribu-frontend` | Next.js service on port 3000 |

Published backend and frontend images support `linux/amd64` and `linux/arm64` and use the tags `latest`, `stable`, and `vYYYY-MM-DD`. See [Self-Hosting: Image tags](Self-Hosting#image-tags).

## Where to change what

| Change type | Start here |
|-------------|------------|
| Product UI | `frontend/components/` and relevant hooks |
| Navigation areas | `frontend/lib/navigation.js` |
| API behavior | `backend/app/modules/*_router.py` |
| Data model | `backend/app/models.py`, schemas, and Alembic migrations |
| Translations | `frontend/i18n/*.json` (24 languages) |
| Design tokens and themes | `frontend/design/tokens.json`, `frontend/lib/themes.js` |
| Self-hosting behavior | `docker/`, docs, and relevant backend config |
| Wiki docs | this Wiki repository |

## Related pages

- [Design and Frontend Guidelines](Design-and-Frontend-Guidelines)
- [Plugin Manifest](Plugin-Manifest)
- [Self-Hosting](Self-Hosting)
- [Webhooks](Webhooks)
- [Shared Home Display](Shared-Home-Display)
- [Contributing](Contributing)
