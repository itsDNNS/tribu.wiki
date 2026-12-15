# Quick Capture and Activity

Quick capture is for household thoughts that should not get lost. Activity shows what changed recently.

## Capture with +

Select **+** in the phone tab bar, or **+ New** in the header on wide screens. The sheet starts with one field: type what you want to add and Tribu suggests what to create.

Examples:

| You type | Tribu suggests |
|----------|----------------|
| `Tomorrow 3 pm dentist Max` | an event tomorrow from 15:00 to 16:00, assigned to Max if Max is a family member |
| `Take out the bins every Tuesday` | a weekly task starting next Tuesday |
| `2 kg apples` | a shopping item with the quantity `2 kg` |
| `milk, bread, eggs` | three shopping items |
| `Call the school` | a task, or the default kind of the page you are on |

How the field reads text:

- **A time** makes an event. Without an end time, the event lasts one hour.
- **A quantity, or a product the catalog knows**, without a date or person, makes a shopping item.
- **A date, a repetition, or a family member's first name** makes a task.
- Anything else uses the default for the page you are on: shopping on the Shopping page, an event in the calendar, otherwise a task.
- Several lines, or a comma list of products such as `milk, bread, eggs`, become several entries.

Before you save, each entry shows its date, time, people, quantity, and repetition. Use the small buttons beside an entry to change it into an **Event**, **Task**, **Shopping** item, or **Note**. Then select **Add** (or **Add 3** for several entries). Entries that fail stay in the field with a message so you can try again.

Shopping items go to the family's first shopping list. A **Note** goes to the household inbox.

**Or use a form** below the field opens the full **Event**, **Task**, **Shopping**, or **Meal** form.

### Limits

- The field understands German and English words for days, times, and repetition, such as `tomorrow`, `next week`, `every Tuesday`, `morgen`, or `15 Uhr`. In other interface languages, use the forms or a date such as `12.10.`.
- It runs on your device; nothing is sent to an outside service.
- The field is not available in the demo. The forms are.

## Children suggest, adults confirm

Children do not create events, tasks, or shopping items directly. Their **+**, and **Suggest something** on their Today, opens **Suggest something** instead: each line becomes a suggestion in the household inbox.

Children can also open the suggestion form from the meal plan or a recipe. The form starts with one ingredient per line. Edit or remove lines before sending.

The family's adults get a notification such as **Suggestion from Lena**. On Today, the **Inbox** hint names the child behind each suggestion. Notes that adults capture stay anonymous.

## The inbox

Open notes and suggestions appear on Today as **N quick notes open**. Select **Review** to see them, then turn each one into a **Task** or **Shopping** item, or dismiss it.

Home Assistant can also send notes to the inbox. See [Home Assistant](Home-Assistant).

## Sharing into Tribu

On platforms that support it, the installed app appears in the system share sheet. Text or a link shared from another app opens **+** with the text filled in. Children get it in their suggestion sheet. See [Install Tribu as an App](Install-Tribu-as-a-PWA#shortcuts-and-sharing) for where this works.

## Household activity

Activity lists recent household changes, such as calendar, task, shopping, birthday, quick capture, and integration events. Each entry is phrased in the reader's language. Older entries from before September 2026 may still show the original English summary.

Find it under **Family → Overview → Recent activity**. **See all** opens the full history.

Use it when you want to answer:

- what changed today?
- who added this?
- did the Home Assistant or webhook action arrive?
- what was recently completed or updated?

## Privacy expectations

Activity is household context. Do not put secrets, credentials, or private URLs into item titles or notes. When asking for help, redact family names and personal details from screenshots.

## Troubleshooting

### The field picked the wrong kind

Use the buttons beside the entry to switch it to **Event**, **Task**, **Shopping**, or **Note** before you select **Add**. For full control, use **Or use a form**.

### Quick capture does not create a task or shopping item

- Confirm your user has permission to create that item type. Children can only suggest.
- If using Home Assistant, confirm the token has `quick_capture:write`.

### Activity seems empty

- Make a new calendar, task, shopping, or quick-capture change.
- Refresh the page.
- Confirm you are in the correct family.

## Related pages

- [Today and Navigation](Today-and-Navigation)
- [Home Assistant](Home-Assistant)
- [Webhooks](Webhooks)
- [Tasks and Responsibilities](Tasks-and-Responsibilities)
- [Shopping Lists](Shopping-Lists)
