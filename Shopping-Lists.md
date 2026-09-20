# Shopping Lists

Use shopping lists for shared grocery and household purchases that stay in sync while family members are in different places.

## Start a shopping list

1. Create a main grocery list. Add another only when it has a clear purpose, such as pharmacy or school supplies.
2. Add products through quick add, the catalog, favorites, or recent purchases. Quick add understands quantities such as `2 kg Äpfel` and `½ l Milch`.
3. Tap a product tile to check it off. Checked products move into **Already in the basket**, newest first. Tap again to return one to the open list.
4. Use **Undo** within six seconds after a status change if needed. Switching lists or families, removing a product, completing a trip, or a conflicting update invalidates the previous Undo; it must not overwrite someone else's newer change.
5. Complete the trip to move checked products into history without losing their details. **Recent** restores a purchased product from the selected list with its saved details. Ordinary quick add and templates do not reuse archived products. Clearing the current basket leaves completed-trip history intact.

## Product details and categories

Open the three-dot button or long-press a product to edit its name, quantity, unit, category, note, photo, urgency, or destination list. An edit and move are saved together. Adults can also delete products from their details.

Category suggestions use the family's existing vocabulary. Matching ignores capitalization and surrounding spaces, so variants such as `Dairy` and ` dairy ` use the existing spelling. Older category values are grouped without silently rewriting them. Categories without open products are hidden. Save a department order for each list to match your usual route through the shop.

Photos may be JPEG, PNG, or WebP. The browser resizes uploads up to 5 MB; the stored photo is limited to 700,000 characters. Product details and history are stored in the family database and require the existing family access permissions. They are not public image links.

## Views and shopping mode

- Switch between illustrated tiles and a compact list.
- Use **Shopping mode** to focus on the checklist and hide normal app navigation. Exit it to return to the regular shopping screen.
- Each list stores its own icon and department order.
- Favorites and display preferences stay in the current browser, scoped to the signed-in family and user. They are not synchronized account settings.
- The bundled product catalog uses German product names. New interface copy is available in German and English, with English fallback where a translation is not yet available.

Children can check and uncheck current products but cannot edit details, manage lists, complete a trip, or restore history.

## Recipes, templates, and sharing

The recipe card matches today's planned meal name to a family recipe. Select the ingredients to add; ingredients already on the list, including products in the basket, start deselected. You can change the selection before submitting.

Shopping templates remain available from list options. Quick Capture and recipe/meal-plan actions can also add products to a list.

**Share list** copies or downloads a text snapshot of the open products. It is not a live public link and does not grant access to the family account. Share the snapshot only with the intended recipient.

## Store searches

Adults can configure retailer searches under **Settings → Everything in its place → Store searches**. Each entry needs a store name and an address containing the literal `{query}` placeholder.

1. Open the retailer website and search for an item.
2. Copy the resulting address.
3. Replace the searched word with `{query}`.
4. Save the store name and edited address in Tribu.

Open a product's details to use **Search online**. The picker shows the store name and hostname before opening a new browser tab. Only the item name is placed into the address. Tribu does not contact the retailer server itself.

Store searches are adult-only. Children do not see the settings or receive store-link data.

## Real-time sync and notifications

HTTP mutations are the source of truth. WebSocket messages update other connected family clients. The connection indicator reflects the actual live connection; demo mode remains local. If live updates are unavailable, reload to check the saved HTTP state.

Household admins can opt notification destinations into shopping updates from **Settings → Everything in its place → Household notifications**:

- **Shopping list changed** covers list-level changes.
- **Shopping item changed** covers item-level changes such as add, update, check, uncheck, archive, restore, and delete.

Messages are sent after the shopping change is saved. An unavailable external service does not undo the saved change. Quiet hours suppress destination sends only when all household members are in quiet hours.

## Upgrading

This shopping update requires Alembic migration `0057_shopping_visual_details`. Run the normal database migration before serving the updated API. Existing lists and products receive compatible defaults. Keep a backup before upgrading; downgrading removes the new metadata and history flags.

## Troubleshooting

### Changes do not appear on another device

- Confirm both devices are in the same family and viewing the same list.
- Check that the reverse proxy forwards `/ws/*` with WebSocket upgrade headers.
- Reload the second device to verify the saved data.

### A child cannot edit details or complete a trip

This is expected. Child accounts have check-only shopping access.

### A favorite does not appear on another browser

Favorites and display preferences are browser-local. Shared product data, notes, photos, and history are stored in the family database.

## Related pages

- [Meal Planning and Recipes](Meal-Planning-and-Recipes)
- [Household Templates and Setup Checklist](Household-Templates-and-Setup-Checklist)
- [Quick Capture and Activity](Quick-Capture-and-Activity)
- [Backup and Restore](Backup-&-Restore)
- [Troubleshooting](Troubleshooting)
