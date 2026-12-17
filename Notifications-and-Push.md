# Notifications and Push

Tribu has an in-app notification center and optional browser push notifications for reminders and household updates.

## What notifications support

- in-app notification feed behind the bell in the header
- unread count, mark read, **Mark all as read**, delete, and **Delete all** with Undo
- read notifications and outdated reminders that go away on their own
- real-time delivery to open apps through a server-sent event stream
- browser push through VAPID keys, per category
- reminder buttons in push messages: done, snooze, and add to list
- reminders in each person's chosen language
- external notification destinations through Apprise
- push diagnostics in settings

Tap an event assignment or event reminder under the bell to open the event in the calendar. For a repeating event, the reminder opens the occurrence it refers to. If the event is no longer available at that time, Tribu lets you know.

## Clearing the list

The bell panel and the notifications page both offer:

- **Mark all as read**, shown while something is unread
- **Delete all**, which removes every notification in the list

After **Delete all**, an **Undo** button stays for 10 seconds, also when you close the panel in the meantime. Notifications that arrive during those seconds are kept. If the delete fails, the notifications come back.

The trash button on a single notification deletes only that one.

## What goes away on its own

- **Read notifications** are removed 7 days after they were read. Unread ones stay until you read or delete them.
- **Time-bound reminders** disappear once they are no longer true, read or not:

| Reminder | Disappears |
|----------|------------|
| Timed event reminder, also a snoozed one | when the event starts |
| All-day event reminder, also a snoozed one | at the end of the event's first day, in the server's time zone |
| Birthday tomorrow, and a birthday without a gift | after the birthday |
| Meal with missing ingredients | after the day of the meal |
| Weekly duties heads-up | after the week it is about |
| Event assignment | after the event; for a repeating event, after its last date |

Lists and the unread count drop them right away. The server deletes them for good once an hour.

## Browser push requirements

- HTTPS in normal production use
- VAPID public key, private key, and claims email set in the backend environment
- backend recreated with `docker compose up -d` after changing VAPID variables
- browser permission granted by the user
- push enabled in **Settings → My account → Notifications**

On iPhone and iPad, Web Push works for installed Home Screen apps on supported iOS and Safari versions, not from every normal browser tab.

Signing out ends push on that device, so a shared tablet stops showing the previous person's reminders. The next person who signs in turns push on again for their own account.

## Recommended setup

1. Start with in-app notifications only.
2. Add VAPID keys to `.env`.
3. Apply the change with `docker compose up -d`, which recreates the backend with the new environment. `docker compose restart` does not apply `.env` changes.
4. Open **Settings → My account → Notifications** and run the push diagnostics.
5. Enable push per category instead of turning on everything at once.

## Push categories

| Category | Covers | Default |
|----------|--------|---------|
| **Calendar reminders** | upcoming events, based on your reminder time | on |
| **Task due reminders** | tasks that are due soon or overdue | on |
| **Birthdays** | birthday reminders, and a week before when no gift is planned yet | on |
| **Meal reminders** | the evening before a planned meal, what is not on the shopping list yet | on |
| **Weekly duties** | on Sunday evening, how many of the coming week's [weekly duties](Tasks-and-Responsibilities#weekly-duties) are yours (only when you have at least one) | on |
| **Rewards** | praise you receive, and wishes waiting for a grown-up | on |
| **Event assignments** | events where someone assigns you; when an event's people change, only newly added members hear about it | off |
| **Shopping changes** | shopping list updates | off |
| **Meal plan changes** | updates to planned meals | off |
| **Family changes** | important household and member updates, including children's suggestions | off |

Some reminders are only for grown-ups: meal reminders, gift reminders, the weekly duties heads-up, children's suggestions, and wishes waiting for a yes.

## Reminder buttons

Some push reminders carry buttons that work from the lock screen, without opening Tribu:

| Reminder | Buttons |
|----------|---------|
| Overdue task | **Done**, **Remind me in 1 hour** |
| Event | **Remind me in 1 hour**, **Don't remind me** |
| Meal with missing ingredients | **Add to list** |

- **Remind me in 1 hour** delivers the reminder again an hour later. Quiet hours are respected, and a task that was finished or an item that was deleted in the meantime stays quiet.
- **Don't remind me** turns off your reminders for a single event right away. For a repeating event it opens Tribu at the event, switching to its family if needed, so you can choose **Only this one** or **All repetitions**. A button from an event that was deleted in the meantime does nothing. The Android and iOS apps show the buttons they already knew.
- **Add to list** puts the missing ingredients on the family's first shopping list.
- Children can only finish their own tasks this way.
- Buttons expire after two days. Signing out everywhere also retires them.

In the in-app notification center, event reminders offer **Don't remind me** too (with **Only this one** or **All repetitions** for a repeating event) and an Undo; the other buttons only appear in push messages. Not every browser shows notification buttons; where they are missing, open the reminder in Tribu instead.

## Reminder timing and language

