# Shopping Lists

Use shopping lists for shared grocery and household lists that need to stay in sync while people are in different places.

## What shopping supports

- multiple lists
- add, rename, delete, and clear checked items
- explicit check controls with a short-lived Undo action
- newest checked items first
- category suggestions and consistent category spelling
- a hideable category overview showing only open items
- progress indicators
- real-time sync through WebSocket
- reusable checked items for common household purchases
- quick capture conversion into shopping items
- ingredients pushed from meal planning
- shopping templates
- optional family-configured store searches

## Good first setup

1. Create one main grocery list.
2. Add common items your family buys every week.
3. Use the check control beside an item while shopping. Tapping its name does not check it off.
4. Keep checked items to reuse them on the next trip, or use **Clear checked** if you no longer need them.
5. Add a second list only when it has a clear purpose, such as pharmacy, hardware store, or school supplies.

## Categories and checking items

Start typing a category when adding or editing an item to see existing family categories. Choose a suggestion, or enter a new category. Matching ignores capitalization and surrounding spaces, so variants such as `Dairy` and ` dairy ` use the existing spelling. Older items are grouped together without rewriting their saved category text.

The category overview counts only open items. Categories disappear from the overview when their last open item is checked. Use **Hide category overview** or **Show category overview** to hide or restore the overview. Individual category groups can still be collapsed separately.

Checked items appear with the most recently checked first. After changing an item's checked state, **Undo** briefly lets you reverse that action. Switching lists or a conflicting update can dismiss Undo; it does not overwrite a newer checked state. You can always use an item's check control to change its current state explicitly.

## Store searches

Adults can add search addresses for any retailer under **Settings → Store searches**. Each entry needs a store name and an address containing the literal `{query}` placeholder.

To create one:

1. Open the retailer website and search for any item.
2. Copy the resulting address from the browser address bar.
3. Replace the searched word in that address with `{query}`.
4. Add the store name and edited address in Tribu.

Tribu then shows a **Search online** action beside each shopping item. The picker displays the store name and hostname before opening the search in a new browser tab. Only the item name is placed into the address.

Store searches are available to adults only. Children do not see the settings or receive store-link data. Tribu does not contact the retailer server itself; the search opens only after an adult selects the link in their browser.

## Real-time sync

Shopping mutations use HTTP as the source of truth. WebSocket messages notify other connected clients so their UI can update quickly.

If WebSocket is unavailable, the app still has HTTP fallback behavior, but live updates may feel slower.

## Notification destinations

Household admins can opt a notification destination into shopping updates from **Settings → Notifications**:

- **Shopping list changed** covers list-level changes such as create, rename, delete, clear, and template application.
- **Shopping item changed** covers item-level changes such as add, update, check, uncheck, and delete.

Shopping destination messages are sent after the shopping change has been saved. If the external service is unavailable, the list or item change still remains saved. Quiet hours suppress these sends only when all household members are currently in quiet hours.

## Troubleshooting

### Updates do not appear on another device

- Confirm both devices are in the same family.
- Check the reverse proxy forwards `/ws/*` to the backend with WebSocket upgrade headers.
- Reload the second device to confirm HTTP data is correct.

### A child cannot rename or delete a list

This is expected. Child accounts have limited write access.

## Related pages

- [Meal Planning and Recipes](Meal-Planning-and-Recipes)
- [Household Templates and Setup Checklist](Household-Templates-and-Setup-Checklist)
- [Quick Capture and Activity](Quick-Capture-and-Activity)
- [Troubleshooting](Troubleshooting)
