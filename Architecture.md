# Architecture

## Overview

Tribu is a self-hosted family organizer built as a modular monolith. The backend exposes a RESTful API consumed by a Next.js frontend. Everything runs as a Docker Compose stack.

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   Frontend   │────▶│   Backend    │────▶│  PostgreSQL   │
│   Next.js    │     │   FastAPI    │     │              │
└─────────────┘     └──────┬───────┘     └──────────────┘
                           │
                    ┌──────▼───────┐
                    │   Valkey     │
                    │  (prepared)  │
                    └──────────────┘
```

## Core Principles

- **Modular by design**: Each feature (calendar, contacts, birthdays, ...) is an isolated module with its own router, models, and schemas. Changes to one module do not affect others.
- **Plugin manifests**: Every module, theme, and language pack declares itself through a `plugin.manifest.json`, enabling future dynamic registration and a plugin marketplace.
- **Family isolation**: All data is scoped to a family. Users can belong to multiple families. Role-based access controls who can read and write.
- **Self-hosted first**: No required cloud services. Tribu runs on hardware you control.

## Backend

**Framework**: FastAPI with SQLAlchemy ORM

### Module Structure

```
backend/
├── alembic/                # Database migrations (Alembic)
│   ├── env.py
│   └── versions/
│       ├── 0001_initial_schema.py
│       ├── 0002_add_is_adult_and_profile_image.py
│       ├── 0003_add_personal_access_tokens.py
│       ├── 0004_add_shopping_lists.py
│       ├── 0005_add_calendar_recurrence.py
│       ├── 0006_add_system_settings.py
│       ├── 0007_add_notifications.py
│       ├── 0008_add_nav_order.py
│       ├── 0009_add_must_change_password.py
│       ├── ...
│       ├── 0030_add_oidc_support.py
│       ├── 0040_add_household_activity.py
│       ├── 0044_add_webhooks.py
│       ├── 0046_add_dashboard_layout_preference.py
│       ├── 0047_add_push_categories.py
│       └── 0048_add_calendar_event_icon.py
└── app/
    ├── main.py              # App factory, auth routes, rate limiting, module registration
    ├── models.py            # SQLAlchemy models
    ├── schemas.py           # Pydantic schemas (with input validation)
    ├── security.py          # JWT (PyJWT), bcrypt hashing, legacy hash migration, PAT generation, temp passwords
    ├── database.py          # Engine, session factory (requires DATABASE_URL)
    ├── core/
    │   ├── deps.py          # Shared dependencies (current_user, get_db, family checks, ensure_adult)
    │   ├── scopes.py        # PAT scope validation (require_scope, has_scope)
    │   ├── oidc.py          # OIDC config, PKCE helpers, discovery, token verification
    │   ├── oidc_presets.py  # Authentik, Zitadel, Keycloak, generic provider metadata
    │   ├── scheduler.py     # APScheduler jobs (backups, notification checks)
    │   ├── utils.py         # Shared helpers like BASE_URL resolution
    │   ├── ws_manager.py    # WebSocket ConnectionManager (in-memory)
    │   └── ws_broadcast.py  # Fire-and-forget broadcast via asyncio
    └── modules/
        ├── oidc_router.py       # Admin OIDC config, presets, discovery testing
        ├── oidc_auth_router.py  # Public OIDC login + callback flow
        ├── calendar_router.py
        ├── birthdays_router.py
        ├── contacts_router.py
        ├── tasks_router.py
        ├── shopping_router.py
        ├── dashboard_router.py
        ├── families_router.py
        ├── tokens_router.py   # Personal Access Token CRUD
        ├── notifications_router.py  # Notification feed, preferences, SSE stream
        ├── rewards_router.py        # Reward rules, catalog, transactions
        └── shopping_ws.py           # WebSocket endpoint for real-time shopping sync
```

### Domain Model

```
User ──┬── Membership ──── Family
       │       │                │
       │       ├── role         ├── CalendarEvent
       │       └── is_adult     ├── Birthday
       │                        ├── Contact
       ├── OidcIdentity         ├── Invitation
       ├── PersonalAccessToken  ├── Task (optional assignee, recurring)
       │   ├── scopes           ├── ShoppingList
       │   └── expires_at       │   └── ShoppingItem
       │                        ├── Notification
       │                        ├── HouseholdActivity
       │                        ├── QuickCaptureItem
       │                        ├── WebhookEndpoint
       ├── NotificationPreference  ├── RewardRule
       ├── NotificationSentLog     ├── RewardCatalogItem
       │                           └── RewardTransaction
       └── (created_by on events, tasks, lists)
