Opening your inventory you'll see a few extra slots. At the bottom of the Inventory you'll see 3 new slots. The 2 on the left are the Tool Slots, and the one on the right is the Shorthand. Above the Shield Slot is our last new slot, the Back Slot. Lets go over what each of these slots can do.

## Tool Belt

Only tools like the pickaxe, shovel, axe, hoe, or shears can be placed in this slot. With those slots filled, attack a block. The slots will cycle through the tools you have and equip the most efficient tool to break the block. If you are currently holding another tool the slots will not activate. By default you have 2 Tool Slots, but this can be upgraded.

## Shorthand

The Shorthand serves to free up space on your hotbar for a weapon or special tool that goes everywhere you go. The Shorthand is activated by pressing <code>\`\~</code>. This will equip the item in that slot just as if you scrolled to it on your hotbar. Pressing <code>\`\~</code> again will unequip it and return the hotbar to the slot you had it last.

## Back Slot

This slot holds the new Backpacks. Equipping the backpack here lets you start interacting with it's inventory. Holding CTRL + Right Clicking a block will place the Backpack into the world as a entity. From there you can open a menu by right clicking or re-equip it to the Back Slot with CTRL + Right Click. 

Looking in the keybinds, you might see "**Instant Place-Pickup**". This key will preform CTRL (*Place & Pickup*) + Right Click instantly. The default Place & Pickup feels more natural but transferring from more common backpack mod, the controls may be a little jarring. Bind this key to anything on the keyboard to have a more familiar feel to controlling these backpacks.

The Backpacks and Bundles have many more complexities than just controls (*and looking good*) so continue reading to learn about each item in the mod.

<h1>Bundle-Like Storage</h1>

This mod introduces many new bundle-like items that all build off of the improved bundle mechanics. Lets introduce you to the overhauled bundle first.

## Bundles

Bundles can now be dyed similar to leather armor. While holding an item in your inventory's cursor and right clicking a bundle will insert that item into it's inventory. Right clicking again with an empty cursor will take an item out. Scrolling with the mouse wheel will change the selected item you want to interact with.

Left Clicking a bundle picks it up like a normal item. Right clicking another item while holding a bundle will store that other item. Right click + dragging a bundle will pick up all the items you drag over, similarly, left click + dragging will place an item from the bundle in every empty slot you drag over. Holding CTRL + Q will drop the selected item stack from the bundle's inventory. 

## Backpacks

Backpacks cannot be taken off from the inventory while storing items. This gives us a use for Left Click since it otherwise will not be used. If a backpack can be equipped in any armor/body slot then the controls will be completely changed. Left Click now takes the full stack of the selected item and Right Click splits the stack in half, similar to how a default slot would work.

If a player picks up a new item from the ground the item will go into the backpack if a few conditions are met. 
1. The item will top off any stacks in the player's inventory before checking the backpack.
2. Then the item will be put into the backpack if any matching items are already stored.
3. If no items from the backpack match the picked up item, it goes into the player's inventory as normal.
4. If the player's inventory is full then the item will will go into the backpack.
5. When the inventory and backpack are both full the item cannot be picked up.

Holding CTRL + Clicking an item in the inventory will store that item into any equipped backpacks. CTRL + Clicking a backpack will move the selected item into the inventory, similar to Shift Clicking a stack of items in a chest.

Holding CTRL + Right Clicking a block will place an equipped Backpack into the world. Right Clicking the entity will open a menu where you can move items with your cursor to and from your hotbar. CTRL + Right Clicking the Backpack in the world will equip it back to the slot.

The Bundle & Backpack controls are universal with few exceptions for all bundle-like items. Assume all these controls are the same unless otherwise stated.

## Lunch Box

The Lunch Box uses the bundles controls except can only store edible items. While holding a Lunch Box and right clicking you will begin to eat the selected item. 

## Alchemy

The Alchemist's Bag builds off the Lunch Box's functionality but instead of Food it stores Potions. Right Clicking instantly uses the potion, granting the player the full effect while destroying the glass bottle in the process. Effectively it turns regular potions into self-use splash potions at the cost of glass. 

While potions are the focus of this item, you can instantly consume Honey Bottles, extinguish yourself with a Water Bottle or store Milk Buckets to instantly clear any status effects. Using a Milk Bucket returns the bucket to the player and does not destroy it.

## Quiver

The Quiver handles much differently than most bundle items. Firstly it only stores arrows (As expected). Using a Bow/Crossbow with the quiver equipped in either the offhand or body slot will pull arrows from the quiver. Although the Quiver is equipment, the controls are similar to the Bundles and not the Backpacks. It can also be un-equipped from the inventory at any time whether it's storing arrows or not.

<h1>Other Storage Types</h1>

These are additional containers that function much differently than the previous Bundle-Backpack items. Most simmilarly is the bulk storage so we will start there.

## Bulk

The Bulk Storage uses similar controls to the bundle items, however, it can only store one kind of item. Item dragging, CTRL + Q, and other functionality is all the same.

## Fluids

The Netherite Bucket holds multiple buckets in a single item. In the inventory, using a Netherite Bucket on a bottle or bucket will fill the Bucket or Clicking a bottle/bucket on the Netherite Bucket will do the same. Empty buckets/bottles will drain the Netherite Bucket.

Right clicking the Netherite Bucket on a block or cauldron will work as expected like a normal bucket.

## Experience

Right Clicking with the Vial o' Enchanting removes experience from the player if empty, then returns that experience once clicked when filled. The amount of XP that is stores may be misleading since the more levels a player has, the slower it is to reach the next level. 

By default the Vial o' Enchanting stores 21 Levels. Using an empty vial while a player has 30 Levels, the vial will be completely full and the player will be left with 27 Levels. If a player with no experience uses that full vial, they will be brought to 21 Levels as expected.

<h3 align="right"><br>Tecnical Overview<br><a href="Data-Components">Data Components</a></h3>