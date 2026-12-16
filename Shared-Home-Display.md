# Shared Home Display

Tribu can run on a kitchen tablet, hallway screen, wall display, or e-ink frame without signing in as a real family member.

This mode is built for shared household spaces where anyone nearby can see the screen. The display is treated as a **device identity**, not as a user account.

---

## Why this exists

A shared tablet should not require a parent, admin, or child account to stay signed in all day.

Using a normal account for a public household display creates avoidable problems:

- the tablet may expose personal profile, settings, notifications, or admin flows
- the account appears to belong to a real person in membership-related features
- assignments, rewards, birthday logic, and audit trails can become confusing
- removing access means changing or invalidating a real user's credentials

Shared Home Display solves that by pairing the tablet as its own display device.

---

## What the display shows

Every display uses the same layout, called the stage:

- **Fixed parts** stay in place so the screen can be read in passing: the clock and date, a greeting for the time of day, today's weather, **Next up** (the current or next event with who, when, and where), and a **timeline** with one lane per person.
- **Rotating areas** show one card at a time.

Cards for the areas on the right:

| Card | Shows |
|------|-------|
| **Meals** | today's planned meals, tomorrow's in the evening |
| **Shopping list** | unchecked items with their quantity or other details when given; when several lists have open items, each entry names its list |
| **Weather today** | the next hours and the first likely rain |
| **Don't forget** | one-off tasks that are overdue or due today or tomorrow; in the evening also routines that are still open |
| **Timetable (today)** | today's lessons with the current one marked, tomorrow's in the evening |
| **Coming up** | countdowns to birthdays and all-day events in the next 60 days |
| **Stars** | reward balances and the next reward for each child |
| **Birthdays** | birthdays in the next four weeks |

Cards for the wide area at the bottom: **People** (what is next for each person, and their routine progress or due tasks) and **This week**. The **Large bottom** layout adds **Timetable (week)**.

### Layouts

| Layout | What it does |
|--------|--------------|
| **Standard** | the stage as described above |
| **Large bottom** | the timeline makes room for a large bottom area, big enough for the week's timetable |
| **Tall right** | one tall area on the right instead of two, good for long lists |
| **Timetable only** | one school timetable fills the whole screen |

With **Large bottom**, **Keep the timetable up in the morning** shows only the week's timetable in the large area on school days between two times (default 06:30 to 08:00).

### Times of day

| Part | Default | What changes |
|------|---------|--------------|
| Morning | 05:30 to 09:00 | greeting and a focus on heading out |
| Day | 09:00 to 18:00 | today's plan |
| Evening | 18:00 to 22:00 | Next up, timeline, meals, and school look at tomorrow |
| Night | from 22:00 | like the evening, dimmed when the theme is **Dim at night** |

---

## What the display must not expose

The display runtime is designed to avoid sensitive personal and administrative data.

It does not expose:

- email addresses
- user IDs
- user roles or admin flags
- profile and settings flows
- notification center content
- calendar source URLs
- assignment internals and private metadata
- a normal authenticated app shell

People are referenced by their position in the member list. Profile pictures are sent as small 192 px images without camera metadata.

The display route also avoids the normal `/auth/me` and `/families/me` bootstrap calls, so a browser that happens to have a user session cookie does not silently fall back to that account.

---

## Runtime flow

```text
Admin creates display -> one-time pairing link -> display stores token locally
Display opens /display -> display token auth -> read-only household dashboard
Admin revokes display -> token rejected -> display stops authenticating
```

## Pair a display

