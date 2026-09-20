# Quick Capture and Activity

Quick capture is for household thoughts that should not get lost. Activity shows what changed recently.

## Quick capture

The dashboard provides a compact input with destination actions. **Task** creates a task, **Shopping** adds a shopping item, and **Note** saves a household note in the inbox. The event and meal actions open their planning views.

Use a note when someone needs to save a thought fast and decide later what it becomes.

A captured note can stay in the inbox or become:

- a task
- a shopping item
- a kept household note

Home Assistant can also send quick-capture notes through the integration package.

## Household activity

The activity feed gives the household a recent-history view across useful changes such as calendar, tasks, shopping, birthdays, quick capture, and integration-triggered events.

Use it when you want to answer:

- what changed today?
- who added this?
- did the Home Assistant/webhook action arrive?
- what was recently completed or updated?

## Privacy expectations

Activity is household context. Do not put secrets, credentials, or private URLs into item titles or notes. When asking for help, redact family names and personal details from screenshots.

## Troubleshooting

### Quick capture does not create a task or shopping item

- Confirm you selected the intended destination.
- Confirm your user has permission to create that item type.
- If using Home Assistant, confirm the token has `quick_capture:write`.

### Activity seems empty

- Make a new calendar, task, shopping, or quick-capture change.
- Refresh the activity view.
- Confirm you are in the correct family.

## Related pages

- [Home Assistant](Home-Assistant)
- [Webhooks](Webhooks)
- [Tasks and Responsibilities](Tasks-and-Responsibilities)
- [Shopping Lists](Shopping-Lists)
