# Getting Started

Use this page when you are new to Tribu and want the shortest path from “what is this?” to a useful family setup.

## What Tribu is for

Tribu is a shared home base for a household. It keeps the everyday planning loop in one place:

- calendar events and family routines
- tasks and responsibility
- shopping lists
- contacts and birthdays
- reminders and notifications
- quick capture and household activity
- rewards, meal planning, recipes, gifts, and templates
- self-hosted operation with optional phone sync, Home Assistant, and wall display mode

## Fastest way to explore

1. Open Tribu.
2. Click **Try demo** on the login page.
3. Walk through the dashboard, calendar, tasks, shopping, contacts, rewards, and settings.
4. Decide whether you want to install it locally or on a server.

Demo mode uses local sample data and does not require a backend.

## First install path

1. Follow [Self-Hosting](Self-Hosting) and start the Docker Compose stack.
2. Open the frontend URL.
3. Register the first account. The first user becomes the family admin.
4. Create or review the family name.
5. Add at least one item in each core area:
   - one calendar event
   - one task
   - one shopping list item
   - one contact with a birthday
6. Visit Settings and decide whether to enable:
   - phone sync
   - push notifications
   - Home Assistant
   - wall display mode
   - SSO
   - backups

## Your family dashboard

The dashboard brings together the next event, today's overview, quick capture, tasks, meals, routines, birthdays, rewards, and recent household activity.

- **Today's meals** reads the family meal plan. Open the card to plan meals; loading and connection errors are shown separately from an empty day. Meal illustrations represent meal slots, not the exact recipe.
- **Tasks and daily routines** can be completed directly where your account has permission. Routine progress uses actual task completion, not sample counters.
- **Customize layout** lets you reorder cards. Existing saved layouts are preserved. Resetting restores the current default arrangement.

The dashboard adapts to phone, tablet, and desktop widths and supports light and dark themes. See [Quick Capture and Activity](Quick-Capture-and-Activity), [Tasks and Responsibilities](Tasks-and-Responsibilities), and [Meal Planning and Recipes](Meal-Planning-and-Recipes) for the underlying workflows.

## Make Settings your own

Settings starts with four cards. Change the theme, language, and first day of the week directly from the overview, or open a detail section for account, navigation, notifications, sync, integrations, and data controls. Use **All settings** to return to the overview, or the section selector to switch between details. Children and demo users see only the sections available to them.

- **Compact view** reduces dashboard spacing. The choice is saved in this browser.
- **Notification badge** shows or hides unread notification counts. It does not disable notifications or push delivery, and the choice is saved in this browser.
- Existing account, security, export, and sync controls remain in their detail sections. Full backup administration remains an admin function.

## Manage your family

Family admins can open **Admin** for six sections: Members, Invitations, Displays, Single Sign-On, Backups, and Audit Log.

- **Members:** search the family circle or filter adults and children. Use **Add member** or a profile's edit button to open a dialog. Permission changes require confirmation; child profiles cannot have admin rights, and you cannot remove yourself or change your own role here. Name and email are shown read-only; this dialog does not edit them.
- **Invitations:** create a link from **Invite** and filter existing invitations by status. Copy new links before leaving the section.
- **Displays:** pair a shared screen or edit its existing layout and refresh settings. See [Shared Home Display](Shared-Home-Display).
- **Audit Log:** search and filter loaded entries; use the load-more action for older activity.

The overview shows member, admin, invitation, and display counts, with a retry action when summary data cannot be loaded. Member and display dialogs adapt to phone screens. Failed member saves keep the draft open so you can correct the problem and retry.

## First-week checklist

| Day | Suggested setup |
|-----|-----------------|
| Day 1 | Add family members, core calendar events, recurring tasks, and shopping basics |
| Day 2 | Import or add contacts and birthdays |
| Day 3 | Set up phone sync if your family uses phone calendars or contacts |
| Day 4 | Enable backups and test downloading one archive |
| Day 5 | Pair a shared display if you have a kitchen tablet or hallway screen |
| Day 6 | Connect Home Assistant if you want sensors or automations |
| Day 7 | Review what actually helped and clean up unused modules |

## Recommended setup order

1. **Core household data:** calendar, contacts, birthdays, tasks, shopping.
2. **Confidence:** backups, update habit, reverse proxy, secure cookies.
3. **Convenience:** phone sync, push notifications, quick capture.
4. **Shared visibility:** wall display and dashboard layout.
5. **Integrations:** Home Assistant and webhooks.
6. **Optional planning layers:** rewards, meal planning, recipes, gifts, templates.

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
- [Troubleshooting](Troubleshooting)
- [Calendar and Events](Calendar-and-Events)
- [Shopping Lists](Shopping-Lists)
- [Shared Home Display](Shared-Home-Display)
- [Home Assistant](Home-Assistant)
