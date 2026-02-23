# Product Plan

## Vision

Tribu is the self-hosted open-source alternative to FamilyWall and similar apps.

Core promises:
- Centrally organize family life
- Full data control through self-hosting
- Modularly extensible through feature, theme, and language packs
- Mobile-first for everyday use

## Target Audience

**1. Families with high organizational needs**
Parents coordinating school, hobbies, doctors, and household tasks.

**2. Privacy-conscious users**
People who do not want sensitive family data in proprietary cloud silos.

**3. Self-hosting community**
Users looking for a customizable, open, integration-friendly solution.

## Problem Statement

Existing solutions are often:
- Expensive (subscription models)
- Limited in customization
- Not self-hosted
- Weak in integrations for homelab and open-source ecosystems

Tribu addresses exactly this gap.

---

## Product Principles

1. **Mobile first** -- every core function must be immediately usable on a smartphone
2. **Privacy by default** -- sensitive family and child data protected
3. **Modular architecture** -- features separated, addons possible, clearly defined interfaces
4. **Reliability first** -- stability and trust before feature overload
5. **Open core + community** -- clear contribution paths for external modules and themes

---

## Market Positioning

### Competitors

| App | Strengths | Weaknesses |
|-----|-----------|------------|
| **FamilyWall** | All-in-one approach, family calendar + lists + communication | Proprietary, subscription-focused, limited customization |
| **Cozi** | Excellent family calendar base | Less flexible for power users and self-hosting |
| **TimeTree** | Strong calendar collaboration | Not a complete Family OS |

### Tribu Differentiation

- Self-hosted open source
- Modular feature platform
- Theme and language packs
- Home Assistant and MQTT integration (planned)
- Clear data sovereignty for families

### Positioning Statement

> Tribu is the self-hosted open-source family hub for calendars, tasks, and everyday coordination with full data control, modularly extensible and mobile-first.

---

## Must-Have Scope

### Foundation
- Authentication and roles
- Family spaces and membership model
- Admin and adult logic
- Secure sessions and rate limiting

### Calendar
- Month and week view
- Dynamic day details
- Event creation directly on a day
- Recurring events
- Reminders

### Tasks and Shopping
- To-do lists
- Shopping lists
- Assignments, due dates, priority
- Recurring tasks

### Contacts and Birthdays
- Contact management
- CSV import
- Auto-sync birthdays from contacts
- Birthday reminders

### Notifications
- In-app and push notifications
- Configurable per user

### Settings
- Theme switching
- Language switching
- Profile image
- Privacy options

---

## Roadmap

### Release 0.4 -- Everyday MVP
**Goal:** Solid everyday MVP

- Calendar stabilization
- To-do and shopping lists module
- Contacts module polish
- Birthday reminder base
- Mobile UX refinement

**Acceptance criteria:**
A family can manage their daily life through Tribu without an external app. Mobile flows are low-friction.

### Release 0.5 -- Trust and Notification Layer
- Push notifications
- Recurring tasks and events
- Deepen roles and permissions
- Import/export base (CSV and ICS)

**Acceptance criteria:**
Reminders work reliably. Family onboarding under 10 minutes.

### Release 0.6 -- Community and Extensibility
- Plugin registry stub
- Theme marketplace stub
- Extended language pack loader
- Documented module SDK v1

**Acceptance criteria:**
External example module installable. External theme installable.

### Release 0.7 -- Integrations
- Home Assistant integration v1
- Optional MQTT events
- Calendar sync adapter

**Acceptance criteria:**
Core events from Tribu available as integration signals.

---

## Architecture Guidelines

- Core manages auth, family context, permissions, module registry
- Each feature as its own module
- No direct coupling between feature data models without a defined API
- i18n and theme tokens central, extensible per module

Target folder structure:
```
backend/app/core/
backend/app/modules/
frontend/modules/
frontend/i18n/core/ + frontend/i18n/modules/
frontend/themes/
```

---

## Security and Compliance Priorities

1. No JWT fallback secret
2. Auth rate limiting active
3. No unnecessarily exposed DB or Redis ports
4. Session security on httpOnly cookies
5. Audit log for critical changes
6. Privacy options for contacts and child profiles

---

## KPIs

**Product KPIs:**
- Active families per week
- Created events per family
- Completed task rate
- Reminder delivery rate

**Quality KPIs:**
- Crash-free sessions
- Average mobile load time
- Support issues per week

**Open Source KPIs:**
- External contributors
- Community module count
- Theme and language pack contributions

---

## What Does NOT Belong in the MVP

- Complex AI assistant features
- Comprehensive finance module
- Over-complex social feed mechanics

These come only after the core everyday experience is stable.

---

## Definition of Done per Feature

A feature is done when:
- Mobile and desktop UX usable
- Tests present
- i18n key coverage complete
- Theme token compatible
- Security review without critical findings
- Documentation updated
