# Getting Started

Use this page when you are new to Tribu and want the shortest path from "what is this?" to a useful family setup.

## What Tribu is for

Tribu is a shared home base for a household. It keeps the everyday planning loop in one place:

- **Today**: the family's day as one timeline
- **Plan**: calendar, meal plan, recipes, school timetables, and the week at a glance
- **Lists**: shopping, tasks, and templates
- **Family**: the family overview, contacts and birthdays, rewards, and gifts
- reminders, push notifications, and one **+** field to capture anything
- self-hosted operation with optional phone sync, Home Assistant, and shared home displays

## Fastest way to explore

1. Open Tribu.
2. Select **Try demo** on the sign-in page.
3. Walk through Today, Plan, Lists, and Family.
4. Decide whether you want to install it locally or on a server.

Demo mode uses local sample data and does not need a backend. A few features that need a server, such as school timetables, recipes, templates, and the capture field, are not available in the demo.

## First install path

1. Follow [Self-Hosting](Self-Hosting) and start the Docker Compose stack.
2. Open the frontend URL. The setup wizard starts on a fresh installation.
3. Choose **Start fresh**, or **Restore from backup** to bring back an existing Tribu. Restoring requires `SETUP_RESTORE_TOKEN` in `.env`; see [Backup & Restore](Backup-&-Restore#restore-through-the-setup-wizard).
4. **Create your account**. The first user becomes the family admin and the instance admin.
5. **Name your family**.
6. Under **Preferences**, choose the appearance, the language, and which optional areas your family uses. You can change all of this later.
7. Add at least one item in each core area:
   - one calendar event
   - one task
   - one shopping list item
   - one contact with a birthday
8. Invite the rest of the family under **Manage your family → Invitations**.
9. Decide whether to set up:
   - phone sync
   - push notifications
   - a shared home display
   - Home Assistant
   - SSO
   - backups

Today shows a **Setup** hint with the first-week checklist until it is done.

## Find your way around

- [Today and Navigation](Today-and-Navigation) explains the four areas, the header, Today, the children's Today, and the family overview.
- [Quick Capture and Activity](Quick-Capture-and-Activity) explains the **+** field.
- [Settings and Administration](Settings-and-Administration) explains the settings levels, family areas, and **Manage your family**.

## First-week checklist

| Day | Suggested setup |
|-----|-----------------|
| Day 1 | Add family members, core calendar events, recurring tasks, and shopping basics |
| Day 2 | Import or add contacts and birthdays |
| Day 3 | Set up phone sync if your family uses phone calendars or contacts |
| Day 4 | Enable backups and test downloading one archive |
| Day 5 | Pair a shared display if you have a kitchen tablet or hallway screen |
| Day 6 | Connect Home Assistant if you want sensors or automations |
| Day 7 | Review what actually helped and switch off areas you do not use |

## Recommended setup order

1. **Core household data:** calendar, contacts, birthdays, tasks, shopping.
2. **Confidence:** backups, update habit, reverse proxy, secure cookies.
3. **Convenience:** phone sync, push notifications, installing the app.
4. **Shared visibility:** a shared home display.
5. **Integrations:** Home Assistant and webhooks.
6. **Optional planning layers:** rewards, meal planning, recipes, gifts, school timetables, templates.

## When to ask for help

Use [Discussions Q&A](https://github.com/itsDNNS/tribu/discussions/categories/q-a) for setup questions. Include:

- how you installed Tribu
- reverse proxy type, if any
- whether the frontend and backend containers are running
- what exact feature fails
- logs with secrets redacted

Never paste tokens, passwords, private URLs, real family data, or screenshots containing credentials.

## Related pages

- [Self-Hosting](Self-Hosting)
- [Today and Navigation](Today-and-Navigation)
- [Settings and Administration](Settings-and-Administration)
- [Troubleshooting](Troubleshooting)
- [Shared Home Display](Shared-Home-Display)
- [Home Assistant](Home-Assistant)
