# Tribu

**Self-hosted family organizer** to tame the everyday chaos. Calendars, tasks, shopping lists, contacts, birthdays -- one place, your server, your data.

---

## Screenshots

### Desktop: Midnight Glass Theme

| Dashboard | Auth Page |
|-----------|-----------|
| ![Dashboard Midnight Glass](images/dashboard-midnight-glass.png) | ![Auth Page](images/auth-page.png) |

### Desktop: Morning Mist Theme

| Dashboard | Calendar |
|-----------|----------|
| ![Dashboard Light](images/dashboard-light.png) | ![Calendar Light](images/calendar-light.png) |

| Tasks | Shopping |
|-------|----------|
| ![Tasks Light](images/tasks-light.png) | ![Shopping Light](images/shopping-light.png) |

| Contacts | Settings |
|----------|----------|
| ![Contacts Light](images/contacts-light.png) | ![Settings](images/settings.png) |

### Mobile (390px)

| Dashboard | Shopping | Calendar |
|-----------|----------|----------|
| ![Mobile Dashboard](images/mobile-dashboard.png) | ![Mobile Shopping](images/mobile-shopping.png) | ![Mobile Calendar](images/mobile-calendar.png) |

---

## Getting Started

```bash
git clone https://github.com/itsDNNS/tribu.git
cd tribu/infra
cp .env.example .env
# Fill in JWT_SECRET and POSTGRES_PASSWORD (see README)
docker compose up --build
```

Open [localhost:3000](http://localhost:3000) and register. The first user becomes the family admin.

Want to explore first? Click **Try demo** on the login page -- no backend needed.

---

## Features

| Feature | Description |
|---------|-------------|
| **Dashboard** | Bento grid with today's events, open tasks, birthday countdowns, and family stats |
| **Calendar** | Month/week view, event dots, day-detail panel, quick event creation |
| **Tasks** | Priorities, due dates, assignees, recurring tasks, overdue tracking |
| **Shopping** | Multiple lists, tap-to-toggle items, name + spec fields, checked section with bulk clear |
| **Contacts** | Card grid with colored avatars, CSV import, birthday extraction |
| **Birthdays** | 4-week lookahead with countdown, auto-synced from contacts |
| **Themes** | Morning Mist (light), Dark, Midnight Glass (glassmorphism) |
| **i18n** | English and German out of the box, lazy-loaded per module |
| **Demo mode** | Try the full UI with realistic sample data, no server setup required |
| **Security** | httpOnly cookies, rate limiting, scoped PATs, non-root containers |

---

## Themes

Tribu ships with three themes you can switch in Settings:

| Theme | Style |
|-------|-------|
| **Morning Mist** | Warm light theme with soft surfaces |
| **Dark** | Subtle dark theme |
| **Midnight Glass** | Deep violet glassmorphism with mesh background |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16 (Turbopack), React 19, Lucide Icons, CSS custom properties |
| Backend | FastAPI, SQLAlchemy, Python 3.13+ |
| Database | PostgreSQL 16 |
| Cache | Valkey 8 (prepared for realtime features) |
| Deployment | Docker Compose |

---

## Documentation

| Document | Description |
|----------|-------------|
| [README](https://github.com/itsDNNS/tribu#readme) | Quick start, overview, and links |
| [Architecture](https://github.com/itsDNNS/tribu/blob/main/docs/ARCHITECTURE.md) | Backend modules, frontend patterns, security, API reference |
| [Plugin Spec](https://github.com/itsDNNS/tribu/blob/main/docs/PLUGIN-MANIFEST.md) | How to build feature, theme, and language plugins |
| [Roadmap](https://github.com/itsDNNS/tribu/blob/main/docs/ROADMAP.md) | Development phases and planned features |
| [Contributing](https://github.com/itsDNNS/tribu/blob/main/CONTRIBUTING.md) | Dev setup, project structure, PR guidelines |
| [Security](https://github.com/itsDNNS/tribu/blob/main/SECURITY.md) | Security policy and responsible disclosure |
| [Changelog](https://github.com/itsDNNS/tribu/blob/main/docs/CHANGELOG.md) | Release history |

---

## Support

If Tribu helps your family stay organized, consider supporting development:

- [Ko-fi](https://ko-fi.com/itsdnns)
- [PayPal](https://paypal.me/itsDNNS)
- [GitHub Sponsors](https://github.com/sponsors/itsDNNS)
