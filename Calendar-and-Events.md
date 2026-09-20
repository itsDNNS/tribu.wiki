# Calendar and Events

Use the calendar for school events, appointments, training, routines, family plans, and anything that needs a date or time.

## What the calendar supports

- responsive month and week views, plus a chronological agenda
- event create, duplicate, edit, and delete
- recurring events with RRULE-compatible rules
- automatic family-member colors and manual event-color overrides
- event locations and map links
- curated family-friendly event icons
- birthday indicators in the calendar
- complete selected-day event cards on compact screens
- centered desktop dialogs and bottom panels on phones
- ICS import/export
- CalDAV sync through [Phone Sync](Self-Hosting#phone-sync-caldav--carddav)

## Good first setup

1. Add the next few real household events.
2. Use categories and colors for quick scanning.
3. Add event icons for common family events such as sports, dentist, school, music, swimming, errands, or travel.
4. Add locations when the event requires leaving the house.
5. Add recurring rules only for routines that are stable.
6. Add contacts with birthdays so birthday indicators appear automatically.

## Navigating and editing

Switch between **Month**, **Week**, and **Agenda**, move to the previous or next period, or return to **Today**. Use **Choose date** to jump directly to a date. The calendar follows your week-start preference; faded days at the edges of the month remain usable. Member filters help focus on one person's events.

The layout follows the available calendar width, not just the device type:

- In compact **Month**, all seven weekdays remain visible with colored event dots. Select a date to read its complete event cards below the grid.
- In compact **Week**, select a day from the day strip. **One day** focuses on that date; **Whole week** lists the week vertically.
- On wide screens, month and week retain their larger grids with event titles. Month view uses the complete week rows needed for that month.
- **Agenda** groups events by date, starting at the selected day. **Load another 14 days** extends the range.

Changing the window size preserves the selected date and an open form draft. Keyboard arrow navigation in the compact month can move across month boundaries.

Select a day to see its details, or select an event to inspect it. Creating and editing use a dialog with title, date, time, participants, location, color, and notes. New events start on the selected date. On phones, the editor opens as a bottom panel with a scrolling form and reachable actions. **More options** contains recurrence, an end date for multi-day events, all-day context, whole-family assignment, and event icons. A failed save leaves the draft open for correction or retry.

Deletion requires confirmation. For a recurring event, choose whether to remove only the selected occurrence or the whole series. Imported events and birthday indicators keep their read-only rules; child accounts keep their existing write restrictions.

## Family colors

New events use the assigned members' current profile colors by default. Events with several participants show a segmented accent, and whole-family assignments use all members. The member legend uses the same colors. Events with no known participants use the calendar's default color.

Choosing a color in the editor overrides automatic coloring for that event. Select **Family colors** to restore automatic coloring. Updating a member's profile color also updates the appearance of events that use automatic colors.

## Duplicating an event

Use **Duplicate event** on an event card when a new event should start with the same details.

1. Open the source event in the month or week view.
2. Select **Duplicate event**.
3. Adjust the prefilled title, date, time, location, assignment, color, or icon.
4. Select **Save** to create the copy.

Opening the duplicate form does not create an event. The new event is saved only after confirmation and remains independent from the source event. Imported calendar events can be used as templates, but the copy is created as a local Tribu event. Recurrence is not copied automatically.

## Phone sync expectations

Tribu supports CalDAV for calendar sync. Use a Personal Access Token as the DAV password.

Expected behavior:

- events created in Tribu can appear in a compatible phone calendar
- events created on a connected phone can sync back into Tribu when write scopes are enabled
- one family has one calendar URL
- reverse proxy rules must forward `/dav` and `/.well-known/caldav`

See [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav).

## Troubleshooting

### Events do not appear on the phone

- Check that the DAV URL is copied from **Settings > Phone sync**.
- Use your Tribu email as username and a Personal Access Token as password.
- Confirm the token has `calendar:read` or `calendar:write` scopes.
- Confirm your reverse proxy forwards `/dav` and `/.well-known/caldav` to the backend.

### Calendar looks too busy

- Use icons only for event types that need fast recognition.
- Keep colors consistent by category.
- Prefer recurring events for stable routines, not temporary plans.

### Birthdays look different from events

Birthdays come from the birthday/contact data model and are surfaced as calendar indicators. Normal events can use event icons and colors, but they remain calendar events.

## Related pages

- [Contacts and Birthdays](Contacts-and-Birthdays)
- [Notifications and Push](Notifications-and-Push)
- [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav)
- [Troubleshooting](Troubleshooting)
