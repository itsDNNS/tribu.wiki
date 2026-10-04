# Roadmap

This page combines product direction with release history. For current discussion and user feedback, use [Discussions Ideas](https://github.com/itsDNNS/tribu/discussions/categories/ideas). For scoped, reproducible work, use [Issues](https://github.com/itsDNNS/tribu/issues).

This page is a direction, not a promise. Items under Next and Later are being considered, not scheduled.

## Shipped recently

The September 2026 releases (v2026-09-27 to v2026-09-30) reshaped the web app around the family's day: Today instead of the dashboard, navigation in four areas, one capture field, children's Today and suggestions, the family hub, family areas, settings in three levels, the redesigned shared display, gifts and rewards around people, and contacts that carry birthdays. See the [Changelog](Changelog).

## Now

- Keep the Wiki aligned with the current release, so new families and self-hosters can succeed without guesswork.
- Polish the daily loop around Today, capture, calendar, tasks, shopping, meals, and the family hub.
- Keep self-hosting, backup, phone sync, push, Home Assistant, and display documentation current.

## Next

- Keep the backend APIs stable for the web app, the PWA, and integrations.
- Improve setup guidance and first-week templates.
- Expand integration examples for Home Assistant and webhooks.
- Areas under evaluation: family documents, household notes, budget tracking, calendar attachments, and richer calendar source management. Each needs clear access-control, privacy, and backup rules first.

## Later

- Family chat.
- Plugin registry and dynamic module loading.
- Optional MQTT for IoT scenarios.
- Additional community-maintained language and theme packs.

## Not planned

These are outside Tribu's product shape for now:

- Cloud-hosted accounts operated by the project.
- Advertising, tracking, or telemetry that reports from private households.
- A shared display that behaves like a normal signed-in user.
- Broad enterprise project-management workflows that do not fit family life.
- A feature race that makes core household planning harder to understand.

---

## Phase 0: Foundation

- [x] Project scaffold (backend, frontend, infra)
- [x] Docker Compose setup (PostgreSQL, Valkey-compatible cache, FastAPI, Next.js)
- [x] Health endpoint

## Phase 1: Auth & Families

- [x] User registration and login (JWT)
- [x] Family data model with memberships
- [x] Role system (admin, parent, child)
- [x] Protected API routes
- [x] First user auto-promoted to admin

## Phase 2: Core Modules

- [x] Calendar with event CRUD and month view
- [x] Birthday tracker with family scoping
- [x] Contacts with CSV import
- [x] Dashboard summary (events + birthdays, 4-week lookahead)

## Phase 3: Platform Features

- [x] Plugin manifest spec v1
- [x] Modular backend (one router per feature)
- [x] Theme engine (Morning Mist, Dark, Midnight Glass)
- [x] i18n foundation (DE/EN, lazy-loaded module packs)
- [x] App shell with sidebar navigation

## Phase 3.5: Security Hardening

- [x] httpOnly cookie authentication (replaces token-in-response)
- [x] Logout endpoint with cookie clearing
- [x] Cookie-first auth with Bearer fallback for API testing
- [x] Password minimum length (8 characters, 1 uppercase, 1 digit)
- [x] Rate limiting (10/min register, 20/min login)
- [x] CORS restricted to localhost and LAN
- [x] CSV import validation (row limit, range checks)
- [x] DATABASE_URL and JWT_SECRET required without fallback
- [x] Docker Compose secrets via .env (no hardcoded values)
- [x] Non-root Docker containers (backend + frontend)
- [x] Multi-stage frontend build
- [x] PostgreSQL and Valkey ports not exposed to host

## Phase 3.6: Frontend Refactor

- [x] Split monolithic `pages/index.js` into Context + Hooks + Views architecture
- [x] AppContext for centralized state management (auth, data, theme, layout)
- [x] Dedicated hooks: `useCalendar`, `useTasks`, `useShopping`
- [x] Individual view components per screen

## Phase 3.7: UI Redesign + Demo Mode

- [x] CSS design system with custom properties and `data-theme` switching
- [x] Glassmorphism, mesh background, grain texture, stagger animations
- [x] Bento grid dashboard with welcome, stats, events, tasks, birthdays
- [x] Calendar with event dots, day-detail panel, week view
- [x] Task cards with priority/overdue/recurring badges and assignee avatars
- [x] Contact card grid with colored avatars
- [x] Three polished themes: Morning Mist, Dark, Midnight Glass
- [x] Responsive layout with mobile bottom nav (768px breakpoint)
- [x] Interactive demo mode with realistic bilingual sample data

## Phase 3.8: Quality Hardening

- [x] N+1 query fixes (joinedload on family/membership queries)
- [x] Alembic migrations (4 idempotent migrations, replaces raw SQL on_startup)
- [x] Pagination on calendar events and tasks (offset/limit, default 50, max 200)
- [x] i18n test suite (key symmetry, empty strings, fallback, buildMessages, t())
- [x] Password strength validation (1 uppercase + 1 digit, max 128 chars)
- [x] Admin demotion feedback (role in response, frontend notification)

## Phase 3.9: Token System + Shopping Lists

- [x] Personal Access Tokens (PATs) with scoped permissions (SHA-256 hash storage)
- [x] Scope enforcement on all module endpoints
- [x] Shopping lists module (multi-list, tap-to-toggle, checked section, bulk clear)
- [x] Mobile shell quality (safe areas, 44px touch targets, bottom nav badges)
- [x] Configurable `SECURE_COOKIES` env var for production TLS deployments

## Phase 4.0: Admin & Member Management

- [x] Admin member creation with temporary passwords
- [x] Forced password change on first login (`must_change_password`)
- [x] `PATCH /auth/me/password` and `POST /families/{id}/members` endpoints
- [x] Admin password reset for family members (#30)
- [x] Admin member removal with confirmation (#35)
- [x] Admin audit log: append-only trail for all admin actions (#33)
- [x] Self-protection guards (no self-demotion, no self-removal)

## Phase 4.1: Dependency Modernization (#23-#29)

- [x] Replace passlib with bcrypt (legacy PBKDF2-SHA256 auto-migrated on login)
- [x] Replace python-jose with PyJWT
- [x] Upgrade Node.js 20 to 22, Python 3.12 to 3.13
- [x] Upgrade Next.js 14 to 16 (Turbopack default), React 18 to 19.2
- [x] Replace Redis 7 with Valkey 8
- [x] All backend dependencies bumped to latest

## Phase 4.2: UX Polish

- [x] Customizable bottom nav with overflow menu (#17)
- [x] Multi-arch Docker images (#16)
- [x] Dashboard stats link to respective views (#32)
- [x] Active view persists across page refreshes (sessionStorage)
- [x] Favicon and PWA icon (#31)
- [x] Clipboard copy fallback for non-HTTPS deployments
- [x] Mobile nav label truncation (#34)

---

## Release 0.4: Everyday MVP

Goal: A family can run their daily life through Tribu without needing an external app.

- [x] Recurring calendar events (#6) with RRULE-compatible rules
- [x] Accessibility baseline (#14): contrast, focus, keyboard, screen reader labels
- [x] Notifications (#7): in-app feed with scheduler-driven reminders, polling, per-user preferences
- [x] Import/Export (#8): ICS calendar import/export, CSV contacts import/export
- [x] Instance backup and restore (#15): admin UI with scheduling and retention, setup restore, and documented Compose operations
- [x] PWA foundation: Web App Manifest, Service Worker, installable home screen app

## Release 0.5: Admin & Modernization

Goal: Full admin control over family members, modernized stack, polished UX.

- [x] Admin member lifecycle: create, remove, reset password, change role/adult status
- [x] Admin audit log with pagination (#33)
- [x] Dependency modernization: Python 3.13, Node 22, Next.js 16, React 19, Valkey 8
- [x] Security: bcrypt + PyJWT replace legacy libs
- [x] UX: customizable nav, persistent view, clickable dashboard stats, clipboard fallback

## Release 0.5.1: UI Platform

- [x] Theme pack registry with version, author, active badge (#13)
- [x] Language pack registry with completeness tracking (#13)

---

## Release 0.6: Collaboration ✅

Goal: Make Tribu work for families who use it simultaneously.

- [x] Real-time shopping list sync via WebSocket (#36)
- [x] Child role restrictions and limited visibility (#37)
- [x] Family invitation via shareable link (#38)

## Release 0.7: Infrastructure & Performance ✅

Goal: Harden the backend before adding major features.

- [x] First-run setup wizard with backup restore (#41)
- [x] Valkey caching for hot queries (#43)
- [x] API reference documentation (#45)

## Release 0.8: Integration ✅

Goal: Connect Tribu with external devices and standards.

- [x] Push notifications via SSE (#40)
- [x] Phone sync via CalDAV and CardDAV (#39)

## Release 0.9: Production Readiness ✅

Goal: Final quality gate before 1.0.

- [x] Self-hosting documentation (#44)
- [x] E2E test suite with Playwright (#42)

## Release 1.0: Stable ✅

Goal: Feature-complete family organizer ready for daily use.

- [x] Reward system with earn/spend rules and catalog
- [x] Global search overlay
- [x] Onboarding wizard
- [x] Event colors and categories
- [x] Calendar week view
- [x] PWA improvements
- [x] Context refactoring

## Release 1.1: Design Overhaul ✅

Goal: remove the remaining glass-heavy styling, extract inline styles, add shared components, and improve accessibility.

- [x] Solid card backgrounds replacing glassmorphism across all views
- [x] ~600 inline styles extracted to CSS classes
- [x] 5 shared components: ConfirmDialog, FormModal, DeleteButton, CurrencyIcon, DayDetailPanel
- [x] Content-first dashboard (welcome card removed, events promoted)
- [x] Notifications slide-in panel instead of full page
- [x] Calendar FAB, shopping check animations, collapsible task form
- [x] Contacts FormModal deduplication (-59% lines)
- [x] All emojis replaced with Lucide icons
- [x] 44px touch targets, focus traps, keyboard navigation
- [x] 71/71 unit tests, 44/44 E2E tests passing

---


## Release 2026-04-30: Household Command Center ✅

Goal: Make the daily household loop faster, more glanceable, and easier to connect to the rest of a self-hosted home.

- [x] Quick capture inbox for notes that become tasks, shopping items, or kept household notes
- [x] Household activity feed outside the dashboard
- [x] Customizable dashboard module layout
- [x] Calendar event locations and map links
- [x] Birthday and event icon indicators in the calendar
- [x] Browser push preferences grouped by notification category
- [x] Home Assistant package with sensors, quick capture, webhook automation, and dashboard card
- [x] Outbound webhooks with endpoint subscriptions and delivery status
- [x] Shared Home Display layout presets, refresh controls, and safe widget normalization

## Releases 2026-09-27 to 2026-09-30: Tribu 2.0 ✅

Goal: Put the family's day first and make Tribu calmer to use on phones, for children, and on shared screens.

- [x] Today as one timeline instead of the dashboard
- [x] Navigation in four areas: Today, Plan, Lists, Family
- [x] One capture field that understands what the family types
- [x] Today for children, and children's suggestions that adults confirm
- [x] Family hub, family areas, and settings in three levels
- [x] Tasks grouped by due date, swipes, and undo; offline check-offs
- [x] Shopping categories, shopper presence, and item sources
- [x] Reminder buttons and meal reminders
- [x] Home Family Display 2.0 with layouts, layout editor, e-ink picture, and weather
- [x] Contacts that carry birthdays, duplicates, and family member links
- [x] Gifts around people and occasions; rewards with goals and praise
- [x] Two backend workers, server health, and a `stable` image tag

## Future

- [ ] Family chat (text, images)
- [ ] Plugin registry and dynamic module loading
- [ ] Optional MQTT for IoT scenarios

This roadmap covers the self-hosted backend, the web app, and the PWA. It does not promise a native app.
