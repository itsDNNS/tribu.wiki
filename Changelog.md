# Changelog

All notable changes to Tribu are documented here.

For upgrade decisions, scan each release for:

- highlights
- setup or operations notes
- breaking changes, if any
- docs to read next

Current setup and operations docs live in [Self-Hosting](Self-Hosting), [Backup & Restore](Backup-&-Restore), [Troubleshooting](Troubleshooting), [Home Assistant](Home-Assistant), and [Shared Home Display](Shared-Home-Display).

The entries below describe what changed at the time of each release. For how Tribu works today, use the topic pages linked from [Home](Home). Releases v2026-05-11 to v2026-08-21 and v2026-10-14 to v2026-10-28 are listed only on [GitHub Releases](https://github.com/itsDNNS/tribu/releases).

## v2026-11-24

### Highlights

- **Fewer event reminders:** whoever creates an event can tick **Remind only me** (#641), and everyone can take themselves off an event's reminders with **My reminder**, also right from the notification (#642). See [Calendar and Events](Calendar-and-Events#who-gets-the-reminder).
- **Seven new themes:** Garden and Garden Night, Harbour and Harbour Night, Hearth Day and Hearth, and High Contrast. Picking a theme also picks its light or dark partner (#645, #646). See [Settings and Administration](Settings-and-Administration).
- **Sign-in security:** new passwords need 12 characters, without rules on character types (#655); after 3 wrong passwords each further try waits, up to 5 minutes (#653); failed sign-ins are written to the backend log for fail2ban or CrowdSec, and sign-ins show up in the audit log (#651); the instance admin can require two-step sign-in for everyone (#654). See [Two-Step Sign-In](Two-Step-Sign-In#require-it-for-everyone) and [Self-Hosting](Self-Hosting#failed-sign-ins).
- **Admin password recovery from the server:** `python -m app.reset_password <email>` (#649, #656). See [Troubleshooting](Troubleshooting#forgot-the-admin-password).
- **`MCP_ENABLED=false`** turns off the AI assistant endpoint (#657).
- **Fixes:** a sign-in with an unknown email takes as long as a wrong password, and passwords over 72 bytes no longer cause a server error (#650); a phone writing back an event or contact created in Tribu updates it instead of creating a copy (#641).

### Upgrade notes

- Migrations **0083** (remind only the creator) and **0084** (personal reminder mutes) run on start.
- Passwords set before this release keep working; the 12-character rule applies when a password is set or changed.
- With fail2ban or CrowdSec behind a reverse proxy, set `TRUSTED_PROXY_CIDRS` to cover the proxy and the frontend container, or every failed sign-in shows the same internal address. See [Self-Hosting](Self-Hosting#failed-sign-ins).
- The **Single Sign-On** section of **Manage your family** is now called **Sign-in**.
- Own Compose files: pass `MCP_ENABLED` to the backend to use the new switch; the endpoint stays on by default.

Full notes: [GitHub Release v2026-11-24](https://github.com/itsDNNS/tribu/releases/tag/v2026-11-24).

## v2026-11-17

### Highlights

- **Notifications clean up after themselves:** **Delete all** with a 10 second Undo (also after closing the panel) next to **Mark all as read**; read notifications go 7 days after reading; reminders expire when they stop being true; reminders show the start time instead of a countdown; changing an event's people notifies only new members (#639). See [Notifications and Push](Notifications-and-Push).
- **Faster start:** only your language and the areas you open are loaded, shopping lists send small photo thumbnails, and the wall display pauses while hidden (#623, #629).
- **Updates install themselves** when nothing can be lost, instead of asking on every visit (#634). See [Install Tribu as a PWA](Install-Tribu-as-a-PWA).
- **Local AI assistants (MCP):** an endpoint at `/api/mcp` for MCP clients such as Open WebUI or LM Studio with a model on your own hardware; it only accepts API tokens, whose permissions decide what an assistant can do (#638). Every area now has its own token permission in **Settings → API Tokens** (#640). See [AI Assistants (MCP)](AI-Assistants-%28MCP%29).
- **Security:** API tokens never fall back to full access (#640); signing out ends push on that device, cookies are rejected on requests from other sites and marked `Secure` over HTTPS by default, only Tribu's own scripts run, and pages other than `/display` cannot be embedded (#622, #624, #628).
- **Accessibility:** typed text is no longer lost in dialogs, toasts stay usable over dialogs, labelled form fields with accessible errors (#625, #627, #631).
- **Fixes:** webhooks to listed hosts on your network (`WEBHOOK_ALLOWED_HOSTS`, #606), calendar feeds carry their time zone (#613, #614), long calendar subscription addresses in Settings (#612), Undo after switching apps (#630).

### Upgrade notes

- Migrations **0081** (thumbnails for existing shopping photos) and **0082** (read and expiry times for notifications) run on start. Existing read notifications are removed 7 days after the upgrade; reminders that are already out of date disappear right away.
- `SECURE_COOKIES` defaults to `auto`; remove an old `SECURE_COOKIES=false` line. nginx needs `proxy_set_header X-Forwarded-Proto $scheme;`. See [Self-Hosting](Self-Hosting).
- Browser requests that another site starts with the Tribu cookie get `403`; separate subdomains with cookie sign-in need `CORS_ALLOWED_ORIGINS`.
- Tribu pages other than `/display` can no longer be embedded (for example in a Home Assistant iframe), and scripts injected by a proxy or CDN are blocked.
- Own Compose files: pass `WEBHOOK_ALLOWED_HOSTS` to the backend to use the new webhook setting.
- The backend image runs Python 3.15; images are built natively for amd64 and arm64 with unchanged tags.

Full notes: [GitHub Release v2026-11-17](https://github.com/itsDNNS/tribu/releases/tag/v2026-11-17).

## v2026-09-30

### Highlights

- **Contacts and birthdays in one place:** every person is a contact that carries the birthday and year. Coming birthdays on top, a contacts/birthdays filter, a detail pane, duplicate detection with merge, and CSV import that completes existing contacts (#571). See [Contacts and Birthdays](Contacts-and-Birthdays).
- **Contacts linked to family members:** Tribu suggests linking a contact to the member it is; members' own birthdays now appear in the birthday list, on Today, displays, reminders, and search (#574).
- **Gifts around people and occasions:** ideas hidden from the recipient, wishes for everyone including children, "I'll take care of it", occasions with optional budgets, product links that fill in name, picture, and price, and a reminder a week before a birthday without a gift (#575). See [Gifts](Gifts).
- **Rewards with goals and praise:** stars from tasks and praise, a wish each person saves for, family goals everyone chips into, and praise with or without stars (#573). See [Rewards](Rewards).
- **Recipes to cook from:** a cooking view with servings scaling and tick-off, and import from a recipe link (#564).
- **Week at a glance:** the weekly plan becomes a day board to plan from; entries open where they come from, with **+** per day (#565, #566). See [Week at a Glance and School Timetables](Weekly-Plan-and-School-Timetables).
- **School timetables show the plan first**, with editing behind **Edit** (#559).
- **Shopping categories:** built-in categories in every language, a family-wide switch to turn categories off, and renaming or deleting your own categories (#563). The product catalog shows English names to readers of languages other than German (#567).
- **Shared displays:** four layouts (Standard, Large bottom, Tall right, Timetable only), a week timetable card, a graphical layout editor, a theme choice (Dim at night, Always light, Always dark), and a full-screen timetable mode (#552, #560, #561).
- **Share into Tribu:** the installed app can receive text and links from other apps where the platform supports share targets (#555).
- **Tasks:** an **Every 2 weeks** repetition (#556).
- **Phone sync:** incremental sync with sync tokens; alarms, links, and other details calendar apps add to events are kept; locations, multi-day, and counted events survive sync; contact edits made in Tribu reach phones (#569, #570).
- **Sign-in page:** a calmer page with a preview of a day in Tribu, one demo button, and show/hide for the password (#572).
- **Translations:** remaining English texts translated and mixed French rewritten (#558, #568).

### Upgrade notes

- Migrations `0069` to `0075` run on start.
- `0069` removes saved dashboard layouts, and the `/nav/dashboard-layout` endpoints are gone (#557).
- `0070` folds translated built-in shopping categories into one stored name per category.
- `0072` turns stand-alone birthday entries into contacts.
- Older images cannot start on a database migrated by this release, and these conversions cannot be undone. To go back to an earlier release, restore the backup taken before the update. See [Self-Hosting: Rolling back](Self-Hosting#rolling-back).
- Webhooks: `birthday.created` is now sent only for birthdays created through the `/birthdays` API, not for contacts added in the web app.
- Displays that used the earlier "Shows: timetable" setting continue as the **Timetable only** layout.

## v2026-09-29

### Highlights

- **Today replaces the dashboard:** the family's day as one timeline with a now marker, overdue tasks folded under **Still open**, the week ahead, a person filter, and hints only when they help. Dashboard cards and layout editing are gone (#522, #524). See [Today and Navigation](Today-and-Navigation).
- **Navigation in four areas:** Today, Plan, Lists, and Family, with a tab bar and **+** on phones, one header on every page, and settings and admin behind the avatar (#525, #526).
- **One capture field:** **+** understands entries such as `Tomorrow 3 pm dentist Max` or `2 kg apples` and creates several entries at once (#521). See [Quick Capture and Activity](Quick-Capture-and-Activity).
- **Children:** their own Today (#541), and suggestions that adults confirm (#540).
- **Family hub:** everyone's day, the coming birthdays with gift ideas, and recent activity under **Family → Overview**; activity moved there (#533). Activity is phrased in the reader's language (#531).
- **Family areas:** admins switch optional areas off for the whole family (#534).
- **Settings in three levels:** this device, my account, and family, with a **Match device** appearance (#530). See [Settings and Administration](Settings-and-Administration).
- **Tasks:** groups by due date, swipe to finish or postpone, Undo instead of confirmation, and "Done · next on …" for recurring tasks (#519, #546).
- **Shopping:** compact rows by default, swipes, Undo instead of a delete confirmation, shopper presence ("Anna is shopping right now"), and items that say which recipe or meal they are for (#520, #538, #544, #548). One-time tips explain the swipes (#553).
- **Offline check-offs:** shopping check-offs, finished tasks, and deleted tasks wait for the network and are sent once online, while the page stays open (#547).
- **Calendar:** agenda under a week strip on phones and person chips (#527); events open their details over Today (#549). ICS import keeps changed occurrences and supports more repetition rules (#513).
- **Meal plan:** the week as the content, an ingredient preview before adding to shopping, and suggestions from favourites and recent meals (#529, #545).
- **Notifications:** **Done** and **Remind me in 1 hour** on reminders (#537), and meal reminders with **Add to list** (#551).
- **PWA shortcuts:** Start shopping, New shopping item, New event, and Today (#536).
- **Design tokens** drive colours, type, space, and radii; the Dark theme moves to a calmer neutral (#518). Plain page titles across the remaining pages (#542). Counted texts read correctly for one (#543).

### Upgrade notes

- Migrations `0062` to `0068` run on start. Going back to v2026-09-27 afterwards needs the backup taken before the update; see [Self-Hosting: Rolling back](Self-Hosting#rolling-back).
- The dashboard and its customizable layout are replaced by Today. Saved layouts are no longer used.
- Reminder language now follows each person's chosen language, which the web app saves to the account.

## v2026-09-27.1

- **Admin page with ad blockers:** the admin page stays visible when an ad blocker is active (#509).
- No database migrations; v2026-09-27 and v2026-09-27.1 can be switched by changing the image tags.

## v2026-09-27

### Highlights

- **Home Family Display 2.0:** a stage with clock, weather, Next up, and a timeline, plus rotating areas for meals, shopping, reminders, school, countdowns, stars, birthdays, people, and the week; times of day; offline copy on the device (#486). A stage editor and a family weather place replace the old presets and widget grid (#487, #506).
- **E-ink frames without a browser** can fetch the display as a PNG at `/display/image.png` (#488). Tablet displays also show their pairing link as a **QR code** (#489).
- **Displays explain loading problems** and retry every 15 seconds (#505).
- **Server health:** **Manage your family → System** shows version, memory, and unexpected restarts; repeated crashes notify the instance admin (#501).
- **Two backend workers** with Valkey, so one crash no longer takes Tribu down (#502).
- **Photos:** profile pictures are stored and served in fitting sizes, and profile and shopping photos are stored without metadata such as the camera location (#492, #504).
- **Image tags:** a new `stable` tag follows tagged releases only; versions and rollback are documented (#507). See [Self-Hosting: Image tags](Self-Hosting#image-tags).
- **Shopping:** redesigned lists with tiles, product details and photos, favourites, Recent, shopping mode, and completed-shopping history (#473, #478).
- **Calendar and planning:** dialog-based calendar with family colours, responsive planning, and agenda (#475, #479).
- **Settings and admin:** refreshed settings overview and responsive family administration (#477, #480).
- **Reminders:** calendar reminders are sent on time with high urgency, and Android notification icons are corrected (#471).
- **Dashboard and phone sheets:** a refreshed family overview dashboard and redesigned **More** and **New** sheets on phones (#474, #483, #484). These were replaced by Today and the four-area navigation in v2026-09-29.
- **Translations:** remaining phone navigation and planner texts are translated in all languages (#485).

### Fixes

- Leap-day birthdays no longer crash the family summary or displays (#490).
- Displays with school timetables no longer exhaust backend memory (#491).
- The misleading DAV storage folder warning at startup is gone; DAV data lives in the database (#500).

### Upgrade notes

- Migrations `0057` to `0061` run on start. Going back to an earlier release afterwards needs the backup taken before the update; see [Self-Hosting: Rolling back](Self-Hosting#rolling-back).
- `0058` moves every display to the default stage layout; earlier display layouts are not kept.
- `0061` converts stored profile and product photos in place and cannot be undone.
- The backend now runs two workers when `REDIS_URL` is set, which needs more memory. Set `TRIBU_WORKERS=1` on very small machines.

## v2026-04-30 -- 2026-04-30

### Dashboard and daily flow

- **Custom dashboard module layout**: Users can reorder the main dashboard modules and reset to the default layout. The saved layout is normalized server-side and scoped per user.
- **Daily loop polish**: Dashboard cards are denser, top-aligned, and easier to scan on desktop. Daily check-in tiles now behave like direct entry points instead of static summaries.
- **Household activity feed**: Recent household changes are now tracked outside the dashboard, including calendar activity, with a dedicated activity surface and API support.
- **Quick capture inbox**: Families can capture quick notes and route them to the inbox, tasks, or shopping from Tribu and supported integrations.

### Calendar

- **Event icons**: Calendar events can store a curated icon key. Family-friendly icons such as sports, dentist, school, music, swimming, errands, and travel are available in create/edit flows.
- **Calendar icon indicators**: Birthday and event icons are shown in the calendar month grid and day-detail cards so busy days are easier to understand at a glance.
- **Locations and map links**: Events now support locations and safe map links for day-detail views.
- **Birthday indicators**: Calendar month cells surface birthday indicators without changing the existing birthday data model.

### Notifications and PWA

- **Push notification categories**: Browser push can be enabled per event category, including calendar reminders, task reminders, birthdays, assignments, shopping, meal plans, and family changes.
- **Cleaner push settings layout**: The push preference list is grouped into readable categories so users can understand and change the settings without a crowded wall of checkboxes.
- **Push diagnostics fixes**: PWA push diagnostics and subscription handling were tightened for more reliable self-hosted troubleshooting.

### Integrations and self-hosting

- **Home Assistant package**: Tribu ships Home Assistant REST sensors, a quick-capture command, webhook automation examples, and a dashboard card.
- **Outbound webhooks**: Admins can create webhook endpoints, subscribe to household events, send test deliveries, and review delivery status.
- **Setup checklist and templates**: First-week setup guidance and household planning templates help new families get useful data into Tribu faster.
- **Backup confidence panel**: The admin backup surface gives clearer operational status for backups and restores.
- **Documentation source of truth**: The GitHub Wiki is now the primary user and operator documentation entry point.

### Mobile and API

- **Mobile daily snapshot API**: Mobile clients get a compact daily snapshot for upcoming events, tasks, shopping, birthdays, and household context.
- **Phone sync visibility**: Phone sync health is easier to understand from settings.
- **Shopping reuse**: Checked shopping items can be reused when quick-adding common household items.

### Display mode

- **Visual layout controls**: Shared Home Display devices now support display mode, refresh interval, layout preset, and normalized layout configuration.
- **Home header widget**: The display layout can use a combined `home_header` widget while preserving compatibility with older `identity` and `clock` widgets.

## v1.1.0 -- 2026-03-28

### Design System

- **Solid card backgrounds** -- Replaced glassmorphism (`backdrop-filter: blur`) with solid `--void-surface` backgrounds across all views
- **~600 inline styles extracted** -- Every view now uses proper CSS classes instead of inline style objects
- **Consistent spacing** -- row-gap/column-gap differentiation, spacing scale enforced throughout
- **Light theme support** -- All new classes have proper `[data-theme="light"]` overrides

### Shared Components

- **ConfirmDialog** -- Reusable confirmation dialog with focus trap, Escape handling, backdrop click, loading state. Replaces all browser `confirm()` calls
- **FormModal** -- Shared modal for contacts and birthdays with focus trap and a11y
- **CurrencyIcon** -- Lucide-based currency icons replacing emoji strings (full stack: frontend, backend schema, DB migration 0019)
- **DayDetailPanel** -- Deduplicated mobile/desktop calendar day detail into single component
- **DeleteButton** -- Shared inline delete confirmation pattern

### Dashboard

- **Content-first layout** -- Welcome hero card removed, greeting moved to header
- **Events promoted** -- Events card is now the top row
- **Actionable empty states** -- CTAs that guide new users (gated for child accounts)
- **Proximity-based birthday colors** -- Red (<=3d), amber (<=7d), muted (>7d)

### Calendar

- **Floating Action Button** -- Visible "+" for event creation at all times
- **DayDetailPanel** -- Mobile now has feature parity with desktop (recurrence end-date, end-time)
- **Color swatches** -- 32px for proper touch targets
- **Onboarding CTA** -- Promoted calendar import for zero-event users

### Notifications

- **Slide-in panel** -- Bell icon triggers right-side panel (380px desktop, bottom-sheet mobile) instead of full-page navigation
- **Time grouping** -- Today/Yesterday/Older sections
- **Focus management** -- Focus trap, Escape, focus restoration to bell button

### Rewards

- **Visual section differentiation** -- Colored left borders: green (earn), amethyst (spend), warning (pending), blue (task)
- **Segmented control tabs** -- Proper tab pattern matching calendar
- **Child progress bar** -- Shows progress toward next affordable reward
- **Lucide currency icons** -- Full stack migration from emoji to icon names with DB migration (0019)

### Shopping

- **Check animation** -- Scale bounce on item completion
- **List progress bars** -- Visual checked/total indicator on each list card
- **ConfirmDialog** -- For list deletion and clearing checked items

### Tasks

- **Collapsible create form** -- Title-only by default, "More options" reveals fields
- **ConfirmDialog** -- For task deletion with task title in message

### Contacts

- **Shared FormModal** -- 506 lines reduced to 208 (-59%)
- **Normalized tabs** -- Segmented control matching all other views

### Settings & Admin

- **125 inline styles extracted** from settings, **77 from admin** views
- **ConfirmDialog loading state** -- Buttons disabled during async action, prevents double-submit
- **Segmented control pattern** for all toggles

### Accessibility

- **44px touch targets** enforced on all interactive elements across all views
- **Focus traps** on ConfirmDialog, FormModal, notification panel
- **Focus restoration** -- All dialogs/panels return focus to trigger element
- **aria-expanded**, **aria-describedby**, **sr-only labels** throughout
- **Keyboard navigation** -- Notification rows, Enter/Space activation

### Testing

- 71/71 unit tests passing, updated for new class names and ConfirmDialog
- 44/44 E2E tests passing, updated for new dialog patterns

---

## v1.0.0 -- 2026-03-27

### Added

- **Reward system**: Family rewards with earn/spend rules, catalog, and child progress tracking
- **Search overlay**: Global search across all modules
- **Onboarding wizard**: Guided first-run experience for new families
- **Event colors and categories**: Color-coded calendar events with category support
- **Calendar week view**: Full week view alongside existing month view

### Changed

- **PWA improvements**: Enhanced offline support and installability
- **Context refactoring**: Cleaner state management across the frontend

---

## v0.9.0 -- 2026-02-26

### Added

- **E2E test suite (#42)**: End-to-end tests with Playwright covering all major user flows
- **Self-hosting documentation (#44)**: Comprehensive guide for reverse proxy, backups, updating, and troubleshooting

---

## v0.8.0 -- 2026-02-25

### Added

- **Push notifications via SSE (#40)**: Server-Sent Events for real-time notification delivery, replacing polling-based approach
- **Phone sync via CalDAV / CardDAV**: Setup surface and documentation for syncing family calendars and contacts with compatible devices

---

## v0.7.0 -- 2026-02-25

### Milestone 0.6: Collaboration

- **Family invitation links (#38)**: Admins create shareable invite URLs with configurable expiry (1-90 days) and max uses. Public endpoint for invite validation, rate-limited registration with preset role and adult status.
- **Child role restrictions (#37)**: Backend `ensure_adult()` enforcement on write endpoints. Children can view data, toggle own task status, and check/uncheck shopping items.
- **WebSocket shopping sync (#36)**: Real-time shopping list updates via WebSocket broadcast. HTTP mutations remain source of truth; WebSocket pushes to all connected clients.

### Milestone 0.7: Infrastructure & Performance

- **First-run setup wizard (#41)**: Fresh deployments show guided setup --start fresh or restore from backup. Theme/language preferences step included.
- **Valkey caching (#43)**: Cached hot endpoints (dashboard, unread count, members, nav order, preferences) with automatic invalidation on writes. Graceful DB fallback.
- **API reference documentation (#45)**: All 69 endpoints with summaries, descriptions, error responses. Schema field descriptions and JSON examples. Auth guide, rate limits, error format, permissions model, PAT scope matrix. 16 tag descriptions.

### Infrastructure

- Docker Compose project name set to `tribu`
- Valkey service renamed from `redis`

---

## 2026-02-25

### Added

- **Child role restrictions (#37)**: Age-appropriate access control for child family members. Backend `ensure_adult()` dependency returns 403 on write endpoints for children. Nuanced PATCH: children can toggle task status on their own tasks and check/uncheck shopping items, but cannot create, edit, or delete anything else. Token router uses separate `_ensure_user_is_adult()` since PATs are user-scoped. Frontend `isChild` flag in AppContext hides create/delete buttons, Data Management, and API Tokens sections. Role label shows "Kind"/"Child" in sidebar and settings.
- **WebSocket shopping list sync (#36)**: Real-time updates across devices using unidirectional broadcast pattern. Mutations go through HTTP (single source of truth), WebSocket pushes events to all connected clients. Backend: `ConnectionManager` (in-memory), `ws_broadcast` (fire-and-forget via `asyncio.run_coroutine_threadsafe`), JWT cookie auth on WS endpoint. Frontend: `useWebSocket` hook with reconnecting exponential backoff (1s-30s) and keepalive ping (25s), `useShopping` with optimistic UI and HTTP fallback.
### Changed

- **GET /tasks**: Children see only tasks assigned to them (filtered by `assigned_to_user_id`).
- **Shopping item PATCH**: Children can only update `checked` field, all other fields return 403.
- **Task PATCH**: Children can only update `status` on tasks assigned to them, all other fields or other users' tasks return 403.

## 2026-02-24 (late)

### Added

- **Admin member creation**: Admins can create family members directly from the Admin view with a generated temporary password. New members must change their password on first login (`must_change_password` flag). Includes `ForcePasswordChange` overlay component, `PATCH /auth/me/password` endpoint, and `POST /families/{id}/members` endpoint.
- **Alembic migration 0009**: `must_change_password` boolean column on users table.

### Changed

- **Stack upgrades** (#23-#29): Replaced passlib with bcrypt (legacy PBKDF2-SHA256 hashes auto-migrated on login). Replaced python-jose with PyJWT. Upgraded Node.js 20 to 22 (Dockerfile), Python 3.12 to 3.13 (Dockerfile), Next.js 14 to 16 (Turbopack now default), React 18 to 19.2, Redis 7 to Valkey 8. All backend dependencies bumped to latest.
- **Architecture docs**: Updated tech stack versions, security details, migration list, API endpoints, and deployment table across README, ARCHITECTURE.md, Wiki, CHANGELOG, and ROADMAP.

## 2026-02-24

### Added

- **In-app notifications (#7)**: Scheduler-driven notification engine checks every 5 minutes for event reminders (configurable lead time), overdue tasks, and upcoming birthdays. Deduplication via `notification_sent_log`. Per-user preferences: reminder toggle, reminder minutes (15/30/60), quiet hours. Full REST API with 8 endpoints. Frontend: NotificationCenter view with type-specific icons, relative timestamps, mark read, delete, and mark-all-read. Unread badge on sidebar, mobile header, and bottom nav with 30-second polling.
- **PWA foundation**: Web App Manifest (`manifest.json`), Service Worker with network-first strategy for HTML and cache-first for hashed static assets, app icons (192/512/maskable). iOS standalone mode meta tags. Installable as home screen app.
- **Alembic migration 0007**: `notifications`, `notification_preferences`, and `notification_sent_log` tables with indexes.

### Infrastructure

- **Multi-arch Docker images (#16)**: GitHub Actions workflow (`.github/workflows/docker.yml`) builds `linux/amd64` and `linux/arm64` images for both backend and frontend using Docker Buildx with QEMU emulation. Triggered on semver tags (`v*`) and manual dispatch. Images pushed to GHCR with `latest`, `x.y.z`, and `x.y` tags. GHA build cache for faster rebuilds.
- **Docker Compose GHCR references**: `docker-compose.yml` now includes `image:` fields pointing to `ghcr.io/itsdnns/tribu-backend` and `ghcr.io/itsdnns/tribu-frontend`. `docker compose pull` fetches pre-built images; `docker compose build` falls back to local Dockerfiles.

### Security

- **Cookie hardening**: Replaced hardcoded `secure=False` with configurable `SECURE_COOKIES` environment variable. Set to `true` when running behind a TLS reverse proxy.

### Changed

- **ARCHITECTURE.md**: Added notifications router, scheduler, PWA, notification models, multi-arch deployment details.
- **ROADMAP.md**: Restructured to align with vision document. Release 0.4-0.7 milestones replace old Phase 4-6 buckets. Marked notifications (#7) and backup/restore (#15) as complete.
- **SECURITY.md**: Added production deployment checklist (TLS, secure cookies, secrets, backups).

## 2026-02-23 (late)

### Added

- **Funding**: `.github/FUNDING.yml` with Ko-fi, PayPal, and GitHub Sponsors. Funding badges in README.
- **Issues**: #15 (Backup/Restore), #16 (Multi-Arch Docker), #17 (Customizable Nav) created.

### Fixed

- **Mobile shell quality** (#10): `viewport-fit=cover` for iOS safe area support, `_document.js` with `lang="de"`, safe area insets on bottom nav/sidebar/header, 44px touch targets on all interactive elements, bottom nav CSS grid with badge bubbles, overflow fixes on contacts grid/calendar/shopping panel. Tested at 375px and 390px.

## 2026-02-23

### Added

- **Shopping lists module**: Multi-list support (e.g. Grocery, Drugstore) with minimal item model (name + optional spec freetext). Tap-to-toggle between active and checked states. Checked items shown at bottom with count divider (Google Keep style). Bulk clear checked items. 8 REST endpoints with family membership checks. `shopping:read` and `shopping:write` scopes. Alembic migration 0004 for `shopping_lists` and `shopping_items` tables.
- **Shopping frontend**: ShoppingView with 2-column desktop layout (lists panel + items panel), horizontal scroll lists on mobile. `useShopping` hook with full demo mode support. i18n translations (EN/DE). Nav badge showing unchecked item count. Demo data with 2 sample lists (12 items total).
- **Personal Access Tokens**: Scoped PAT system with SHA-256 hash storage, prefix detection (`tribu_pat_`), expiration, and last-used tracking. Token CRUD API (create with plain token response, list, revoke). Max 25 tokens per user. Scope validation on all module endpoints. Alembic migration 0003.

### Security

- **Password validation**: Registration requires min 8 chars, 1 uppercase letter, 1 digit (max 128 chars, bcrypt-safe). Login enforces same length bounds. Frontend hint text shown below register password field.

### Changed

- **Admin demotion feedback**: Backend returns `role` in adult-toggle response. Frontend detects when setting a member to child demotes them from admin and shows an i18n notification.
- **AdminView CSS**: Last two inline styles migrated to `.admin-error` and `.admin-actions` CSS classes.

### Infrastructure

- **Alembic migrations**: Replaced raw SQL `on_startup()` with two idempotent Alembic migrations (initial schema + tasks extension). Fixed `sys.path` for Docker compatibility.
- **N+1 query fix**: Added `joinedload` to family member and membership queries in `families_router.py`.
- **Pagination**: Calendar events and tasks endpoints support `offset`/`limit` (default 50, max 200). Frontend shimmed to handle paginated responses.
- **Test fixes**: TasksView tests updated for redesigned component markup (checkbox divs, assignee initials, Lucide X icon).

### Added

- **UI redesign**: Complete visual overhaul based on approved prototype. CSS design system with glassmorphism, bento grid dashboard, stagger animations, mesh background, and grain texture. Three polished themes: Morning Mist (light), Dark, Midnight Glass (glassmorphism).
- **Complete i18n overhaul**: English as default language. All hardcoded German strings replaced with `t()` calls across every view, hook, and component (AuthPage, AppShell, DashboardView, CalendarView, TasksView, ContactsView, SettingsView, AdminView, useCalendar, useTasks).
- **Bilingual demo data**: `buildDemoData(lang)` generates locale-appropriate sample data for both English and German.
- **DOCSight-style sidebar**: Collapsible navigation (240px to 70px) with tooltips on collapsed icons and mobile overlay drawer.
- **Demo mode**: Interactive demo accessible from the auth page. Pre-loaded with realistic family data (4 members, 12 events, 10 tasks, 7 contacts, 3 birthdays). All CRUD operations work locally without a backend.
- **Frontend refactor**: Monolithic `pages/index.js` split into Context + Hooks + Views architecture. AppContext for global state, dedicated hooks for calendar and task logic, individual view components per screen.
- **CSS design system**: Global stylesheet (`styles/globals.css`) with CSS custom properties, `data-theme` attribute switching, responsive breakpoints (768px, 1100px), and utility classes for glass effects and animations.
- **Loading states**: Skeleton shimmer placeholders while initial data loads and during family switch. CSS `@keyframes shimmer` animation with dedicated `.skeleton-*` utility classes and `.loading-spinner`.
- **Tasks module**: Family-shared task list with CRUD, priorities (low/normal/high), due dates, assignees, status filter (all/open/done), and recurring tasks (daily/weekly/monthly/yearly). Completing a recurring task auto-creates the next instance.
- **Tasks i18n**: German and English translations for the tasks module
- **Tasks plugin manifest**: `tribu.tasks` feature manifest with menu entry (CheckSquare icon, order 25)

### Changed

- **AdminView**: Migrated from inline styles (`ui.card`, `ui.smallCard`, `ui.secondaryBtn`) to CSS classes (`glass-sm`, `settings-section`, `btn-ghost`, `profile-row`, etc.)
- **Theme rename**: Dark theme display name changed from "Dunkel" to "Dark" for consistency with English-first approach
- **Calendar locale**: Month labels and date formatting now respect the active language (was hardcoded `de-DE`)
- **Settings theme picker**: Visual preview cards with locale-aware descriptions instead of plain dropdown

### Security

- **Auth**: Replaced JWT token response with httpOnly cookie authentication (SameSite=Lax)
- **Auth**: Added `/auth/logout` endpoint to clear auth cookie
- **Auth**: Cookie-first authentication with Bearer token fallback for API testing
- **Auth**: Password validation enforced with a minimum of 8 characters plus an uppercase letter and digit
- **CORS**: Restricted to localhost, 127.0.0.1, and 192.168.x.x via regex pattern
- **CSV import**: Row limit (500), month/day range validation, email format check
- **Environment**: `DATABASE_URL` and `JWT_SECRET` required without fallback defaults (backend refuses to start)
- **Docker Compose**: Secrets (`JWT_SECRET`, `POSTGRES_PASSWORD`) parametrized via `.env` file

### Infrastructure

- **Docker**: Non-root user (`tribu`) in both backend and frontend containers
- **Docker**: Multi-stage frontend build (build step separated from runtime image)
- **Docker**: `.dockerignore` files for both services
- **Docker**: PostgreSQL and Valkey ports no longer exposed to host

### Added

- **Rate limiting**: 10/min for registration, 20/min for login (slowapi)
- **`.env.example`**: Template with generation hints for secrets

## 2026-02-20

### Added

- **Project foundation**: Scaffold with Docker Compose (PostgreSQL 16, Redis 7, FastAPI, Next.js 14)
- **Auth system**: Register, login, JWT sessions, profile image support
- **Family model**: Multi-family memberships with roles (admin, parent, child)
- **Calendar module**: Event CRUD API, monthly grid view with clickable days, dynamic day-detail panels, inline event forms
- **Birthday module**: Dedicated tracker scoped to family, auto-sync from contacts
- **Contacts module**: Family address book, CSV import with automatic birthday extraction
- **Dashboard module**: Summary API showing upcoming events and birthdays within 4 weeks
- **Plugin system**: Manifest spec v1 for features, themes, and language packs
- **Theme engine**: Switchable design tokens (Light, Dark, Midnight Glass)
- **i18n**: German and English, core + module-level language packs with lazy loading
- **App shell**: Modern sidebar navigation with Lucide icons
- **Role model**: First registered user auto-promoted to admin and adult
- **Architecture docs**: Architecture overview, plugin manifest spec, roadmap
