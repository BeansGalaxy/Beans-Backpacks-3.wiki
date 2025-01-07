Bundles and Backpacks clean up the clutter in the inventory, but while building or mining the hotbar is left unimproved. The Toolbelt it meant to simplify the swapping to the same 3 tools you've kept in the same 3 slots since 1.4.2. You'll always put the pickaxe there, why do you have to switch to it every iron ore. On the other *hand*, the Shorthand is meant for special tools which you might not want to use by default, but don't want to keep cluttering your inventory.

The Tool Belt selects the block you choose to break solely on the speed it would take to break it and if it's the correct tool. After you stop breaking blocks you have a short cooldown before the item switches away. If the block you're about to break would instantly break with a empty hand like grass or slime, the Tool Belt instantly switches away to save durability. If you are currently holding a tool from your hotbar or item from your Shorthand then the Tool Belt will never activate.

By default the player has 1 Shorthand Slot, but this can be changed through commands. If a player has 2 Slots, you can use the secondary Shorthand Slot 2 keybind to equip that item. By default the secondary key is `0`. With 3 or more slots, the Shorthand becomes an item carousel where `0` advances the item to the left, and <code>\`\~</code> advances it to the right. Pressing both <code>0</code> & <code>\`\~</code> together will return the item selection back to the hotbar. This can also be done by scrolling the mouse wheel. The Shorthand Slots work as a sort of fallback for the Tool Belt. If no tool is present on the toolbelt it will then search the Shorthand using the same parameters and will temporarily equip the tool it finds.

## Attributes

As I hinted at earlier, the sizes of the Tool Belt and Shorthand can be modified. The sizes for both of their slots are driven by the [Attribute Modifiers](https://minecraft.wiki/w/Attribute#Modifiers) system, the same system responsible for Armor and Attack Damage. 

### `beansbackpacks:player.tool_belt` modifies the Tool Belt Slots

### `beansbackpacks:player.shorthand` modifies the Shorthand Slots

To play around with these attributes you can use the command: <br> `/attribute @p beansbackpacks:player.tool_belt base set <value>`

These also work with give commands and this mod's [Reference](References) system. You can also modify the default amount of these slots or adjust the item whitelists with [Config](https://github.com/BeansGalaxy/Beans-Backpacks-3/wiki/Config-Options#tool-belt--shorthand).

<h3 align="right">Basic Overview<br><a href="Getting-Started">Getting Started</a></h3>