1. Sign in as a family admin.
2. Open **Manage your family → Displays**, from the account menu behind your avatar or from **Settings → Family → Displays**.
3. Select **Add display**, enter a **Display name** such as `Kitchen Tablet`, and choose the **Display mode**: **Tablet** or **E-Ink**. Under **Member**, keep **All members** for a family display, or pick one person for a [personal display](#personal-displays).
4. Copy the pairing link. It is shown only once.
5. Open that link on the display device. The device stores the token locally and removes it from the visible address.
6. Install the page as an app from the browser menu (**Install app** or **Add to Home screen**) so it opens full screen straight into `/display`.

For tablet displays, the confirmation also shows the link as a QR code. Its hint mentions a Tribu app; this wiki does not cover any native app. On a tablet browser, open the pairing link directly.

For e-ink displays, the confirmation also shows the ready-made picture address for frames without a browser. See [E-ink frames without a browser](#e-ink-frames-without-a-browser).

If the link is lost, add a new display and remove the old one.

### Personal displays

A display paired for one member, for example a tablet in a child's room, shows only that person's day:

- events and countdowns assigned to them or to everyone; entries without an assigned person, such as imported calendar events, appear only on family displays
- their tasks, routines and school timetables; choosing a timetable in the layout cannot show someone else's plan
- their stars and the goal they chose
- meals and weather, which stay shared; the shopping list and birthdays stay empty

The display list shows who each display is for. The choice is fixed at pairing: to change it, remove the display and pair a new one. Removing the member from the family, the member leaving, or the account being deleted ends the display's access. Rejoining the family does not bring it back.

---

## Configure a display

Select **Configure layout** on a display to open its editor. Changes apply without pairing again.

- **Device**: **Display mode**, **Refresh interval** (on e-ink, **Turn page and refresh**), **Language** (**Device language** or a fixed language), **E-ink size**, and **Theme**: **Dim at night**, **Always light**, or **Always dark**
- **Layout**: the four layouts above, shown as small screens with a preview. For **Timetable only**, choose **Which timetable?** (**The first one** by default). With **Large bottom**, the **Timetable (week)** card shows one timetable per round, and **Keep the timetable up in the morning** sets the morning times.
- **Rotating areas**: tap an area to see its cards in order. Use **Add card**, move or remove cards, and set how often the area changes (15 seconds to 10 minutes, default every 60 seconds).
- **Behaviour**:
  - **Change one area at a time**: areas take turns so the screen stays calm
  - **Skip empty cards**: cards without content are left out
  - **Hold on touch**: tapping an area holds it for a minute; swiping turns it
- **Times of day**: when morning, evening, and night start

The cards change by the clock, so several displays in one home change together and a reload does not reset the rhythm. The clock follows **Your time format** (24 or 12 hours) on the [Manage your family](Settings-and-Administration#manage-your-family) overview.

## Weather

Weather is optional and off until a family admin chooses a place under **Manage your family → Displays → Weather on displays**. The place applies to all displays of the family. If a display uses the **Weather today** card without a place, its editor says so and offers the place search right there.

Forecasts come from [Open-Meteo](https://open-meteo.com/). Tribu sends only the place's coordinates; the place search sends what you type. Forecasts are cached for 15 minutes, and a failed forecast simply hides the weather.

---

## E-ink

In **E-Ink** mode the display is black and white, without animation or photos. Instead of rotating on a timer, every area turns one card per refresh (default every 10 minutes, at least 5). Small panels up to 900 px wide show the clock, Next up, the timeline, and two areas; larger panels show the full stage. The **Updated** time in a corner shows how fresh the data is.

This mode runs in any browser on the device, for example on e-readers with a browser.

### E-ink frames without a browser

Frames that download a picture instead of running a browser can fetch the same stage as a black-and-white PNG:

```text
GET /display/image.png
Authorization: Bearer <display token>
```

- **Token**: use the picture address shown when the e-ink display was created, or the token from the pairing link (the part after `?token=`). Prefer the `Authorization` header. Devices that cannot send headers may use `/display/image.png?token=...`, but query strings can end up in proxy logs.
- **Size**: `?format=compact` is 800 × 480, `?format=large` is 1200 × 825. Without it, the **E-ink size** from the editor is used.
- **Language**: the display language, otherwise `?lang=` or the request's `Accept-Language`, otherwise English.
- **Rhythm**: let the frame fetch once per refresh interval. The response carries it in the `X-Tribu-Refresh-Seconds` header.
- **Status**: `200` with a picture. A removed or unknown display gets a picture that explains it. A missing token returns `401`. If the frontend cannot reach the backend it returns `502`, so the frame keeps its last picture.

The picture is rendered by the frontend container and loads nothing from the internet. The path sits outside `/api`, so reverse proxies that send `/api` to the backend still reach it through the frontend.

---

## When the display cannot load

- **Offline or server unavailable**: the display keeps the last family day it loaded and marks it **Offline · last update …**. A server error never unpairs the device.
- **No saved data yet**: the display says whether Tribu is not answering or reports a server error, with its status, and tries again every 15 seconds until the family day shows.
- **Removed or invalid**: only a removed display or an unknown token clears the screen, and only once the device reaches Tribu and gets that answer. It then asks for a new pairing link. See [Revoking a display](#revoking-a-display).

Tablets stay awake while the display is visible, where the browser supports the Screen Wake Lock API. Portrait screens stack the stage vertically.

---

## Revoking a display

To remove access:

1. Sign in as a family admin.
2. Open **Manage your family → Displays**.
3. Find the display device.
4. Select **Remove**.

The server rejects the display's token immediately, and it never falls back to a user session. What the screen shows depends on whether it can reach Tribu:

- **Online:** at its next refresh, the display learns that it was removed, deletes its saved copy of the family day, and shows a removed-device message.
- **Offline:** the display cannot hear about the removal. It keeps showing the last family day it saved, marked **Offline · last update …**, until it reaches Tribu again. Removing a display cannot remotely wipe that saved copy.
- **E-ink frames without a browser** keep their last downloaded picture until they fetch a new one. The next fetch returns a picture that explains the display was removed.

Before you sell, give away, or repurpose a device, remove the display in Tribu **and** clear Tribu's site data in the device's browser (or reset the device or frame). On a frame, also delete the stored picture and the picture address.

---

## Security model

Shared Home Display uses a dedicated display token with a `tribu_display_` prefix.

Important properties:

- **Not a user:** the display has no email, password, membership, role, rewards, assignments, or profile.
- **Family-scoped:** the token is bound to one family at creation time, and optionally to one member of it. A personal display receives no user IDs, and the server filters its data before sending it.
- **Read-only runtime:** the display token is accepted only by display endpoints.
- **Separate auth boundary:** display tokens are rejected by normal user endpoints such as `/auth/me` and `/families/me`.
- **No user-token fallback:** normal JWTs and personal access tokens do not authenticate the display runtime.
- **Revocable:** admins can remove a display without touching any real user's account.
- **Hashed at rest:** display tokens are stored hashed in the database. The plaintext token is returned only once.

Anyone with the pairing link or picture address can show the family dashboard until you remove the display. Treat both like passwords.

---

## Recommended setups

| Device | Good fit | Tips |
|--------|----------|------|
| iPad or Android tablet | Kitchen or hallway command center | Install the display page as an app, use guided access or kiosk mode, keep it on the charger |
| Old laptop or mini PC display | Office or family planning screen | Keep the browser full screen and prevent sleep during active hours |
| E-reader with a browser | Quiet agenda view | Use **E-Ink** mode and a longer refresh interval |
| E-ink frame without a browser | Low-power wall frame | Use the picture address with the `Authorization` header |

Placement tips:

- use a dedicated browser profile on the device
- keep the screen in a shared area where display-safe information makes sense
- avoid pairing on devices used for personal browsing
- remove the display and clear the device's Tribu site data before repurposing or selling it

---

## Operational notes for self-hosters

- The display page is served at `/display`; the e-ink picture at `/display/image.png`.
- Pairing links include the display token as a `token` query parameter. After first load, the page removes it from the URL and stores it locally.
- The backend tracks when a display token is used, so admins can see stale or unused devices (**Last used**).
- Display settings are stored with the display device. The server normalizes them: unknown or misplaced cards are dropped, intervals are clamped, and missing values fall back to defaults. See [Configuration reference](#configuration-reference) for the fields.
- Back up the database normally. Display devices are regular records and are included with the rest of Tribu data.

If a display cannot load after an update, first check that the backend and frontend run the same version and that migrations have run.

---

## Configuration reference

The display editor writes these settings for you. Use this reference when you configure displays through the backend API, for example from an automation. All calls need a family admin; a personal access token needs `families:write` to change settings and `families:read` to read them.

- `POST /families/{family_id}/display-devices` creates a display from a `name` and optional settings. Its response contains the token, once.
- `PATCH /families/{family_id}/display-devices/{device_id}` changes `name`, `display_mode`, `refresh_interval_seconds`, or `layout_config`. Omitted fields retain their saved values, subject to normalization for the resulting display mode. A removed display, or one from another family, returns `404`. The response shows the device with its saved, normalized settings and never contains the token.

The backend's API documentation ([Self-Hosting: API documentation](Self-Hosting#api-documentation)) lists these request fields but describes `layout_config` only as an object. Its fields are described here.

| Field | Values | Default |
|-------|--------|---------|
| `display_mode` | `tablet` or `eink`; anything else becomes `tablet` | `tablet` |
| `refresh_interval_seconds` | Tablet 30 to 3600, e-ink 300 to 86400; values outside are clamped | 60 on tablets, 600 on e-ink |
| `layout_config` | The stage layout below | The example below |

### Layout

This example is the default layout:

```json
{
  "version": 2,
  "zones": {
    "a": { "cards": ["dinner", "shopping", "weather"], "interval_seconds": 60 },
    "b": { "cards": ["reminders", "school"], "interval_seconds": 60 },
    "c": { "cards": ["soon", "stars"], "interval_seconds": 60 },
    "d": { "cards": ["people", "week"], "interval_seconds": 60 }
  },
  "stagger": true,
  "skip_empty": true,
  "pause_on_touch": true,
  "day_parts": { "morning_start": "05:30", "morning_end": "09:00", "evening_start": "18:00", "night_start": "22:00" },
  "eink_format": "compact",
  "language": "auto",
  "theme_mode": "auto",
  "arrangement": "standard",
  "timetable_id": null,
  "timetable_pin": { "enabled": false, "from": "06:30", "until": "08:00" }
}
```

| Field | Meaning and values |
|-------|--------------------|
| `version` | Must be `2`. Without it, the whole layout falls back to the defaults. |
| `zones.a`, `zones.b`, `zones.c` | The areas on the right. `cards`: up to six of `dinner` (**Meals**), `shopping` (**Shopping list**), `weather` (**Weather today**), `reminders` (**Don't forget**), `school` (**Timetable (today)**), `soon` (**Coming up**), `stars` (**Stars**), `birthdays` (**Birthdays**). |
| `zones.d` | The wide area at the bottom. `cards`: `people` (**People**), `week` (**This week**), `timetable` (**Timetable (week)**). `timetable` is only shown with the `bottom_large` arrangement. |
| `interval_seconds` | Per zone, how long each card stays: 15 to 600 seconds. |
| `stagger`, `skip_empty`, `pause_on_touch` | `true` or `false`: **Change one area at a time**, **Skip empty cards**, **Hold on touch**. |
| `theme_mode` | `auto` (**Dim at night**), `light`, or `dark`. |
| `day_parts` | Start of morning, end of morning, start of evening, and start of night, each as 24-hour `HH:MM`. |
| `eink_format` | `compact` (800 × 480) or `large` (1200 × 825). |
| `language` | `auto` (the device language) or a language code such as `de` or `de-DE`. |
| `arrangement` | `standard`, `bottom_large` (**Large bottom**), `right_tall` (**Tall right**), or `timetable` (**Timetable only**). |
| `timetable_id` | The timetable that **Timetable only** shows; `null` means the family's first. |
| `timetable_pin` | **Keep the timetable up in the morning**: `enabled`, plus `from` and `until` as `HH:MM`. Applies only with `bottom_large`. |

How the server normalizes a layout:

- A `layout_config` you send replaces the saved one. Fields you leave out take the defaults above, not their previous values, so send the complete layout.
- Unknown cards, cards in the wrong zone, and repeated cards are dropped. A zone without a valid card gets its default cards.
- Intervals are clamped to their range. Invalid times, values, or a `timetable_id` that is not a positive number fall back to the default for that field.

### Weather place

The weather place belongs to the family and applies to all its displays. Reading it and searching places need `families:read`; changing it needs `families:write`.

- `GET /families/{family_id}/weather-location` returns `name`, `latitude`, and `longitude`, all `null` while weather is off.
- `PUT /families/{family_id}/weather-location` sets the place with `name` (1 to 120 characters), `latitude` (-90 to 90), and `longitude` (-180 to 180).
- `DELETE /families/{family_id}/weather-location` turns weather off.
- `GET /families/{family_id}/weather-location/search?q=...&lang=en` searches places through Open-Meteo's geocoder. `q` needs 2 to 80 characters and `lang` is a two-letter language code. Each result has `name`, `region`, `country`, `latitude`, and `longitude`. If the geocoder cannot be reached, the call returns `502`.

---

## When not to use display mode

Use a normal family member account when someone needs to:

- create or edit events
- manage shopping lists
- complete tasks as themselves
- access personal notifications
- change family settings
- administer members or integrations

Use display mode when the device should only show a shared, read-only household overview.

---

## Troubleshooting

### Pairing link was opened but the display still asks for a token

- Create a fresh pairing link under **Manage your family → Displays**.
- Open it once on the display device.
- Confirm the URL no longer shows the token after first load.
- Use a dedicated browser profile if another user session is confusing the device.

### The display says Tribu is not answering

Check that the server is running and reachable from the display's network. The display retries every 15 seconds on its own.

### The weather card is empty

Choose a place under **Weather on displays**. If a place is set, the forecast service may be unreachable; the card returns when it answers.

### Display stopped working after revocation

That is expected. Removed display devices must be paired again with a new link.

### Display data is stale

- Check the display's refresh interval.
- Confirm backend and frontend versions match after an update.
- Reload the page once.
- Check reverse proxy caching if a proxy sits in front of Tribu.

### Privacy checklist for shared spaces

- Do not pair display mode on a personal browsing profile.
- Avoid placing the screen where visitors can read private household context.
- Remove the display in Tribu and clear its site data before selling or repurposing the device; removal alone does not erase a copy saved on an offline device.
- Use display mode for read-only visibility, not for normal editing flows.

## Related pages

- [Week at a Glance and School Timetables](Weekly-Plan-and-School-Timetables)
- [Settings and Administration](Settings-and-Administration)
- [Self-Hosting](Self-Hosting)
- [Architecture](Architecture)
- [Security Policy](https://github.com/itsDNNS/tribu/blob/main/SECURITY.md)
