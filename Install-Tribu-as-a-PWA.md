# Install Tribu as an App

Tribu is a Progressive Web App (PWA). You can install it from the browser and use it from the home screen.

Use this guide when you want the everyday Tribu experience on a phone, tablet, kitchen device, or desktop launcher.

This wiki covers the self-hosted backend, the web app, and this installable PWA. It does not describe or promise a native app.

---

## What the PWA gives you

Installed Tribu opens in a focused app window and keeps the same self-hosted server, account, permissions, and family data as the web app.

Good fits:

- quick access to Today, the calendar, lists, and the family areas
- home screen shortcuts for shopping and new entries
- sharing text and links from other apps into Tribu, where the platform supports it
- browser push notifications when your server and browser support them
- shopping check-offs and finished or deleted tasks that wait for the network while the app stays open

Limits:

- no background sync and no full offline editing; see [Offline behavior](#offline-behavior)
- shortcuts, sharing into Tribu, and push depend on the browser and operating system
- iOS installation and push depend on Safari and the installed Home Screen app

---

## Install on Android

Chrome and many Chromium-based Android browsers support PWA installation.

1. Open your Tribu URL in Chrome.
2. Sign in normally.
3. If Chrome offers **Install app**, use it.
4. If no banner appears, open the browser menu and choose **Add to Home screen** or **Install app**.
5. Launch Tribu from the new home screen icon.

Tips:

- Install prompts depend on browser heuristics, HTTPS, and whether the app has been used recently.
- If the prompt does not appear immediately, keep using Tribu in the browser and try the menu option.
- Android push support depends on browser permissions and server-side Web Push configuration.

---

## Install on iPhone or iPad

Safari installs PWAs manually through the share sheet.

1. Open your Tribu URL in Safari.
2. Tap **Share**.
3. Choose **Add to Home Screen**.
4. Confirm the name and tap **Add**.
5. Open Tribu from the home screen icon.

Notes for iOS:

- The Chromium-style install prompt is not available on iOS.
- Push notifications require a supported iOS or iPadOS version and the installed Home Screen web app.
- iOS may reclaim local browser storage under pressure, so do not treat the device as the only copy of important family data.

---

## Install on desktop

Chrome, Edge, and some other desktop browsers can install Tribu.

1. Open your Tribu URL.
2. Use the browser install icon in the address bar, or open the browser menu.
3. Choose **Install Tribu** or **Install this site as an app**.
4. Pin it to the dock, launcher, taskbar, or start menu if desired.

---

## Navigation on a phone

The tab bar at the bottom shows **Today**, **Plan**, **+**, **Lists**, and **Family**. An area opens the page you used last; switch between its pages with the chips below the header. Your avatar in the header opens the account menu with **Settings**, family switching, dark mode, and **Log out**. See [Today and Navigation](Today-and-Navigation).

**+** opens the capture sheet. Children get **Suggest something** instead.

Calendar, Week at a glance, and the meal plan adapt to the width available to their content. A tablet with an open sidebar can therefore use the phone layout. Phone forms open as bottom panels; wide-screen forms stay centered.

---

## Shortcuts and sharing

### Home screen shortcuts

Where the browser and operating system support app shortcuts, for example a long press on the app icon of a Chrome-installed app on Android, the installed app offers:

- **Start shopping**: opens the shopping list in shopping mode
- **New shopping item**: opens **+** with shopping selected
- **New event**: opens **+** with an event selected
- **Today**: opens Today

The shortcut runs once the family has loaded. For children, the **New** shortcuts only open the app.

### Share into Tribu

The installed app registers as a share target. Where the platform supports this, Tribu appears in the system share sheet of other apps. Sharing text or a link opens **+** with the shared title, text, and link filled in, up to 2000 characters. Children get the text in their suggestion sheet.

Support depends on the browser and the operating system:

- On Android, it works for Tribu installed from Chrome or another Chromium-based browser that supports share targets.
- Safari, on iPhone, iPad, and Mac, and Firefox do not support share targets for installed web apps.
- On desktop, availability depends on the browser and on whether the operating system offers a share sheet for installed apps. Install Tribu from a supporting Chromium-based browser to try it.

For current browser details, see MDN's [share_target compatibility table](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/share_target#browser_compatibility). If Tribu does not appear in the share sheet, copy the text and paste it into **+**.

---

## Offline behavior

Tribu is **online-first**. It keeps a few actions working through short connection drops, but it is not an offline app.

What works without a network:

- The app shell and an offline page load when the network drops.
- Data already visible in the open page stays visible.
- **Checking off a shopping product** and **finishing a task** stay done on screen, show **Waiting for network**, and are sent automatically once the connection is back.
- **Deleting a task** also waits for the network after its six-second undo time. The task stays hidden, but there is no **Waiting for network** marker for it.
- An offline banner appears after a few seconds without a connection, so a short dropout stays quiet. **Back online** follows when the connection returns.

Limits:

- Waiting actions live in the open page. Keep Tribu open until it reconnects. If you close the app or reload the page first, they are not sent: check the item again, finish the task again, or delete the task again.
- Only these actions wait. Everything else, including adding or editing tasks, events, and shopping products, and removing shopping products, needs a connection and does not wait for it.
- A server that answers with an error does not count as offline; the action fails right away.
- There is no background sync, no full offline copy of family data, and no conflict resolution for edits several people make while offline.

The [Shared Home Display](Shared-Home-Display) keeps its own offline copy of the last family day.

---

## Updates

When the server runs a newer Tribu version, the app switches to it on its own, but only when nothing can be lost:

- no dialog is open and no field is focused or holds typed text
- the device is online and nothing is still [waiting for the network](#offline-behavior)
- the app is in the background, has not been touched since it loaded, or was left alone for two minutes

The app then reloads into the newer version.

While you are busy, the app shows **New version available** with **Update** instead. Select **Update** to switch right away once you have finished what you are doing, or ignore it and the switch happens later on its own.

If something looks stale after a server update, close all Tribu tabs and windows and reopen the installed app.

---

## Push notifications

Browser push needs three things:

1. A browser and platform that supports Web Push.
2. Server-side push configuration, including VAPID settings.
3. User permission for notifications on the current device and browser.

See [Notifications and Push](Notifications-and-Push) for setup, reminder buttons, and troubleshooting.

Lock screens are visible to people nearby, so keep notification categories conservative.

---

## Shared home displays are different

The [Shared Home Display](Shared-Home-Display) is intentionally isolated from normal personal-session PWA behavior. It installs as its own full-screen app from the display page.

A kitchen tablet or wall display should use display pairing, not a parent account left signed in. Display routes avoid the normal personal app bootstrap so they do not accidentally load user sessions, notifications, or private account state.

---

## Troubleshooting

### I do not see an install prompt

- Check that Tribu is served over HTTPS.
- Use the browser menu and look for **Install app** or **Add to Home screen**.
- On iOS, use Safari and the Share menu.
- Make sure the browser supports PWA installation.

### Shortcuts or sharing do not appear

- Check that your platform supports app shortcuts and share targets for installed web apps.
- Browsers pick up shortcut and share changes from the app manifest at their own pace. Reinstalling the app can help.

### The installed app opens the wrong server

- Remove the installed app icon.
- Open the correct Tribu URL in the browser.
- Install again from that URL.

### Push does not work

- Confirm the server has Web Push configured.
- Check browser notification permissions.
- On iOS, confirm you are using the installed Home Screen app on a supported version.
- See [Notifications and Push](Notifications-and-Push) and [Troubleshooting](Troubleshooting).

### The app says I am offline but the network works elsewhere

- Reload the app.
- Check the reverse proxy and backend health.
- Try the same URL in a normal browser tab.
- If only the installed app is stale, close it fully and reopen it.
