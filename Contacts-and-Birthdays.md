# Contacts and Birthdays

Contacts and birthdays share one place under **Family → Contacts**. Every person is a contact, and a contact carries the birthday, including the year when you know it. Today, the calendar, the family overview, shared displays, reminders, and search all read birthdays from here.

## What contacts and birthdays support

- contact cards with name, email, phone, birthday, and the addresses and notes that phone sync brings along
- **Coming birthdays** at the top of the list, with the age a person turns when the year is known
- search, and a **Contacts** / **Birthdays** filter
- duplicate detection and merging
- linking a contact to the family member it is
- members' own birthdays in the list
- CSV import and export
- CardDAV sync through phone sync

## The contact list

- **Contacts** groups people by letter. **Birthdays** groups them by month.
- Select a contact to see everything about them. On wide screens the details open beside the list, with **Call**, **Email**, and **Edit** one tap away.
- Contacts that came from a phone show **From phone sync**.
- Adults add contacts with **Add Contact** and change them with **Edit Contact**. Children can view contacts.

A birthday needs a valid day and month. **Year (optional)** is used to show the age. You can enter 29 February without a year; with a year, it must be a leap year.

## Family members' birthdays

Members' own birthdays appear in the list automatically, marked as **family**. Each member stores their own birthday in **Settings → My account → Account**; it cannot be edited from the birthday list.

## Linking a contact to a family member

A phone may send a contact for someone who is already a member of the family. Tribu suggests a link when the contact and the member share an email address, the whole name, or the first name and the birthday. The contact then shows **Is this someone from the family?**:

- **Link** makes Tribu show them as one person with one birthday. The member's birthday counts for both. A member without a birthday takes the contact's birthday when it includes a year.
- **Different people** dismisses the suggestion; Tribu remembers this.
- A linked contact shows **Family member: …** and can be unlinked with **Unlink**.

## Duplicates

When Tribu finds contacts that look like the same person, the list shows **Possible duplicates: N** with **Review**. Reasons include **Same email**, **Same number** (the last nine digits), and **Same name**.

In the review, pick the contact to keep and select **Merge**. The other contact's numbers, addresses, notes, and birthday are added to it. **Different people** keeps both and stops suggesting them as duplicates.

## Import and export

Adults import and export contacts as CSV under **Settings → Family → Data**. An import completes contacts that already exist, instead of adding them twice, and reports **Completed existing: N**.

Import up to 500 data rows at a time; the header does not count. If you paste more, Tribu saves nothing and keeps your text so you can split it into smaller batches. Include the header in each batch.

Keep the CSV column names as they are, even when you use Tribu in another language. The import summary gives the row number for each warning. Rows without a name are skipped. If an email address has no @ sign or a birthday is invalid, Tribu leaves out that field and imports the rest of the contact. An existing birthday stays unchanged.

## Good first setup

1. Add core family contacts and their birthdays.
2. Ask each family member to add their own birthday in their account settings.
3. Import contacts from CSV if you already have a list.
4. Review possible duplicates and family member suggestions.
5. Set up CardDAV after the basic contact list looks right.

## Phone sync expectations

Tribu supports CardDAV for contacts. Use a Personal Access Token as the DAV password.

Expected behavior:

- contacts created or edited in Tribu appear in compatible clients
- contacts created in a connected client sync back when the token has write scopes
- birthdays keep their year in both directions
- fields Tribu does not show, such as organisation or addresses, round-trip unchanged
- one family has one address book
- reverse proxy rules must forward `/dav` and `/.well-known/carddav`

## Troubleshooting

### Contacts do not sync

- Check the server URL from **Settings → My account → Phone sync**.
- Use your Tribu email and a Personal Access Token.
- Confirm `contacts:read` or `contacts:write` scopes.
- Confirm reverse proxy routing for `/dav` and `/.well-known/carddav`.

### A birthday appears twice

The person probably exists as a contact and as a family member, or as two contacts. Use the family member suggestion or **Review** on the duplicates hint.

### Birthdays do not show in the calendar

- Confirm the contact or member profile has a valid day and month.
- Refresh the calendar.
- Check that you are viewing the correct family.

### Upgrading from an older version

Since September 2026, stand-alone birthday entries are contacts. The upgrade converts them automatically. See the [Changelog](Changelog).

## Related pages

- [Calendar and Events](Calendar-and-Events)
- [Gifts](Gifts)
- [Today and Navigation](Today-and-Navigation)
- [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav)
- [Troubleshooting](Troubleshooting)