```

- First user to register becomes **admin** and **is_adult** automatically
- Admins can create family members with temporary passwords (`must_change_password` flag forces password change on first login)
- Users can also sign in through OIDC. External identities are linked per `(issuer, subject)` and can be matched to existing Tribu users by verified email.
- Calendar events, birthdays, contacts, tasks, shopping lists, quick-capture items, household activity, display devices, and webhooks are always scoped to exactly one family
- Personal Access Tokens are user-scoped (not family-scoped) with granular permission scopes

### Security

| Concern | Implementation |
|---------|---------------|
| Password storage | bcrypt (min 8 characters, legacy PBKDF2-SHA256 auto-migrated on login, nullable for SSO-only accounts) |
| Auth | httpOnly session cookie (JWT HS256), Bearer fallback for API testing, optional OIDC login via authorization code flow + PKCE |
| OIDC hardening | Discovery issuer cross-check, redirect rejection, 1 MB response cap, asymmetric-only ID token algorithms, nonce + state validation |
| Rate limiting | 10/min register, 20/min login, 10/min invite registration (slowapi) |
| Authorization | Role check per family membership, `ensure_adult()` on write endpoints |
| Child restrictions | Children (non-adult members) get 403 on create/edit/delete, can toggle task status and shopping checked |
| Data isolation | All queries filtered by family_id |
| CORS | Restricted to localhost and LAN IPs (regex pattern) |
| Environment | `DATABASE_URL` and `JWT_SECRET` required, no fallback defaults |
| CSV import | 500 row limit, month/day range checks, email format validation |
| PAT scopes | `require_scope()` dependency on all module endpoints |
| Cookie security | `SECURE_COOKIES` env var controls Secure flag (enable behind TLS) |

### Environment Variables

The backend requires the following environment variables and will not start without them:

- `DATABASE_URL`: PostgreSQL connection string
- `JWT_SECRET`: Secret key for JWT signing

Optional:
- `JWT_EXPIRE_HOURS`: Token expiration (default: 24)
- `REDIS_URL`: Valkey-compatible cache connection string override
- `SECURE_COOKIES`: Set to `true` when behind TLS reverse proxy (default: `false`)
- `BASE_URL`: Public instance URL for push payloads and absolute links
- `ALLOW_OPEN_REGISTRATION`: Public registration toggle after setup
- `SETUP_RESTORE_TOKEN` / `SETUP_RESTORE_MAX_BYTES`: guarded setup restore configuration
- `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_CLAIMS_EMAIL`: optional browser push configuration

## Frontend

**Framework**: Next.js 16 (Turbopack), React 19

### Architecture

The frontend uses a Context + Hooks + Views pattern:

- **AppContext** (`contexts/AppContext.js`): Central state management for auth, family data, theme, and demo mode. All data flows through a single React Context.
- **Hooks** (`hooks/`): Encapsulate UI-local state and form logic. `useCalendar` manages calendar navigation, event forms, and computed month cells. `useTasks` manages task filters, form state, and filtered task lists. `useShopping` manages list selection, item CRUD, and checked-state toggling. `useRewards` manages reward rules, catalog, and transactions.
- **Views** (`components/`): Pure rendering components that consume context and hooks. Each view handles one screen (Dashboard, Calendar, Tasks, Shopping, Contacts, Rewards, Settings).

### Key Components

| Component | Description |
|-----------|-------------|
| AppShell | Sidebar with brand, family switcher, nav items with badges, user area. Mobile: floating bottom nav pill + header. |
| AuthPage | Login/register forms with glass card styling, demo mode entry, OIDC button, and callback error handling. |
| DashboardView | Content-first bento grid with customizable module order, quick capture, activity feed entry points, events, tasks, birthdays, and family stats. |
| CalendarView | Month grid with event dots, birthday and event icon indicators, event locations/map links, today marker, DayDetailPanel, week view, and FAB for event creation. |
| TasksView | Collapsible create form (title-only default, "More options" expands), filter tabs (all/open/done), task cards with priority/overdue/recurring badges. |
| ContactsView | Responsive card grid with colored avatars, FormModal for create/edit, CSV import section. |
| ShoppingView | 2-column layout (lists panel + items), tap-to-toggle with check animation, progress bars, checked section with bulk clear. |
| RewardsView | Earn/spend rules, reward catalog, transaction history, child progress bars. Segmented control tabs. |
| SearchOverlay | Global search across all modules, keyboard accessible. |
| NotificationCenter | Slide-in panel (380px desktop, bottom-sheet mobile) with time grouping, type icons, mark read/delete, focus trap, push diagnostics, and per-category push settings. |
| ConfirmDialog | Shared confirmation dialog with focus trap, Escape handling, backdrop click, loading state. Replaces all browser `confirm()` calls. |
| FormModal | Shared modal for contacts and birthdays with focus trap and a11y. |
| DayDetailPanel | Deduplicated calendar day detail component shared between mobile and desktop layouts. |
| CurrencyIcon | Lucide-based currency icon component with sr-only labels. |
| DeleteButton | Shared inline delete confirmation pattern. |
| SettingsView | Profile section, visual theme picker cards, language toggle, notification and push preferences, PAT management, phone sync, webhooks, privacy info. |
| SsoSection | Admin-only settings panel for provider presets, issuer/client settings, discovery testing, and password-login policy. |
| DisplaysSection | Admin-only display-device pairing, revocation, display mode, refresh interval, and layout preset/config controls. |
| QuickCaptureCard | Dashboard card for fast capture into inbox, tasks, or shopping. |
| HouseholdActivityFeed | Timeline of recent household changes such as calendar, task, shopping, birthday, quick-capture, and webhook-related events. |
| ForcePasswordChange | Full-screen overlay forcing password change for admin-created members on first login. |

### CSS Design System

The UI uses a global CSS file (`styles/globals.css`) with CSS custom properties for theming. Theme switching sets a `data-theme` attribute on `<html>`, which activates the corresponding CSS variable set.

```css
[data-theme="light"] { /* Morning Mist (default) */
  --void: #f8f6f3;
  --void-surface: #ffffff;
  --amethyst: #7c3aed;
  /* ... */
}

