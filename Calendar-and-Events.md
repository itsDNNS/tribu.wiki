# Calendar and Events

Use the calendar for school events, appointments, training, routines, family plans, and anything that needs a date or time. The calendar lives under **Plan → Calendar**.

## What the calendar supports

- an agenda under a week strip on phones; month, week, and agenda views on wide screens
- event create, duplicate, edit, and delete
- recurring events, including several weekdays per week and rules such as the 2nd Thursday of a month or the last Monday of May
- multi-day and all-day events
- automatic family-member colours and manual event-colour overrides
- event locations and map links
- curated family-friendly event icons
- birthday indicators
- ICS import and export, and ICS feed subscriptions
- CalDAV sync through [Phone Sync](Self-Hosting#phone-sync-caldav--carddav)

## Good first setup

1. Add the next few real household events.
2. Use colours and icons for quick scanning, for example for sports, dentist, school, music, swimming, errands, or travel.
3. Add locations when the event requires leaving the house.
4. Add recurring rules only for routines that are stable.
5. Add contacts with birthdays so birthday indicators appear automatically.

## Navigating

**On a phone**, the calendar opens on the agenda under a week strip:

- Swipe the strip, or use the arrows, to move by week. Each day in the strip shows dots for its events.
- Pull the strip down, or use its **Month** toggle, to open the month. **Week** closes it again.
- Select a day to jump the agenda to it. **Load another 14 days** extends the agenda.

**On wide screens**, switch between **Month**, **Week**, and **Agenda**. Month and week show event titles in their day cells; month uses as many full week rows as the month needs.

In every layout:

- **Today** returns to the current day, and **Choose date** jumps to any date.
- The person chips filter the calendar to one family member, or **All**.
- The calendar follows your week-start setting in **Settings → This device**.

The layout follows the width available to the calendar, not just the device type, so a tablet with an open sidebar can use the phone layout.

## Creating and editing

Create events with **+** (in the phone tab bar, or **+ New** in the header on wide screens). The one-line field understands entries such as `Saturday 10 am football Lena`; see [Quick Capture and Activity](Quick-Capture-and-Activity). **Or use a form** opens the event editor.

The editor has a title, date, time, **Who is joining?**, **Location**, colour, and **Notes**. **More options** contains recurrence, an **End date** for multi-day events, all-day, **The whole family**, and event icons. On phones the editor opens as a bottom panel. A failed save keeps the draft open for correction or retry.

Members you add under **Who is joining?** get a notice that you assigned them; see the **Event assignments** category in [Notifications and Push](Notifications-and-Push#push-categories). When you change an event's people later, only the newly added members are notified, not the ones who were already assigned.

### Who gets the reminder

By default everyone in the family who has reminders turned on is reminded of every event. When you create an event, tick **Remind only me** below **Who is joining?** to be the only one reminded; this applies to every repetition of the event, and household notification destinations stay silent for it. Only the person who created the event can change this; other members see **Only *name* gets a reminder.** and can still edit everything else. If that person has left the family, everyone is reminded again. Phone sync and calendar imports cannot set it and do not reset it.

Everyone can also take themselves off an event's reminders, without leaving **Who is joining?**. Open the event and use **My reminder**: a single event has a switch; a repeating event offers **On**, **Off for this one**, and **Off for all repetitions**. When all repetitions are off, choosing **On** or **Off for this one** brings the other repetitions back. This works for every member, including children and members who cannot edit the event, and only changes your own reminders. You can also turn a reminder off right from the notification, see [Reminder buttons](Notifications-and-Push#reminder-buttons).

You can also turn on [evening reminders](Notifications-and-Push#reminder-timing-and-language) for tomorrow's events: one option covers timed events, a separate one covers all-day events such as bin collection. Turning off **My reminder** for an event or a single repetition silences all of its reminders for you.

Select an event to see its details. On Today, tapping an event opens the same details in place, with **Show in calendar**.

Deletion requires confirmation. For a recurring event, choose **Only this event** or **All events**. Adults can also edit and delete events imported from an ICS file, see [Editing imported events](#editing-imported-events). Subscribed events and birthday indicators keep their read-only rules; child accounts keep their existing write restrictions.

## Recurring events

In **More options**, **Recurring** offers:

- **Daily**
- **Weekly** and **Every 2 weeks**, with **Repeat on** to choose several weekdays
- **Monthly**, **Monthly on the same weekday** (for example the 2nd Thursday), and **Monthly on the last same weekday** (for example the last Friday)
- **Yearly**, **Yearly on the same weekday** (for example the 4th Thursday of November), and **Yearly on the last same weekday** (for example the last Monday of May)

**Repeat until** sets an end date, or choose **Forever**.

To change a repeating event you created in Tribu or imported from a file, open any occurrence, select **Edit**, and choose what to change:

- **Only this event** changes just the occurrence you opened. Use it to move one practice session, change its location, or update its title, notes, or participants. The other occurrences keep their usual details. Anyone who turned off **My reminder** for that occurrence stays muted if you move it.
- **All events** edits the series. The editor shows the date and times of the first event in the series, even if you opened a later date. Changing the location or the start and end times applies to every occurrence, including earlier ones, and the series keeps its start. Choose a different date only if you want to move the start of the series. An occurrence you edited on its own keeps its own details.

For example, if weekly practice began on 15 December, open the 22 December session, choose **All events**, and change the times to 18:15 and 19:30. Both sessions get the new times, and the series still starts on 15 December.

## Family colours

New events use the assigned members' current profile colours by default. Events with several participants show a segmented accent, and whole-family events use all members. Events with no known participants use the calendar's default colour.

Choosing one of the twelve colours in the editor overrides automatic colouring for that event. Select **Family colors** to restore automatic colouring. Changing a member's profile colour also updates events that use automatic colours.

## Duplicating an event

Use **Duplicate event** when a new event should start with the same details.

1. Open the source event.
2. Select **Duplicate event**.
3. Adjust the prefilled title, date, time, location, assignment, colour, or icon.
4. Select **Save** to create the copy.

Opening the duplicate form does not create an event. The copy is independent from the source event. Imported events can be used as templates, but the copy is a local Tribu event. Recurrence is not copied.

## Import, export, and feeds

Adults find calendar import, export, and feeds under **Settings → Family → Data**:

- **Import** reads an ICS file, or pasted ICS text, once. You can add an optional **Name**, a **Color**, and an **Event icon** for its events, for example **Trash / waste** for a bin collection calendar. **Preview import** shows how many events Tribu would create, update, or skip; **Import ICS** imports them. After the import, Tribu shows the actual counts for all three, even when it created no new events, and the calendar and dashboard update right away.
- **Export** downloads the family calendar as ICS.
- **Subscriptions** add an external ICS feed. **Subscribe / refresh feed** fetches a feed once. Feeds saved with **Save and refresh feed** appear under **Managed feeds**; the server refreshes active managed feeds about every six hours, and **Refresh** fetches one immediately.

If you import an unchanged Tribu export into the same family, the preview counts the events created in Tribu as updates. They stay editable and keep their assignments and reminders. If an entry belongs to a Tribu event whose title or start has changed since the export, Tribu skips it so your event in Tribu is not overwritten.

Re-importing the same file updates its events in place, matched by their UID. A colour or icon you leave unset keeps the current one. The name is set again on every import, so enter it each time. Events you deleted in Tribu come back with the next import of the file.

Feeds are one-way: changes in Tribu do not go back to the feed.

Imported and subscribed events show where they come from: the name of the file or feed, or **Imported** / **Subscribed** when it has none. Subscribed events take their title, time, place and repetition from the source calendar, so change them there.

- **Feed name:** under **Managed feeds**, select the pencil on a feed, enter a name of up to 200 characters, and select **Save**. The feed's events show the new name right away, without a refresh, also while the feed is offline. **Cancel** keeps the current name.
- **Feed colour:** choose a colour when adding a feed, or change it later under **Managed feeds**. It applies at once to all events from that feed. An event's own colour takes priority, and **Family colors** goes back to automatic colouring.
- **Assignment:** adults can assign family members to an imported or subscribed event in its details, in Calendar and Today. The assignment stays in Tribu and survives feed refreshes. For a recurring feed event it applies to the whole series, and newly imported changed occurrences take it over. Children can see the assignment but not change it.

What imports keep:

- changed single occurrences of a recurring series, such as one moved or cancelled training
- series that change from one date onward
- weekly rules on several days, and monthly or yearly rules by weekday
- series with a fixed number of occurrences, which end after the last one
- multi-day all-day events, events that use a duration instead of an end time, and locations

An event with a repetition rule Tribu cannot represent, such as every third week, is imported once without repetition and listed as a warning, instead of repeating on wrong dates.

By default, feeds must use public addresses. Self-hosters can allow feeds on the local network with `SUBSCRIPTIONS_ALLOW_PRIVATE_NETWORKS`; see [Self-Hosting](Self-Hosting#optional).

A feed may be up to 1 MiB and bring up to 500 events. Self-hosters can raise both limits with `ICS_FEED_MAX_BYTES` and `ICS_MAX_EVENTS`.

### Editing imported events

Adults can edit events imported from an ICS file like their own events, in Tribu or from a phone over CalDAV. Changing details such as the title, time, place, notes, repetition, colour, or icon makes the event a local Tribu event: it loses its source label, and later imports of the file skip it, so your changes stay. If you edit only one occurrence of a repeating event, the rest of the series still receives updates. Changing assignments or reminder settings keeps the event linked to the file. Children cannot edit imported events.

## Phone sync expectations

Tribu supports CalDAV for calendar sync. Use a Personal Access Token as the DAV password.

Expected behavior:

- events created in Tribu can appear in a compatible phone calendar
- events created on a connected phone sync back into Tribu when the token has write scopes
- editing an event made in Tribu on the phone updates that event instead of creating a copy
- alarms, links, and other details a calendar app adds to an event are kept and come back to the phone; Tribu itself shows title, time, place, notes, and repetition
- phones that support incremental sync only download what changed since their last sync
- events imported from a file can be edited from the phone; as in Tribu, changing their details protects them from re-imports
- subscribed events cannot be changed from the phone; change them in their source calendar
- one family has one calendar
- reverse proxy rules must forward `/dav` and `/.well-known/caldav`

See [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav).

## Troubleshooting

### Events do not appear on the phone

- Check that the server URL is copied from **Settings → My account → Phone sync**.
- Use your Tribu email as username and a Personal Access Token as password.
- Confirm the token has `calendar:read` or `calendar:write` scopes.
- Confirm your reverse proxy forwards `/dav` and `/.well-known/caldav` to the backend.

### An imported feed shows warnings

The feed contains repetition rules Tribu cannot represent. Those events are imported once, without repetition. For a file import, edit the event in Tribu and choose a supported repetition. For a subscription, change the rule in the source calendar.

When you import a file again, events you edited in Tribu are listed as skipped, so your changes are not overwritten.

### Calendar looks too busy

- Use the person chips to look at one person.
- If reminders for other people's events are too many, turn off **My reminder** on those events, or ask the others to tick **Remind only me** on their own events (see [Who gets the reminder](#who-gets-the-reminder)).
- Use icons only for event types that need fast recognition.
- Prefer recurring events for stable routines, not temporary plans.

### Birthdays look different from events

Birthdays come from contacts and member profiles and appear as calendar indicators. They are not calendar events. See [Contacts and Birthdays](Contacts-and-Birthdays).

## Related pages

- [Today and Navigation](Today-and-Navigation)
- [Contacts and Birthdays](Contacts-and-Birthdays)
- [Week at a Glance and School Timetables](Weekly-Plan-and-School-Timetables)
- [Notifications and Push](Notifications-and-Push)
- [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav)
- [Troubleshooting](Troubleshooting)
