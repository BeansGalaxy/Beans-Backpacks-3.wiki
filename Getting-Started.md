Beans' Backpacks overhauls Minecraft's inventory by building on the bundle's mechanics to increase their functionality and ease of use. Many of the bundle's controls have been completely reworked from the ground up. 

The bundle is crafted with one leather, and one string. Hold CTRL and click the Bundle to open up it's inventory. From there, move items between it's menu and your inventory. To close the menu CTRL click the bundle again. If you need to move many items, hold the bundle in the cursor and hold left click. Now dragging over any items will store them into it's inventory, alternatively holding right-click will empty the Bundle.

# New Items

All of the items in this mod build off the bundle's current controls while each having unique uses.

### Lunch Box

This bundle is crafted with a leather and a iron ingot. You are able to store 2 stacks of any edible item. Holding this item in your hand and using right-click will eat the selected food. To select another food you have stored, hover over the lunch box in the inventory and use your mouse wheel.

### Quiver

The quiver holds 8 stacks of arrows. With this anywhere in the inventory, Bows and Crossbows will take arrows from it. Picking up new arrows from the ground will automatically store themself in the quiver. The selected arrow, and it's amount, is shown over the quiver. To change the selection, use your mouse wheel.

### Alchemy Bag

This bundle holds 4 potions and is crafted with a leather and a amethyst. Holding the Alchemy Bag in your hand and right clicking, instantly uses the selected potion. As well as potions, you are able to store milk and honey bottles in the bag which are also instantly consumed. *(MWheel to change selection)*

### Burlap Sack

This block (not a bundle) holds 16 stacks of items. This block is placed in the world and is used like a chest or barrel but does not have a fixed amount of slots. Instead this block fills up depending on the size of each item, just like the bundle. Basically a "Big Bundle Block".

# Backpacks

Now for the main event! If you've done any poking around in the mod so far, you might have realized the new Back Slot above the Off-Hand's Slot. This is where your backpacks go. After equipping the Backpack, open it's inventory by either; Right-Click, Double-Click, or CTRL + Left-Click. CTRL is your best friend for accessing the Backpack. For future reference, the CTRL key can be rebound in Options->Keybinds->Beans' Backpacks->Menu Key. In the wiki I will continue to call it CTRL.

Leather Backpacks can be dyed to any color, similar to Leather Armor, and the Metal Backpacks can be trimmed in a Smiting Table using a pattern, or a Netherite Upgrade on either Iron or Gold Backpacks to upgrade them.

### Moving Items

Ctrl-Click items anywhere, in chests or your inventory, to instantly move them to your backpack. Ctrl-Clicking a item in your Backpack, instantly moves it back out (like a shift click). Similar to Creative Mode, use Middle-Mouse on a block to search the backpack for matching blocks, and equip them to your main-hand. Using Middle-Mouse on a item in the inventory, pulls any matching item from the backpack to the cursor.

When your inventory fills up, any items that try but cannot fit into the inventory will overflow into the Backpack. If you still have room but have a matching item in the backpack, the item to pickup will; first fill up any stacks in the inventory, then tries the backpack. 

# Backpack Placement & Pickup

Holding CTRL + Right-Click on a block, begins to place the backpack and a indicator of the progress appears under the crosshair. By releasing Right-Click early, or looking away from the block, the placement is canceled and the player right-clicks the block as if CTRL was never pressed. By Default, Place/Pickup of the Backpack is bound to the key for Sprint (CTRL). If you would not like to wait, rebinding this key will remove the progress bar. If you would like to press one button and skip the Right-Click, under keybinds you can rebind Instant Place which on press places the backpack instantly at the block you are looking at.

### On Death

Once the player dies, the backpack will be dropped at your feet. As long as you weren't swimming in lava, your items will be safe in your Backpack. Whether the Backpack drops on death is dependent on the KeepInventory gamerule by default, but in the config the `keep_backpack_on_death` can be changed to; `Always`: ignores KeepInventory and always keeps the backpack, `Never`: ignores KeepInventory and always drops the backpack, and `KeepInventory` which is the default and follows the gamerule.

### Other's Equipment

Players with Backpacks equipped can be right-clicked to open their backpacks. If this is someone you don't want digging around, facing the other player or simply moving will close the menu on them.

Holding CTRL and Right-Clicking a Armor Stand will equip that Armor Stand with the Backpack you have on. While it's hanging from the Armor Stand you can right click the Backpack to open it's menu. The same goes for players too. Right Clicking on a Player's back while they have a Backpack equipped will open it and you can help them reach their items (or steal them if you're quick).

You can also equip them to Allay! When the Allay has a backpack equipped, it will follow that player who equipped it with the backpack. The Allay will try to stay within interaction range of the player and if the player is too far it will teleport to catch up. CTRL + Right Click the Allay to equip the backpack you're wearing to it and Right Click again to open the Backpack's Menu.

### Redstone

<br><br><br><br>

# WORK IN PROGRESS

<br><br><br><br>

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

<br>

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

<br>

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

<h3 align="right"><br>Tecnical Overview<br><a href="Data-Components">Data Components</a></h3>