[data-theme="dark"] {
  --void: #0f1117;
  --void-surface: #1a1d27;
  /* ... */
}
```

Key design elements: solid `--void-surface` card backgrounds with subtle borders, content-first bento grid layout, segmented control pattern for all tabs, 44px touch targets on all interactive elements, focus traps on all dialogs, and responsive breakpoints at 1100px and 768px. Glass effects (backdrop-filter) are scoped to `.glass`-classed elements only (auth page, select settings sections in Midnight Glass theme).

### Theme System

Each theme is a JSON file with design tokens and a `dataTheme` field that maps to the CSS selector:

```json
{
  "id": "tribu.theme.midnight-glass",
  "name": "Midnight Glass",
  "dataTheme": "midnight-glass",
  "tokens": {
    "bg": "#06080f", "surface": "#111628", "text": "#e8edff",
    "primary": "#7c3aed", "primaryText": "#ffffff",
    "sidebar": "rgba(10,13,24,0.85)", "sidebarActive": "rgba(124,58,237,0.12)"
  }
}
```

Available themes: **Morning Mist** (light, default), **Dark**, **Midnight Glass**

### Demo Mode

The app includes an interactive demo mode accessible from the auth page. When activated:

- `enterDemo()` in AppContext injects realistic mock data (4 family members, 12 events, 10 tasks, 7 contacts, 3 birthdays)
- All data loaders become no-ops (no API calls)
- Mutations (create/toggle/delete tasks, create events) update local state directly
- A gradient banner indicates demo mode is active
- Logout cleanly exits demo mode and returns to the auth page

### i18n

```
frontend/i18n/
├── core/
│   ├── de.json          # German core strings
│   └── en.json          # English core strings
└── modules/
    ├── calendar/
    │   ├── de.json
    │   └── en.json
    └── ...
```

Module translations are loaded on demand when the user navigates to a module.

## PWA

Tribu is installable as a Progressive Web App. The frontend includes:

- **Web App Manifest** (`public/manifest.json`): standalone display, purple theme, app icons
- **Service Worker** (`public/sw.js`): network-first for HTML pages (ensures fresh content after deploys), cache-first for `_next/static/` assets (content-hashed filenames), network-first for API calls
- **App icons**: 192px, 512px, and 512px maskable PNG icons
- **iOS support**: `apple-mobile-web-app-capable` and `apple-touch-icon` meta tags

## WebSocket Architecture (Shopping)

Real-time shopping list sync uses a unidirectional broadcast pattern:

```
Client A ──HTTP POST──▶ Backend ──── DB write ────▶ PostgreSQL
                            │
                            ▼
                      ws_broadcast()
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
          Client A      Client B      Client C
         (WS conn)     (WS conn)     (WS conn)
