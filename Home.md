# Tribu

**The self-hosted family organizer that makes a busy household feel under control.** Today's plan, shared calendar, tasks, shopping lists, meals, contacts, birthdays, rewards, gifts, and reminders in one calm home base, on your server, with your data.

---

## Choose your path

| I want to... | Start here | What you get |
|--------------|------------|--------------|
| Understand Tribu in a few minutes | [Getting Started](Getting-Started) | A guided tour and first-week checklist |
| Find my way around the app | [Today and Navigation](Today-and-Navigation) | Today, Plan, Lists, Family, the header, and the family overview |
| Install Tribu on my server | [Self-Hosting Guide](Self-Hosting) | Docker Compose, reverse proxy, image tags, updates, rollback, server health |
| Install Tribu as an app | [Install Tribu as an App](Install-Tribu-as-a-PWA) | PWA installation, shortcuts, sharing, and offline limits |
| Sync phones | [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav) | CalDAV calendars, CardDAV contacts, and optional task sync |
| Use a kitchen tablet or wall display | [Shared Home Display](Shared-Home-Display) | A safe read-only household screen, including e-ink frames |
| Connect Home Assistant | [Home Assistant](Home-Assistant) | Sensors, quick capture, webhook automations, and a dashboard card |
| Set up SSO | [Single Sign-On (OIDC)](Single-Sign-On-%28OIDC%29) | Authentik, Zitadel, Keycloak, or generic OIDC login |
| Connect a local AI assistant | [AI Assistants (MCP)](AI-Assistants-%28MCP%29) | Ollama, llama.cpp, LM Studio, or Open WebUI with a scoped token |
| Back up or restore | [Backup & Restore](Backup-&-Restore) | Admin backups, setup restore, Compose commands, and rollback notes |
| Contribute | [Contributing](Contributing) | Contributor routing, architecture links, and docs contribution ideas |

Need help or want to share a setup?

