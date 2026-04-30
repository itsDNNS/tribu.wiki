# Notifications and Push

Tribu has an in-app notification center and optional browser push notifications for reminders and household updates.

## What notifications support

- in-app notification feed
- unread count
- mark read, read all, and delete
- SSE stream for real-time notification delivery
- browser push through VAPID keys
- per-category push preferences
- push diagnostics in settings

## Browser push requirements

- HTTPS in normal production use
- VAPID public key, private key, and claims email set in the backend environment
- backend restarted after changing VAPID variables
- browser permission granted by the user
- user enabled push in settings

On iPhone and iPad, Web Push works for installed Home Screen apps on supported iOS/Safari versions, not from every normal browser tab.

## Recommended setup

1. Start with in-app notifications only.
2. Add VAPID keys to `.env`.
3. Restart the backend.
4. Open Settings and run the push diagnostics.
5. Enable push per category instead of turning on everything at once.

## Troubleshooting

### Settings says server push is not configured

- Confirm `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_CLAIMS_EMAIL` are set.
- Restart the backend after changing `.env`.
- Check backend logs for push configuration messages.

### Browser permission was denied

Use browser or operating system settings to reset notification permission for the site, then try again.

### Push works on desktop but not iPhone

Install Tribu to the Home Screen and try from the installed app. Confirm your iOS/Safari version supports Web Push for installed web apps.

## Related pages

- [Self-Hosting: Push Notifications](Self-Hosting#push-notifications-optional)
- [Calendar and Events](Calendar-and-Events)
- [Tasks and Responsibilities](Tasks-and-Responsibilities)
- [Troubleshooting](Troubleshooting)
