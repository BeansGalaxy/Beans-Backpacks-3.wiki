<h1 align="center">Server & Singleplayer &nbsp; </h1>

## Tool Belt & Shorthand

### `tool_belt_size` <br>
Determines the size of the Tool Belt

*Default:* `2`

### `shorthand_size` <br>
Determines the size of the Shorthand

*Default:* `1`

### `tool_belt_additions` <br>
Accepts selected items to be stored in the Tool Belt. Items are written in a list as `namespace:id` and seperated by commas.

### `shorthand_additions` <br>
Accepts selected items to be stored in the Shorthand. Items are written in a list as `namespace:id` and seperated by commas.

### `tool_belt_break_items` <br>
By default, the toolbelt will **not** select a tool if it's on it's last durability. Setting this to `true` will ignore the durability and break the tool anyways.

*Default:* `false`

### `allow_shorthand_weapons` <br>
Since 0.5-beta the shorthand is no longer able to equip weapons. Setting this option to `true` will allow any item with Main Hand Attribute Modifiers (+X Attack Damage) to be equipped, as well as Bows and Crossbows. 

*Default:* `false`

## Keep Inventory

### `keep_back_on_death` <br>
On death, will the player retain the items in the Back Slot.

*Default:* `false`

### `keep_tool_belt_on_death` <br>
On death, will the player retain the items in the Tool Belt.

*Default:* `false`

### `keep_shorthand_on_death` <br>
On death, will the player retain the items in the Shorthand.

*Default:* `false`

## Miscallaneous

### `do_nbt_stacking` <br>
NBT Stacking is an experimental feature which allows items which are able to stack but typically wouldn't due to mismatched NBT to combine into a stack. 

*Default:* `false`

<h1 align="center">Client &nbsp; </h1>

### `back_slot_pos` & `back_and_utility_direction`
Determines the location of the Back Slot and the corresponding Utilities in the player's inventory. `back_slot_pos` dictates where the Back Slot is located and `back_and_utility_direction` determines the direction the Utilities are relative to the Back Slot

**Choices:** `UP`, `RIGHT`, `DOWN`, `LEFT` <br>
*Default:* `UP`

### `shorthand_hud_location` <br>
Determines if the Shorthand HUD element will be near the hotbar like how the offhand is on the opposite side, or if the HUD element will be far from the hotbar in the corner of the screen. The Tool Bar HUD element will take the opposite choice.

**Choices:** `NEAR_CENTER`, `FAR_CORNER` <br>
*Default:* `NEAR_CENTER`

### `tool_belt_hud_visibility` <br>
By default, when looking at a block the Tool Belt will display the suggested tool it finds to mine that block. Setting this to `SELECTED` will 
hide the suggestions and only display the Tool Belt HUD when a Tool Belt tool is selected. When set to `HIDDEN` the Tool Belt will never show.

**Choices:** `CONTEXT`, `SELECTED`, `HIDDEN` <br>
*Default:* `CONTEXT`

### `disable_equipable_render` <br>
Disables backpacks and `beansbackpacks:equipable` rendering on the player.

*Default:* `false`

### `disable_shorthand_render` <br>
Disables shorthand items from rendering on the player's back.

*Default:* `false`

### `elytra_model_equipment` <br>
If an item registered in this list is equipped in the Chestplate Slot, the Backpack also equipped will be positioned to display better with the Elytra's Model. Items are written in a list as `namespace:id` and seperated by commas.

*Default:* `minecraft:elytra`

<h1 align="center">Trait Registry &nbsp; </h1>

The `Traits` page gives an easy way to quickly override existing Trait References or register new ones. Read more on <a href="References">Trait References</a> to familiarize yourself with this powerful system. 

After reading you'll have a file for a data pack. To package it into this config option take the `[namespace]` of the pack (`data/[namespace]/trait_ids/[trait_id]`) and the `[trait_id]` to create a new entry `"[namespace]:[trait_id]": {}`. The contents of your `[trait_id].json` will go between the `{}` and don't forget to separate each entry with commas.

The final config should look like this...
```json5
{
  "beansbackpacks:example1": {"bundle":{"size":1}},
  "minecraft:example2": {"bulk":{"size":32}}
}
```

<h1 align="center">Features &nbsp; </h1>

Features is a global data pack system that applies selected Features to every world once enabled. Any Data Packs in `...config/beansbackpacks/features` will appear here and clicking the pack will enable or disable them. 

By Default you have 2 Packs that are built-into the mod...

### Backpack Experiments

Some features of the mod are important for showcasing the technical aspects of the mod but feel unfished in the default game. This is where they go to be shelfed for a later release or for legacy reasons.

### Chest Like

Changes all Backpacks to use a GUI similar to a standard chest.

### Copper Backpacks

Adds Copper Based Backpacks to the game.