Welcome to the Beans-Backpacks-3 wiki!

On the surface this looks like a simple backpack-like mod but there are many features for mod pack creators that can be used to customize the mod entirely. Firstly we will get an understanding of the default features in the mod before we can start modifying them.

# Basic Overview

This mod introduces many new bundle-like items that all build off of the improved bundle mechanics. Lets introduce you to the overhauled bundle first.

### Bundles

Bundles can now be dyed similar to leather armor. While holding an item in your inventory's cursor and right clicking a bundle will insert that item into it's inventory. Right clicking again with an empty cursor will take an item out. Scrolling with the mouse wheel will change the selected item you want to interact with.

Left Clicking a bundle picks it up like a normal item. Right clicking another item while holding a bundle will store that other item. Right click + dragging a bundle will pick up all the items you drag over, similarly, left click + dragging will place an item from the bundle in every empty slot you drag over. Holding CTRL + Q will drop an item from the bundle's inventory. 

### Backpacks (Bundle-Like Equipables)

Backpacks cannot be taken off from the inventory while storing items. This gives us a use for Left Click since it otherwise will not be used. If a backpack can be equipped in any armor/body slot then the controls will be completely changed. Left Click now takes the full stack of the selected item and Right Click splits the stack in half, similar to how a default slot would work.

If a player picks up a new item from the ground the item will go into the backpack if a few conditions are met. 
1. The item will top off any stacks in the player's inventory before checking the backpack.
2. Then the item will be put into the backpack if any matching items are already stored.
3. If no items from the backpack match the picked up item, it goes into the player's inventory as normal.
4. If the player's inventory is full then the item will will go into the backpack.
5. When the inventory and backpack are both full the item cannot be picked up.

Holding CTRL + Clicking an item in the inventory will store that item into any equipped backpacks. CTRL + Clicking a backpack will move the selected item into the inventory, similar to Shift Clicking a stack of items in a chest.

The Bundle & Backpack controls are universal with few exceptions for all bundle-like items. Assume all these controls are the same unless otherwise stated.

### Lunch Box

The Lunch Box uses the bundles controls except can only store edible items. While holding a Lunch Box and right clicking you will begin to eat the selected item. 

### Alchemy

The Alchemist's Bag builds off the Lunch Box's functionality but instead of Food it stores Potions. Right Clicking instantly uses the potion, granting the player the full effect while destroying the glass bottle in the process. Effectively it turns regular potions into self-use splash potions at the cost of glass. 

While potions are the focus of this item, you can instantly consume honey bottles or store Milk Buckets to instantly clear any status effects. Using a Milk Bucket returns the bucket to the player and does not destroy it.

### Quiver

The Quiver handles much differently than most bundle items. Firstly it only stores arrows (As expected). Using a Bow/Crossbow with the quiver equipped in either the offhand or body slot will pull arrows from the quiver. Although the Quiver is equipment, the controls are similar to the Bundles and not the Backpacks. It can also be un-equipped from the inventory at any time whether it's storing arrows or not.

## Non-Bundle-Like Containers

These are additional containers that function much differently than the previous Bundle-Backpack items. Most simmilarly is the bulk storage so we will start there.

### Bulk

The Bulk Storage uses similar controls to the bundle items, however, it can only store one kind of item. Item dragging, CTRL + Q, and other functionality is all the same.

### Chest

The Chest Storage is not in the default game but is accessible through commands and data-packs. The Chest Storage uses the same drag mechanics as bundles, but the items are accessed differently through the inventory. CTRL + Clicking the item opens it's inventory, where items can be inserted, removed, and arranged like a vanilla container. Clicking outside of the screen closes the menu. 

The Chest Storage is experimental for now and has no plans to be implemented into the default mod. Due to the customizability of the mod through data-packs, this storage option was included to give mod-pack creators the choice to change the default bundle-like mechanics of Backpacks into a more familiar backpack mod.

### Bucket

The Netherite Bucket holds multiple buckets in a single item. In the inventory, using a Netherite Bucket on a bottle or bucket will fill the Bucket or Clicking a bottle/bucket on the Netherite Bucket will do the same. Empty buckets/bottles will drain the Netherite Bucket.

Right clicking the Netherite Bucket on a block or cauldron will work as expected like a normal bucket.

### Experience

Right Clicking with the Vial o' Enchanting removes experience from the player if empty, then returns that experience once clicked when filled. The amount of XP that is stores may be misleading since the more levels a player has, the slower it is to reach the next level. 

By default the Vial o' Enchanting stores 21 Levels. Using an empty vial while a player has 30 Levels, the vial will be completely full and the player will be left with 27 Levels. If a player with no experience uses that full vial, they will be brought to 21 Levels as expected.

### Battery

Finally we have the battery. This storage holds energy and can be charged and discharged while using tech mods. Clicking a item onto this storage will insert it and begin charging it. For now each tech mod's battery needs to be individually implemented to support charging with this storage and that is incomplete as of now, thus, this storage is not in the default game.

# Technical Overview

wiki WIP

## References

wiki WIP

## Ender Items

wiki WIP