```

Mutations always go through HTTP endpoints (single source of truth). After a successful mutation, `ws_broadcast` fires a WebSocket event to all connected clients in the same family. The broadcast is fire-and-forget via `asyncio.run_coroutine_threadsafe` since shopping endpoints are synchronous.

The frontend `useWebSocket` hook manages reconnection with exponential backoff (1s to 30s) and keepalive pings every 25 seconds. `useShopping` applies optimistic UI updates and falls back to HTTP polling if WebSocket is unavailable.

This architecture can be extended to Redis Pub/Sub for multi-worker deployments.

## Deployment

Docker Compose stack (`docker/docker-compose.yml`):

| Service | Image | Architectures | Exposed Port |
|---------|-------|---------------|--------------|
| `postgres` | postgres:16-alpine | amd64, arm64 | Internal only |
| `valkey` | valkey/valkey:8-alpine | amd64, arm64 | Internal only |
| `backend` | ghcr.io/itsdnns/tribu-backend | amd64, arm64 | 8000 |
| `frontend` | ghcr.io/itsdnns/tribu-frontend | amd64, arm64 | 3000 |

All images support `linux/amd64` and `linux/arm64`. Multi-arch images are built via GitHub Actions (`.github/workflows/docker.yml`) using Docker Buildx with QEMU emulation and pushed to GHCR on tagged releases. `docker compose pull` automatically selects the correct architecture.

For local development, `docker compose build` uses the Dockerfiles in `backend/` and `frontend/` as fallback.

PostgreSQL and Valkey are only accessible within the Docker network. Persistent data is stored in the `tribu_pg_data` Docker volume.

A `.env` file in `docker/` is required before starting. See [`docker/.env.example`](https://github.com/itsDNNS/tribu/blob/main/docker/.env.example) for the template.

## API Structure

```
/auth/register          POST    Create user + family (sets httpOnly cookie)
/auth/login             POST    Authenticate, sets httpOnly cookie
/auth/oidc/public-config GET    Public SSO readiness + button label for login UI
/auth/oidc/login        GET     Start OIDC login flow and redirect to the identity provider
/auth/oidc/callback     GET     Finish OIDC login, link or create the user, and set auth cookie
/auth/logout            POST    Clear auth cookie
/auth/me                GET     Current user profile
/auth/me/profile-image  PATCH   Update profile image
/auth/me/password       PATCH   Change password (required on first login for admin-created members)

/families/me            GET     User's families
/families/{id}/members  GET     Family members
/families/{id}/members/{uid}/role   PATCH  Update member role (admin only)
/families/{id}/members/{uid}/adult  PATCH  Update adult status (admin only)
/families/{id}/members  POST   Create member with temp password (admin only)

/calendar/events        GET     List events
/calendar/events        POST    Create event
/calendar/events/{id}   PATCH   Update event
/calendar/events/{id}   DELETE  Delete event

/birthdays              GET     List birthdays
/birthdays              POST    Create birthday

/contacts               GET     List contacts
/contacts               POST    Create contact
/contacts/import-csv    POST    Import from CSV (max 500 rows)

/tasks                  GET     List tasks (filter by family_id, status)
/tasks                  POST    Create task
/tasks/{id}             PATCH   Update task (toggle done triggers recurring)
/tasks/{id}             DELETE  Delete task

/dashboard/summary      GET     Upcoming events + birthdays

/shopping/lists                     GET     List shopping lists
/shopping/lists                     POST    Create shopping list
/shopping/lists/{id}                PATCH   Rename shopping list
/shopping/lists/{id}                DELETE  Delete shopping list
/shopping/lists/{id}/items          GET     List items in shopping list
/shopping/lists/{id}/items          POST    Add item
/shopping/lists/{id}/items/{iid}    PATCH   Update item (toggle checked, rename)
/shopping/lists/{id}/items/{iid}    DELETE  Delete item
/shopping/lists/{id}/checked        DELETE  Clear checked items

/shopping/ws/{family_id}            WS      Real-time shopping sync (JWT cookie auth)

/tokens                 GET     List user's PATs
/tokens                 POST    Create PAT (returns plain token once)
/tokens/{id}            DELETE  Revoke PAT

/notifications              GET     List notifications (limit/offset)
/notifications/unread-count GET     Unread notification count
/notifications/{id}/read    PATCH   Mark notification as read
/notifications/read-all     POST    Mark all notifications as read
/notifications/{id}         DELETE  Delete notification
/notifications/stream       GET     SSE stream for real-time notifications
/notifications/preferences  GET     Get notification preferences
/notifications/preferences  PUT     Update notification preferences

/admin/oidc/presets         GET     List built-in OIDC provider presets
/admin/oidc                 GET     Read current OIDC / SSO settings
/admin/oidc                 PUT     Update OIDC / SSO settings
/admin/oidc/test            POST    Test issuer discovery before saving
```

For full interactive API documentation with schemas and examples, visit **Swagger UI** at `/docs` or **ReDoc** at `/redoc` on your Tribu instance.