Calendar reminders go to every family member with reminders turned on, unless the event's creator chose **Remind only me**; then only that person is reminded and household destinations skip the event (see [Calendar and Events](Calendar-and-Events#who-gets-the-reminder)). Calendar reminders are checked once per minute in the server's time zone (`TZ`). They are sent with high urgency. A reminder for a timed event expires when the event starts. In push and in the app it shows the start time instead of a countdown, for example **Starts at 19:30**, with the date when the event is not today, so a delayed or later-read reminder never shows an outdated countdown. The time follows **Your time format** (24 or 12 hours) on the [Manage your family](Settings-and-Administration#manage-your-family) overview.

For a heads-up the night before a school trip or an early appointment, open **Settings → My account → Notifications**, leave reminders on, select **Also remind me the evening before (18:00)**, and save. This option is off by default. From 18:00 in the server's time zone, you get one extra reminder for each timed event starting tomorrow, including repeating events.

All-day events, such as bin collection, have no reminder at their start. To be reminded the evening before, select **Also for all-day events (18:00 the day before)** in the same place and save. This option is also off by default and works independently of the evening reminder for timed events. From 18:00 in the server's time zone, you get one reminder for each all-day event starting tomorrow, whether it was created in Tribu, imported, or subscribed. A repeating event gets one reminder per occurrence, a multi-day event one before its first day. The reminder shows the date instead of a time, for example **Apr 26 · all day**.

Quiet hours apply to all of these reminders, and so does turning off **My reminder** for an event, a single repetition, or all repetitions. If quiet hours end later that evening, the reminder can still arrive before midnight; if they last until midnight, it is skipped. If your usual reminder is already due, you get just that one. Both evening options affect only your account and add no messages to household destinations.

The weekly duties heads-up goes out on Sunday from 18:00. If quiet hours cover the whole evening, it arrives on Monday morning instead, until noon.

Reminders and their buttons use the language each person chose in **Settings → This device → Language**, which Tribu also saves to their account.

## Notification badge visibility

**Settings → This device → Notification badge** controls the unread count on the bell. This choice is stored in the current browser. It does not mark notifications as read or change in-app or push delivery.

## External notification destinations

Household admins can add Apprise-backed destinations from **Settings → Family → Household notifications**. Use them when reminders and household changes should also go to a household-owned channel such as Gotify, ntfy, Telegram, Matrix, Pushover, or email.

Destination event choices include:

- calendar reminders and event changes
- task reminders, assignments, and task changes
- birthdays and meal planning reminders
- shopping list changes and shopping item changes
- family membership or household changes

Important behavior:

- The API always creates Apprise destinations. It still returns `provider: "apprise"` for compatibility, and ignores legacy `provider` values sent on create.
- In-app notifications and browser push state are persisted before any external destination send runs.
- Shopping destination messages are sent only after the list or item change has been saved.
- Quiet hours suppress shopping destination sends only when every household member is currently in quiet hours.
- Saved destination URLs are encrypted for storage and are not shown back in Settings after creation.
- Destination hosts must resolve to globally routable addresses unless an admin explicitly allows a private host for a trusted self-hosted service.
- Use **Send test** on each destination before relying on it.
- If Apprise is missing or a destination fails, Tribu keeps first-party notifications working and records the destination result for troubleshooting.

Privacy notes:

- External platforms can receive household reminder text and delivery metadata.
- Backups can include encrypted destination URLs, so protect backups like application secrets.
- Public docs and screenshots should use placeholder URLs such as `ntfy://ntfy.sh/family-topic`, not real tokens.

## Troubleshooting

### Settings says server push is not configured

- Confirm `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_CLAIMS_EMAIL` are set.
- After changing `.env`, run `docker compose up -d` so the backend is recreated with the new values; `docker compose restart` keeps the old environment.
- Check backend logs for push configuration messages.

### Browser permission was denied

Use browser or operating system settings to reset notification permission for the site, then try again.

### Push works on desktop but not iPhone

Install Tribu to the Home Screen and try from the installed app. Confirm your iOS and Safari version supports Web Push for installed web apps.

### Reminders arrive late on Android

A successful send means the push service accepted the message, not that the phone showed it. For a web app installed from Chrome on Android, Chrome handles background push. If reminders arrive only when the phone wakes up, check Chrome's battery optimization setting for that phone. Offline devices and notification permissions also affect delivery.

### Reminders come at the wrong time

Set `TZ` for the backend to your household's time zone, for example `Europe/Berlin`. Without it, Tribu uses UTC. See [Self-Hosting: Configuration Reference](Self-Hosting#configuration-reference).

### A reminder button does nothing

The reminder may be older than two days, you signed out everywhere since, or the task was already finished or deleted. Open Tribu and act there.

## Related pages

- [Self-Hosting: Push Notifications](Self-Hosting#push-notifications-optional)
- [Self-Hosting: Household Notification Destinations](Self-Hosting#household-notification-destinations-optional)
- [Settings and Administration](Settings-and-Administration)
- [Calendar and Events](Calendar-and-Events)
- [Tasks and Responsibilities](Tasks-and-Responsibilities)
- [Troubleshooting](Troubleshooting)
