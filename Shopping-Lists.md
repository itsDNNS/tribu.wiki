# Shopping Lists

Use shopping lists for shared grocery and household lists that need to stay in sync while people are in different places.

## What shopping supports

- multiple lists
- add, rename, delete, and clear checked items
- tap-to-toggle checked state
- progress indicators
- real-time sync through WebSocket
- reusable checked items for common household purchases
- quick capture conversion into shopping items
- ingredients pushed from meal planning
- shopping templates

## Good first setup

1. Create one main grocery list.
2. Add common items your family buys every week.
3. Check items while shopping.
4. Clear checked items after the trip.
5. Add a second list only when it has a clear purpose, such as pharmacy, hardware store, or school supplies.

## Real-time sync

Shopping mutations use HTTP as the source of truth. WebSocket messages notify other connected clients so their UI can update quickly.

If WebSocket is unavailable, the app still has HTTP fallback behavior, but live updates may feel slower.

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
