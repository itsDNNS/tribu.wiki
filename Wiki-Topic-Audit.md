# Wiki Topic Audit

This page records the documentation audit status from issue #293 and gives future maintainers a quick map of what is current, what was refreshed, and what should be watched for drift.

## Current status

| Page | Status | Notes |
|------|--------|-------|
| Home | Current, refreshed | Now routes users by journey and links major product/operator topics |
| Getting Started | New topic added | First-week guide and recommended setup order |
| Self-Hosting | Needs refresh, refreshed | Fixed optional env table and added first-run, deployment, update, and production checklists |
| Backup & Restore | Needs refresh, refreshed | Added included/not included table, restore drill, external storage, and failure guidance |
| Architecture | Outdated, refreshed | Updated module overview and moved exact endpoint truth to `/docs` and `/redoc` |
| Plugin Manifest | Needs refresh, refreshed | Clarifies current metadata vs future plugin marketplace direction |
| Shared Home Display | Current, refreshed | Added recommended setups, troubleshooting, and privacy checklist |
| Home Assistant | Current, refreshed | Added complete quick-capture and webhook examples plus expected sensor states |
| Single Sign-On (OIDC) | Current, refreshed | Added provider field mapping and lockout-prevention checklist |
| Roadmap | Needs refresh, refreshed | Added Now, Next, Later above historical phases |
| Changelog | Current, refreshed | Added upgrade decision guidance and links to operations docs |
| Contributing | Current, refreshed | Added docs contribution path |
| Calendar and Events | New topic added | User guide for calendar, icons, birthdays, and DAV expectations |
| Tasks and Responsibilities | New topic added | User guide for tasks, assignments, recurrence, and child restrictions |
| Shopping Lists | New topic added | User guide for shopping lists, live sync, reusable items, and templates |
| Contacts and Birthdays | New topic added | User guide for contacts, birthdays, CSV, and CardDAV |
| Notifications and Push | New topic added | User guide for notification center, browser push, and diagnostics |
| Quick Capture and Activity | New topic added | User guide for capture inbox and activity feed |
| Rewards | New topic added | User guide for family token economy |
| Meal Planning and Recipes | New topic added | User guide for weekly meal planning and recipe/shopping flow |
| Gifts | New topic added | User guide for gift ideas, status, prices, and privacy expectations |
| Household Templates and Setup Checklist | New topic added | User guide for templates and onboarding checklist |
| Webhooks | New topic added | User guide for outbound event subscriptions and safe integration setup |
| Troubleshooting | New topic added | Central support page for install, login, reverse proxy, DAV, push, display, backups, and integrations |

## Drift checks for future releases

- Compare `docker/.env.example` and `docker/docker-compose.yml` against [Self-Hosting](Self-Hosting).
- Compare backend routers and models against [Architecture](Architecture).
- Compare feature pages against the visible frontend navigation and settings tabs.
- Check Discussions category links before changing support routing.
- Keep exact API schemas in `/docs` and `/redoc` instead of copying full endpoint tables into the Wiki.
- Do not publish real tokens, secrets, private URLs, family data, webhook IDs, VAPID keys, or credentials.

## Related issue

- [#293 Audit and expand Wiki topic pages](https://github.com/itsDNNS/tribu/issues/293)