- **Questions and setup help:** [Discussions Q&A](https://github.com/itsDNNS/tribu/discussions/categories/q-a)
- **Ideas and early product feedback:** [Discussions Ideas](https://github.com/itsDNNS/tribu/discussions/categories/ideas)
- **Show your setup or screenshots:** [Discussions Show and tell](https://github.com/itsDNNS/tribu/discussions/categories/show-and-tell)
- **Reproducible bugs or scoped feature requests:** [Issues](https://github.com/itsDNNS/tribu/issues)
- **Sensitive security reports:** [Security Policy](https://github.com/itsDNNS/tribu/blob/main/SECURITY.md)

---

## Why Tribu?

Most family organizer apps split everyday life across too many places: one calendar here, a shopping app there, tasks in chat, birthdays somewhere else, and household knowledge spread across everyone's heads. Tribu brings those moving parts together in one self-hosted home base your family can actually use.

It is built for the real rhythm of household life: seeing the day, planning the week, sharing responsibility, keeping shopping in sync, and making sure important dates do not quietly disappear.

- **Self-hosted and privacy-respecting:** keep your family data on hardware you control
- **The day at a glance:** Today shows events, tasks, meals, routines, and birthdays in one timeline
- **Capture in one line:** type `Tomorrow 3 pm dentist` or `2 kg apples` and Tribu suggests what to create
- **Made for the whole family:** children get their own Today, can suggest things, and collect stars
- **Safe for kitchen tablets and wall screens:** pair a dedicated display device instead of leaving a parent account signed in
- **Syncs with devices people already use:** CalDAV and CardDAV for phones and compatible clients
- **Easy to explore before committing:** interactive demo mode with realistic sample data, no backend required
- **24 interface languages and extensible:** with manifest-based themes, language packs, and module metadata

## What you can do after 10 minutes

- run Tribu with Docker Compose
- create the first admin user and household
- add a few calendar events, contacts, birthdays, tasks, and shopping items
- try the demo with realistic family data
- decide whether to add phone sync, push notifications, a wall display, or Home Assistant next

---

## Product guide

| Topic | Use it for |
|-------|------------|
| [Getting Started](Getting-Started) | Tour, first install, first-week setup, and recommended order |
| [Today and Navigation](Today-and-Navigation) | The four areas, Today, the children's Today, and the family overview |
| [Quick Capture and Activity](Quick-Capture-and-Activity) | The **+** field, children's suggestions, the inbox, sharing into Tribu, and household activity |
| [Calendar and Events](Calendar-and-Events) | Events, recurrence, colours, icons, ICS import and feeds, and DAV sync expectations |
| [Week at a Glance and School Timetables](Weekly-Plan-and-School-Timetables) | Planning the family week and keeping school timetables |
| [Tasks and Responsibilities](Tasks-and-Responsibilities) | Due-date groups, recurrence, swipe and undo, offline check-offs, and child restrictions |
| [Shopping Lists](Shopping-Lists) | Shared lists, swipes, shopping mode, categories, recipe sources, and store searches |
| [Meal Planning and Recipes](Meal-Planning-and-Recipes) | Weekly meals, suggestions, ingredient preview, recipe import, and meal reminders |
| [Contacts and Birthdays](Contacts-and-Birthdays) | One place for contacts and birthdays, duplicates, and family member links |
| [Rewards](Rewards) | Stars, wishes, family goals, and praise |
| [Gifts](Gifts) | Gift ideas and wishes around people and occasions, and their privacy rules |
| [Notifications and Push](Notifications-and-Push) | In-app feed, push categories, reminder buttons, external destinations, and troubleshooting |
| [Settings and Administration](Settings-and-Administration) | Settings levels, family areas, Manage your family, and system health |
| [Household Templates and Setup Checklist](Household-Templates-and-Setup-Checklist) | First-week templates and setup checklist |
| [Webhooks](Webhooks) | Outbound event subscriptions, test deliveries, and integration patterns |
| [Mobile Daily Snapshot API](Mobile-Daily-Snapshot-API) | Compact daily context for lightweight clients |

## Operator and integration docs

| Topic | Use it for |
|-------|------------|
| [Self-Hosting Guide](Self-Hosting) | Installation, reverse proxy, configuration, image tags, updates, rollback, server health, phone sync, and push |
| [Backup & Restore](Backup-&-Restore) | Backup contents, Admin schedules, setup restore, Compose commands, restore drills, and external storage |
| [Shared Home Display](Shared-Home-Display) | Pairing, configuring, and operating display devices and e-ink frames |
| [Home Assistant](Home-Assistant) | REST sensors, quick capture, webhooks, and dashboard example |
| [Single Sign-On (OIDC)](Single-Sign-On-%28OIDC%29) | OIDC provider setup and login behavior |
| [AI Assistants (MCP)](AI-Assistants-%28MCP%29) | The MCP endpoint for local AI models, tokens, client setup, and what stays out |
| [Troubleshooting](Troubleshooting) | Central support checklist for install, login, reverse proxy, DAV, push, display, and integrations |
| [Architecture](Architecture) | Module boundaries, runtime flows, and contributor orientation |
| [Design and Frontend Guidelines](Design-and-Frontend-Guidelines) | Design tokens, themes, layout, accessibility, and where UI code lives |
| [Plugin Manifest](Plugin-Manifest) | Current manifest metadata and future extension direction |
| [Roadmap](Roadmap) | What is shipped now, what is next, what is not planned, and how to influence priorities |
| [Changelog](Changelog) | Release history and upgrade notes |

---

## Screenshots

The screenshots that used to be on this page showed the former dashboard and navigation, which Tribu replaced in September 2026. They were removed so they do not mislead. The [README](https://github.com/itsDNNS/tribu#readme) shows the current Shared Home Display.

## Support and community

If Tribu helps your family stay organized, consider supporting development.

- [Ko-fi](https://ko-fi.com/itsdnns)
- [PayPal](https://paypal.me/itsDNNS)
- [GitHub Sponsors](https://github.com/sponsors/itsDNNS)

Starring the repo, opening scoped issues, improving docs, joining Discussions, or sharing a setup screenshot all help make the project stronger.
