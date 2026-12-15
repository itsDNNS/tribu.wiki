# Shopping Lists

Use shopping lists for shared grocery and household purchases that stay in sync while family members are in different places. Shopping lives under **Lists → Shopping**.

## Start a shopping list

1. Create a main grocery list. Add another only when it has a clear purpose, such as pharmacy or school supplies.
2. Add products through quick add, the catalog, favourites, or **Recent**. Quick add understands quantities such as `2 kg apples` and `½ l Milch`. You can also add from **+** anywhere in the app.
3. Tap a product to check it off. Checked products move into **Already in the basket**, newest first. Tap again to put one back on the list.
4. Use **Undo** within six seconds after a status change if needed. Switching lists or families, removing a product, completing shopping, or a conflicting update from someone else makes that Undo unavailable, so it never overwrites a newer change.
5. Select **Complete shopping** to move checked products into history without losing their details. **Recent** restores a purchased product from the selected list with its saved details. Ordinary quick add and templates do not reuse archived products.

## Rows, tiles, and swipes

Lists show compact rows by default, grouped by category. Switch to illustrated tiles with the **Tile view** button above the list, and back with **List view**. The choice is saved in this browser.

In **List view** on a touch screen:

- anyone can swipe a row to the right to put it **Into the basket** or **Back on the list**, including children and in shopping mode
- adults can swipe a row to the left to remove it outside shopping mode; **Undo** brings it back within six seconds
- adults can press and hold a row to open its details, also in shopping mode

In **Tile view**, tap an item to check it off or put it back. Adults can also press and hold a tile. Swipes work only in **List view**.

Adults see a one-time tip about the swipes in **List view** when the list has open items and shopping mode is off. Select **Got it** to hide it on this device.

Removing a product no longer asks for confirmation. It disappears at once with **Undo** and is deleted on the server when the undo time has passed.

## Shopping mode

Select **Go shopping** to focus on the checklist. A **Shopping mode** banner shows the list and how many items are still to buy, and the screen stays on where the browser allows it. **Finish** returns to the regular page.

While you are in shopping mode, the rest of the family sees **Anna is shopping right now** on the list and in Today's shopping hint, with your name instead of Anna. **Finish**, leaving the Shopping page, or **Complete shopping** ends it, and it ends by itself after three hours.

On Today, the hint also names the list. **See the list** opens that list without starting shopping mode for you. Today and Shopping refresh the lists when you open them or return to the tab. While the hint is visible, Today checks again every minute, so it clears after the other person finishes.

When nobody else is shopping, Today offers **Start shopping** in the afternoon and on Saturdays when the list has open items. The installed app's **Start shopping** shortcut opens shopping mode directly.

## Product details

Open the three-dot button or long-press a product to edit its name, quantity, unit, category, note, photo, urgency, or destination list. An edit and a move are saved together. Adults can also delete products from their details.

Products added from a recipe or a meal say what they are for, for example **for Pancakes, Lasagne**. Restoring a bought product from **Recent** starts without that note.

Photos may be JPEG, PNG, or WebP up to 5 MB. Tribu stores them as WebP of at most 1024 pixels on the longest side, upright and without metadata such as the camera location. Product details and history are stored in the family database and need the usual family access. They are not public image links.

## Categories

Adults select **Categories** above the list to manage how the family sorts products:

- **Sort by category**: switch off to show every list as one flat list without category fields and filters, for the whole family. Products keep their categories for later.
- **Your own categories**: rename a category (renaming to an existing name merges both), or delete it (its products move to **Other**).
- the order of the departments for this list, to match your route through the shop

Built-in categories, such as **Fruit & vegetables** or **Chilled**, appear in each reader's language and are stored once, so they do not grow per language. Categories without open products are hidden.

## Catalog and language

The bundled product catalog shows product names in German to German readers and in English to everyone else. Quick add and **+** understand either language, for example `Milch` or `Milk`. Your own products and categories keep the names you gave them.

Favourites and the tile or list choice stay in the current browser, scoped to the signed-in family and user. They are not synchronized account settings.

## Recipes, meals, templates, and sharing

The recipe card on the shopping page matches today's planned meal name to a family recipe. Select the ingredients to add; ingredients already on the list, including products in the basket, start deselected.

Recipes, the meal plan's **This week's ingredients**, and meal reminders can also add products. See [Meal Planning and Recipes](Meal-Planning-and-Recipes).

Shopping templates remain available from **List options**.

**Share list** copies or downloads a text snapshot of the open products. It is not a live public link and does not grant access to the family account. Share the snapshot only with the intended recipient.

## Store searches

Adults can configure retailer searches under **Settings → Family → Store searches**. Each entry needs a store name and an address containing the literal `{query}` placeholder.

1. Open the retailer website and search for an item.
2. Copy the resulting address.
3. Replace the searched word with `{query}`.
4. Save the store name and edited address in Tribu.

Open a product's details to use **Search online**. The picker shows the store name and hostname before opening a new browser tab. Only the item name is placed into the address. Tribu does not contact the retailer server itself.

Store searches are adult-only. Children do not see the settings or receive store-link data.

## Live sync, offline check-offs, and notifications

Saved changes reach other family devices live over a WebSocket connection. The demo stays local. If live updates are unavailable, reload to see the saved state.

Checking off a product without a network keeps it checked on screen, shows **Waiting for network**, and sends it once the connection is back. Keep Tribu open until then. Other changes, such as adding, editing, or removing products, need a connection. See [Install Tribu as an App: Offline behavior](Install-Tribu-as-a-PWA#offline-behavior).

Household admins can send shopping updates to notification destinations from **Settings → Family → Household notifications**:

- **Shopping list changed** covers list-level changes.
- **Shopping item changed** covers item-level changes such as add, update, check, uncheck, archive, restore, and delete.

Messages are sent after the shopping change is saved. An unavailable external service does not undo the saved change. Quiet hours suppress destination sends only when all household members are in quiet hours.

## Children

Children can check and uncheck current products, also by swiping a row to the right. They can suggest products through **+**, or suggest ingredients from a week, a meal, or a recipe. Each line goes to the [household inbox](Quick-Capture-and-Activity#the-inbox), where an adult reviews it on Today and selects **Shopping** to add it as an item. Children cannot edit product details, manage lists or categories, complete shopping, or restore history.

## Troubleshooting

### Changes do not appear on another device

- Confirm both devices are in the same family and viewing the same list.
- Check that the reverse proxy forwards `/ws/*` with WebSocket upgrade headers.
- Reload the second device to verify the saved data.

### A check-off shows Waiting for network

The device has no connection to Tribu. It is sent automatically when the connection returns while Tribu stays open. If you closed Tribu in between, check the product again.

### A child cannot edit details or complete shopping

This is expected. Child accounts have check-only shopping access.

### A favourite does not appear on another browser

Favourites and display preferences are browser-local. Shared product data, notes, photos, and history are stored in the family database.

## Related pages

- [Meal Planning and Recipes](Meal-Planning-and-Recipes)
- [Household Templates and Setup Checklist](Household-Templates-and-Setup-Checklist)
- [Quick Capture and Activity](Quick-Capture-and-Activity)
- [Backup and Restore](Backup-&-Restore)
- [Troubleshooting](Troubleshooting)
