# Wiki Topic Audit

This page records which source version the Wiki was last checked against, the status of each page, and the checks to repeat when Tribu changes.

## Last full check

| Item | Value |
|------|-------|
| Source checked | `main` at [`c70989d`](https://github.com/itsDNNS/tribu/commit/c70989d5aed54f3c39402931e794d3da2e38fe8c), committed 2026-10-01 |
| Latest release tag at that commit | `v2026-09-30` |
| Commit range reviewed | every first-parent commit from 2026-09-02 to 2026-10-01 |
| Wiki checked on | 2026-10-04 |

Pages were compared with the frontend views and translations (for UI labels), backend routers, models, migrations, and tests, `docker/` configuration, and the repository docs. Where repository docs and code disagreed, the Wiki follows the code.

## Page status

| Page | Status | Notes |
|------|--------|-------|
| Home | Updated | Links every page; screenshots of the former dashboard removed |
| Getting Started | Updated | Setup wizard, areas, and links to the new navigation pages |
| Today and Navigation | New | Four areas, header, Today, children's Today, family overview |
| Settings and Administration | New | Settings levels, family areas, Manage your family, system health |
| Week at a Glance and School Timetables | New | Week board, print, timetable view and editor |
| Quick Capture and Activity | Updated | One-line capture, children's suggestions, inbox, sharing, activity in the hub |
| Calendar and Events | Updated | Phone agenda and week strip, person chips, recurrence options, ICS import and feeds, DAV behaviour |
| Tasks and Responsibilities | Updated | Due-date groups, swipes, postpone, undo, next occurrence, offline check-offs |
| Shopping Lists | Updated | Rows and swipes, shopping mode and shopper presence, categories, catalog language, item sources, photos |
| Meal Planning and Recipes | Updated | Morning/Noon/Evening slots, suggestions, ingredient preview, cooking view, recipe import, meal reminders |
| Contacts and Birthdays | Updated | Contacts carry birthdays, duplicates, member links, members' birthdays |
| Gifts | Updated | Ideas and wishes, occasions, budgets, link previews, privacy rules and limits |
| Rewards | Updated | Stars, wishes, goals, family goals, praise |
| Notifications and Push | Updated | Push categories, reminder buttons, meal and gift reminders, timing, settings paths |
| Install Tribu as an App | Updated | Web/PWA scope, new navigation, shortcuts, share target with browser and OS limits, offline actions (including task deletion) and limits |
| Shared Home Display | Updated | Stage, layouts, editor, theme, weather, e-ink picture, QR pairing, error states, revocation versus the copy saved on offline devices |
| Self-Hosting | Updated | Compose ports, configuration variables, split proxy note, image tags, migration-aware rollback, API documentation route, server health, workers, DAV behaviour |
| Backup & Restore | Updated | Instance admin path, worker scheduling, required setup restore token, secrets contained in the dump, migration-aware rollback |
| Troubleshooting | Updated | Health, restarts, proxy paths, offline check-offs, display states, changed navigation |
| Architecture | Updated | Router prefixes, processes, outbound requests, frontend areas, shared case files, where the API documentation lives |
| Changelog | Updated | v2026-09-27 to v2026-09-30 and unreleased fixes; earlier entries unchanged |
| Roadmap | Updated | Current overview limited to backend, web app, and PWA; historical phases unchanged |
| Single Sign-On (OIDC) | Updated | Navigation paths and instance admin; links point to the Wiki |
| Home Assistant | Updated | Token path; `birthday.created` and member birthdays notes |
| Webhooks | Updated | Settings path, adult-managed, `birthday.created` note |
| Household Templates and Setup Checklist | Updated | Where the checklist and templates live now |
| Plugin Manifest | Updated | Example replaced with the real calendar manifest |
| Contributing | Updated | Link to this page; screenshot guidance |
| Mobile Daily Snapshot API | Updated | Endpoint path and the route to the API documentation |
| Wiki Topic Audit | Updated | This page |

## Drift checks for future releases

Repeat these before or after each release:

- **Navigation and labels:** compare `frontend/lib/navigation.js` and `frontend/i18n/en.json` with page paths such as **Settings → Family → Areas**. Search the Wiki for old paths after a navigation change.
- **Settings:** compare the rows in `frontend/components/settings/index.js` and the admin sections in `frontend/components/admin/index.js` with [Settings and Administration](Settings-and-Administration).
- **Self-hosting:** compare `docker/docker-compose.yml` and `docker/.env.example` with the variable tables in [Self-Hosting](Self-Hosting). Note which variables the reference Compose file actually passes to the backend.
- **Proxy paths:** compare `frontend/next.config.js` rewrites and backend router prefixes with the reverse proxy examples and [Troubleshooting](Troubleshooting).
- **Image tags:** compare `.github/workflows/docker.yml` with [Self-Hosting: Image tags](Self-Hosting#image-tags).
- **Migrations:** list new files in `backend/alembic/versions/`. Note data-converting or dropping migrations in the [Changelog](Changelog) upgrade notes.
- **Push and reminders:** compare `backend/app/core/notification_preferences.py` and `notification_actions.py` with [Notifications and Push](Notifications-and-Push).
- **PWA:** compare `frontend/public/manifest.json` and `frontend/public/sw.js` with [Install Tribu as an App](Install-Tribu-as-a-PWA), especially shortcuts, share target, and offline claims.
- **Displays:** compare card keys, layouts, and defaults in `backend/app/core/display_layouts.py` and the editor labels with [Shared Home Display](Shared-Home-Display).
- **Webhook events:** check which routes emit each documented event name.
- **Languages:** check the count in `frontend/lib/i18nLanguages.json` against Home and Architecture.
- **Scope:** this Wiki covers the self-hosted backend, the web app, and the PWA. Do not document or promise a native app, and do not link to repositories that are not public.
- **API detail:** keep exact schemas in the backend's API documentation (see [Self-Hosting: API documentation](Self-Hosting#api-documentation)) instead of copying endpoint tables into the Wiki. Check that the documented route to `/docs`, `/redoc`, and `/openapi.json` still works with the reference Compose file.
- **Rollback:** compare the latest migration of each release; image-only rollback is only possible when it is unchanged.
- **Offline actions:** check which actions use `sendWhenOnline` in `frontend/hooks/` before changing offline statements.
- **Screenshots:** only add screenshots rendered from the current app with synthetic data, and remove or label them when the UI changes.
- **Public safety:** do not publish real tokens, secrets, private URLs, family data, webhook IDs, VAPID keys, or credentials.

## History

- [#293 Audit and expand Wiki topic pages](https://github.com/itsDNNS/tribu/issues/293) created the topic pages in 2026.
- The check recorded above brought the Wiki up to date with the September 2026 releases.
