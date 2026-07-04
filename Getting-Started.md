Beans' Backpacks overhauls Minecraft's Inventory by building on the bundle's mechanics to increase their functionality and ease of use. Many of the bundle's controls have been completely reworked from the ground up. 

The bundle is crafted with one leather, and one string. Hold CTRL and click the Bundle to open up it's Inventory. From there, move items between it's menu and your Inventory. To close the menu CTRL click the bundle again. If you need to move many items, hold the bundle in the cursor and hold left click. Now dragging over any items will store them into it's Inventory, alternatively holding right-click will empty the Bundle.

# New Items

The Lunch Box, Quiver, and Alchemy Bag all build off the Bundle's new controls while having special uses on the item's they store. Each of these items needs you to select a item to use. To select an item, use the mouse wheel while hovering over the item to scroll through the selection, or hold it in your main hand, hold CTRL and scroll. This also cycles the selected item.

### Lunch Box

This bundle is crafted with a leather and a iron ingot. You are able to store 2 stacks of any edible item. Holding this item in your hand and using right-click will eat the selected food. To select another food you have stored you can use the mouse wheel to select which food.

### Quiver

The quiver holds 8 stacks of arrows. With this anywhere in the Inventory, Bows and Crossbows will take arrows from it. Picking up new arrows from the ground will automatically store themself in the quiver. The selected arrow, and it's amount, is shown over the quiver. To change which arrow the bow selects, use your mouse wheel.

### Alchemy Bag

This bundle holds 4 potions and is crafted with a leather and a amethyst. Holding the Alchemy Bag in your hand and right clicking, instantly uses the selected potion. As well as potions; Water Bottles extinguish the player in any climate, Honey Bottles are instantly used while still stacking to 16, Ominous Bottles are used and stack to 64, and Milk Buckets clear any status effect while returning the bucket to the player. *(MWheel to change selection)*

### Burlap Sack

This block (not a item) holds 16 stacks of items. This block is placed in the world and is used like a chest or barrel but does not have a fixed amount of slots. Instead this block fills up depending on the count of each item, not the amount of unique items, just like the bundle. Basically a "Big Bundle Block".

### Decorated Pot

Although this block is not new, the functionality has been changed. When placed the block can hold up to 2 double chests (108 stacks!) of the same item instead of typically a single stack. Right-Click with a item in your hand to insert it, Left click to remove an item. Items inserted must have matching ids but do not need matching components. As example, enchanted books with different enchantments can be stored together in this block or maybe tools with differing damage values as long as it is the same tool.

### Leather Pants

This vanilla item has also had it's functionality updated. With Leather Pants equipped you are given 2 stacks of storage similar to the Backpack on your legs and cannot be placed or taken off without emptying all the stored items. Items can be moved in and out with the same controls as the Backpack. While the Backpack and Leather Pants are both equipped, items automatically stored through pickup or CTRL-Click will try the Backpack first before trying any storage in the player's armor. 

# Backpacks

Now for the main event! If you've done any poking around in the mod so far, you might have realized the new Back Slot above the Off-Hand's Slot. This is where your Backpacks go. After equipping the Backpack, open it's Inventory by either; Right-Click, Double-Click, or CTRL + Left-Click. CTRL is your best friend for accessing the Backpack. For future reference, the CTRL key can be rebound in Options->Keybinds->Beans' Backpacks->Menu Key. In the wiki I will continue to call it CTRL.

Leather Backpacks can be dyed to any color, similar to Leather Armor, and the Metal Backpacks can be trimmed in a Smiting Table using a pattern, or a Netherite Upgrade on either Iron or Gold Backpacks to upgrade them.

### Moving Items

Ctrl-Click items anywhere, in chests or your Inventory, to instantly move them to the Backpack. Ctrl-Clicking a item in your Backpack, instantly moves it back out (like a shift click). Similar to Creative Mode, use Middle-Mouse on a block to search the Backpack for matching blocks, and equip them to your main-hand. Using Middle-Mouse on a item in the Inventory, pulls any matching item from the Backpack to the cursor.

### Item Pickup
The logic behind items being added to your Inventory has been changed while using the Backpack. With one equipped, it takes 5 steps to store an item with you;

1. Checks for any matching items in the Inventory and fills any incomplete stacks
2. Checks the Backpack, then Equipment (Leather Pants) for matching items. If any, it stores the new item there
3. Checks any Bundle-Like items in the Inventory for matching items. If any, stores the new item there
4. If all the checks fail, it stores the item in the Inventory
5. If the Inventory is full, it stores items in the Backpack then Equipment

# Utilities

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
| Ominous Banner | Consumed while within a Village or Trial Chamber, granting 5 minutes of Bad Omen 

# Placement & Pickup

Holding CTRL + Right-Click on a block, begins to place the Backpack and a indicator of the progress appears under the crosshair. By releasing Right-Click early, or looking away from the block, the placement is canceled and the player right-clicks the block as if CTRL was never pressed. By Default, Place/Pickup of the Backpack is bound to the key for Sprint (CTRL). If you would not like to wait, rebinding this key will remove the progress bar. If you would like to press one button and skip the Right-Click, under keybinds you can rebind Instant Place which on press places the Backpack instantly at the block you are looking at.

### On Death

Once the player dies, the Backpack will be dropped at your feet. As long as you weren't swimming in lava, your items will be safe in your Backpack. Whether the Backpack drops on death is dependent on the KeepInventory gamerule by default, but in the config the `keep_backpack_on_death` can be changed to; `Always`: ignores KeepInventory and always keeps the Backpack, `Never`: ignores KeepInventory and always drops the Backpack, and `KeepInventory` which is the default and follows the gamerule.

### Redstone

Placed Backpacks are able to be read by comparators while the Backpack is hung on the block the comparator is reading from. Hoppers are also able to move item to and from Backpacks by setting them on top or below the Hopper. A quirk of the Backpack is that flowing water does not push the Backpack. They do float in water but horizontal movement is zeroed so where you place it is where it stays unless it is pushed by a piston.

# Other's Equipment

Players with Backpacks equipped can be right-clicked to open their Backpacks. If this is someone you don't want digging around, facing the other player or simply moving will close the menu on them.

### Armor Stands
Holding CTRL and Right-Clicking a Armor Stand will equip that Armor Stand with the Backpack you have on. While it's hanging from the Armor Stand you can right click the Backpack to open it's menu. The same goes for players too. Right Clicking on a Player's back while they have a Backpack equipped will open it and you can help them reach their items (or steal them if you're quick).

### Allay
You can also equip them to Allay! When the Allay has a Backpack equipped, it will follow that player who equipped it with the Backpack. The Allay will try to stay on the edge of the player's interaction range and if it gets very far it will teleport to catch up. CTRL + Right Click the Allay to equip the Backpack you're wearing to it and Right Click again to open the Backpack's Menu.

<br>

<h3 align="right"><br>Tecnical Overview<br><a href="Data-Components">Data Components</a></h3>