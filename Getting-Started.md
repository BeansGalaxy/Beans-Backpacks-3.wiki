Opening your inventory you'll see a few extra slots. At the bottom of the Inventory you'll see 3 new slots. The 2 on the left are the Tool Slots, and the one on the right is the Shorthand. Above the Shield Slot is our last new slot, the Back Slot. Lets go over what each of these slots can do.

## Tool Belt

Only tools like the pickaxe, shovel, axe, hoe, or shears can be placed in this slot. With those slots filled, attack a block. The slots will cycle through the tools you have and equip the most efficient tool to break the block. If you are currently holding another tool the slots will not activate. By default you have 2 Tool Slots, but this can be upgraded.

In the bottom right corner of the screen you'll see the suggested tool to Tool Belt plans to use. The Tool Belt will not suggest a tool with 1 remaining durability, since these tools are not as heavily monitored if they were in the hotbar. This can be changed in the Config though with the setting `tool_belt_break_items`. The Tool Belt does not check for Silk Touch or Fortune so tools like that are better off in the Shorthand. 

## Shorthand

The Shorthand is a extension of the Tool Belt for special tools that goes everywhere you go. The Shorthand is activated by pressing <code>\`\~</code>. This will equip the item in that slot just as if you scrolled to it on your hotbar. Pressing <code>\`\~</code> again will unequip it and return the hotbar to the slot you had it last. On top of that, if the Tool Belt cannot find a suitable tool then it will search the shorthand for something to mine the block you need.

## Back Slot

This slots is where you equip and control the Backpacks. With a Backpack in this slot, the slot now becomes your entry and exit to it's inventory. Click while holding an item in your cursor and that item will be stored. With a few items in the Backpack you can scroll the mouse wheel to select any specific item you might need, then just click to take it out.

Holding CTRL while clicking the Backpack instantly pulls it into your inventory, alternatively, clicking a slot from the inventory will move it to your Backpack (similar to holding shift in a chest). You can also press Q to drop items and right-click to split stacks. The Backpack should feel like an extended slot and can be controlled just like you would expect.

## Utilities

Equipping the Backpack will grant the player with slots for Utilities. Equipping specific items gives the player unique buffs and upgrades.

| Item | Utility |
|-------|--------|
| Spyglass | Optifine-Like Zoom with `B` |
| Totem | Pops on Death | 
| Rocket | Space while flying gives boost |
| Compass | HUD Element |
| Clock | HUD Element |
| Respawn Compass | HUD Element |
| Conduit | Grants Conduit Power |
| Ominous Banner | Consumed while within a Village or Trial Chamber, granting 5 minutes of Bad Omen I 

<h1>Using Backpacks</h1>

Backpacks are meant to be an extension of the inventory without making vanilla systems like Chest Boats or Shulkers obsolete. Many of the world-to-inventory interactions tie in together with the backpack to hopefully help keep loot (or clutter) separate from the important items.

## The Inventory

In the early game, the inventory is quickly filled up by plants, crops, or mob drops. By putting a item in the Backpack it sets a sort of whitelist on the inventory. First it fills up any stacks you might be using in the inventory to 64, then if the item is already present in the Backpack it'll store itself there. If your inventory is completely filled, the item will get put into your Backpack. 

While looting dungeons or trial chambers you might come across loot that you wont need until you get home. Hold CTRL while clicking on an item to move it directly to the Backpack. 

## Placement

While you fill up your backpack you wont be able to take it out of the Back Slot with items inside. Hold CTRL while Right-Clicking a block to set the backpack down into the world. From here you can Right Click to open a GUI and move things between your entire Inventory and the Backpack or place the Backpack on top of a Hopper to do the work for you. Hold CTRL to pick the Backpack back up and equip it again.

CTRL is the hotkey used for all the interactions with the Backpack but this can be changed in the Key Bind Options. By default it assumes the key bound to Sprint (CTRL). You can change this hotkey independently depending on if you're using the Backpack in menus or the world. You might also see "**Instant Place-Pickup**". This key will preform CTRL (*Place & Pickup*) + Right Click instantly. The default Place & Pickup feels more natural, but transferring from more common backpack mod the controls may be a little jarring. Bind this key to anything on the keyboard to override the Place & Pickup key and have a more familiar feel to controlling these backpacks.

## Other's Equipment

Players with Backpacks equipped can be right-clicked to open their backpacks. If this is someone you don't want digging around, facing the other player or simply moving will close the menu on them.

Holding CTRL and Right-Clicking a Armor Stand will equip that Armor Stand with the Backpack you have on. While it's hanging from the Armor Stand you can right click the Backpack to open it's menu. The same goes for players too. Right Clicking on a Player's back while they have a Backpack equipped will open it and you can help them reach their items (or steal them if you're quick).

You can also equip them to Allay! When the Allay has a backpack equipped, it will follow that player who equipped it with the backpack. The Allay will try to stay within interaction range of the player and if the player is too far it will teleport to catch up. CTRL + Right Click the Allay to equip the backpack you're wearing to it and Right Click again to open the Backpack's Menu.

<h1>Bundle-Like Storage</h1>

This mod introduces many new bundle-like items that all build off of the improved bundle mechanics. We'll start with the overhauled bundle first and work our way to the more unique items.

## Bundles

Bundles can now be dyed similar to leather armor. While holding an item in your inventory's cursor and right clicking a bundle will insert that item into it's inventory. Right clicking again with an empty cursor will take an item out. Scrolling with the mouse wheel will change the selected item you want to interact with.

Left Clicking a bundle picks it up like a normal item. Right clicking another item while holding a bundle will store that other item. Right click + dragging a bundle will pick up all the items you drag over, similarly, left click + dragging will place an item from the bundle in every empty slot you drag over. Holding CTRL + Q will drop the selected item stack from the bundle's inventory. 

## Lunch Box

The Lunch Box uses the bundles controls except can only store edible items. While holding a Lunch Box and right clicking you will begin to eat the selected item. 

## Alchemy

The Alchemist's Bag builds off the Lunch Box's functionality but instead of Food it stores Potions. Right Clicking instantly uses the potion, granting the player the full effect while destroying the glass bottle in the process. Effectively it turns regular potions into self-use splash potions at the cost of glass. 

While potions are the focus of this item, you can instantly consume Honey Bottles, extinguish yourself with a Water Bottle or store Milk Buckets to instantly clear any status effects. Using a Milk Bucket returns the bucket to the player and does not destroy it.

## Quiver

The Quiver handles much differently than most bundle items. Firstly it only stores arrows (As expected). Using a Bow/Crossbow with the quiver equipped in either the Offhand or Back Slot pulls arrows from the quiver. Although the Quiver is equipment, the controls are similar to the Bundles and not the Backpacks. It can also be un-equipped from the inventory at any time whether it's storing arrows or not.

<h1>Other Storage Types</h1>

These are additional containers that function much differently than the previous Bundle-Backpack items. Most simmilarly is the bulk storage so we will start there.

## Bulk

The Bulk Storage uses similar controls to the bundle items, however, it can only store one kind of item. Item dragging, CTRL + Q, and other functionality is all the same.

## Chest

Wiki WIP

## Fluids

The Netherite Bucket holds multiple buckets in a single item. In the inventory, using a Netherite Bucket on a bottle or bucket will fill the Bucket or Clicking a bottle/bucket on the Netherite Bucket will do the same. Empty buckets/bottles will drain the Netherite Bucket.

Right clicking the Netherite Bucket on a block or cauldron will work as expected like a normal bucket.

## Experience

Right Clicking with the Vial o' Enchanting removes experience from the player if empty, then returns that experience once clicked when filled. The amount of XP that is stores may be misleading since the more levels a player has, the slower it is to reach the next level. 

By default the Vial o' Enchanting stores 21 Levels. Using an empty vial while a player has 30 Levels, the vial will be completely full and the player will be left with 27 Levels. If a player with no experience uses that full vial, they will be brought to 21 Levels as expected.

<h3 align="right"><br>Tecnical Overview<br><a href="Data-Components">Data Components</a></h3>