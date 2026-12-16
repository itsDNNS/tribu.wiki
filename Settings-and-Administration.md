# Settings and Administration

Open **Settings** from the account menu behind your avatar. Settings are grouped by who they affect: this device, your account, or the whole family. Each row says what it changes.

## Settings levels

### This device

Applies only to the browser or installed app you are using:

- **Appearance**: **Match device** (follows the device's light or dark mode) or one of the themes: **Morning Mist**, **Dark**, **Garden**, **Garden Night**, **Harbour**, **Harbour Night**, **Hearth Day**, **Hearth**, **High Contrast**, or **Midnight Glass**. Picking a theme also picks its light or dark partner, so **Match device** stays in that pair
- **Language**: the interface language; it is also saved to your account so reminders reach you in this language
- **Week starts on**: Monday or Sunday for Calendar, Week at a glance, and Meal plan on this device. Changing the language keeps this choice. Weekly duty rotations still change on Monday
- **Compact view**: a little less spacing on Today
- **Notification badge**: shows or hides the unread count on the bell; it does not turn notifications off

### My account

Applies to you on all your devices:

- **Account**: profile, personal colour, profile picture, password, and [two-step sign-in](Two-Step-Sign-In)
- **Notifications**: reminders, quiet hours, and browser push. See [Notifications and Push](Notifications-and-Push).
- **Navigation**: the order of the pages within each area
- **Phone sync** and **API Tokens**: see [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav) and, for tokens used by AI assistants, [AI Assistants (MCP)](AI-Assistants-%28MCP%29). Not shown to children.

Changing your password under **Settings → My account → Account** signs you out on all devices. Sign in again with your new password. The same applies when you replace a temporary password. If this is your first visit, the welcome tour starts after you sign back in.

### Family

Applies to everyone in the current family. What you see depends on your role:

| Row | Who sees it | What it opens |
|-----|-------------|---------------|
| **Members** | family admins | Manage your family → Members |
| **Your family** | other members | Contacts |
| **Areas** | family admins | which optional areas the family uses |
| **Data** | adults | calendar and contact import, export, and feeds |
| **Store searches** | adults | retailer search links for the shopping list |
| **Displays**, **Sign-in**, **Backups**, **System** | family admins | the matching section of Manage your family |
| **Automation Webhooks** | adults | [Webhooks](Webhooks) |
| **Household notifications** | family admins | external notification destinations |
| **Audit Log** | family admins | Manage your family → Audit Log |

**About & Support** shows the running version, help links, and the people behind Tribu.

Open a row with **Open**. In a detail page, **All settings** returns to the overview and the section menu switches between details. The demo shows a reduced set of settings.

## Areas

Family admins choose which optional areas the family uses under **Settings → Family → Areas**. The same switches appear in the setup wizard.

Optional areas: **Week at a glance**, **Meal plan**, **Recipes**, **School timetables**, **Templates**, **Rewards**, and **Gifts**.

When an area is off:

- it disappears for the whole family from navigation, search, and the **+** forms
- the family overview drops stars or gift ideas that belong to it
- a bookmark to the area opens Today instead
- its content is kept and comes back when the area is switched on again

## Manage your family

Family admins open **Manage your family** from the account menu, or from a family admin row in Settings. It has seven sections: **Members**, **Invitations**, **Displays**, **Sign-in**, **Backups**, **System**, and **Audit Log**.

- **Members**: search the family circle or filter adults and children. Use **Add member** or a profile's edit button to open a dialog. Permission changes require confirmation. Child profiles cannot have admin rights, and you cannot remove yourself or change your own role here. A member signs in with an email address or, if they have none (for example a child), a username of 2 to 32 letters and digits. Name and sign-in are set when an account is created and cannot be changed afterwards, so the dialog shows them read-only. A failed save keeps the draft open so you can retry. The dialog can also reset a member's password or [two-step sign-in](Two-Step-Sign-In#lost-your-phone-and-your-recovery-codes).
- **Invitations**: create a link and filter existing invitations by status. Copy a new link before leaving the section.
- **Displays**: pair and configure shared screens, for the whole family or for one member. See [Shared Home Display](Shared-Home-Display).
- **Sign-in**: [require two-step sign-in](Two-Step-Sign-In#require-it-for-everyone) for every account with a password, and set up [Single Sign-On (OIDC)](Single-Sign-On-%28OIDC%29).
- **Backups**: see [Backup & Restore](Backup-&-Restore).
- **System**: server health. See [System health](#system-health).
- **Audit Log**: search and filter loaded entries; load more for older activity. Sign-ins and wrong two-step codes are listed too, under the **Sign-ins** filter.

The overview shows member, admin, invitation, and display counts, with a retry action when they cannot be loaded.

Under **Your time format** on the overview, family admins choose between **24 hours** and **12 hours**. The setting applies to all families on the server. Adults and children see the selected format, for example on Today and in the calendar.

Some sections affect the whole server, not just one family. **Sign-in**, **Backups**, **System**, and the server address setting under **Invitations** need the instance admin, which is the first registered owner account and a family admin.

## System health

**Manage your family → System** shows how the backend is doing:

- **Version**: the running backend version and when it started
- **Memory**: memory use of the backend against the container limit, if one is set
- **Unexpected restarts**: backend processes that stopped without shutting down in the last 7 days, for example after running out of memory

When the backend crashes three times within an hour, the instance admin gets a notification, and a push message if push is enabled. This happens at most once every six hours. The backend log shows the cause; see [Self-Hosting: Server health](Self-Hosting#server-health).

## Related pages

- [Today and Navigation](Today-and-Navigation)
- [Getting Started](Getting-Started)
- [Notifications and Push](Notifications-and-Push)
- [Two-Step Sign-In](Two-Step-Sign-In)
- [AI Assistants (MCP)](AI-Assistants-%28MCP%29)
- [Shared Home Display](Shared-Home-Display)
- [Self-Hosting](Self-Hosting)
