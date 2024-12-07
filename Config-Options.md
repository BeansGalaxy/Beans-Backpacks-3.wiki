# Client

### `shorthand_hud_location` <br>
Determines if the Shorthand HUD element will be near the hotbar like how the offhand is on the opposite side, or if the HUD element will be far from the hotbar in the corner of the screen. The Tool Bar HUD element will take the opposite choice.

**Choices:** `NEAR_CENTER`, `FAR_CORNER` <br>
*Default:* `NEAR_CENTER`

### `elytra_model_equipment` <br>
If an item registered in this list is equipped in the Chestplate Slot, the Backpack also equipped will be positioned to display better with the Elytra's Model. Items are written in a list as `namespace:id` and seperated by commas.

*Default:* `minecraft:elytra`

# Common

## Shorthand & Tool Belt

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

# Trait Registry

Mod WIP: for now you can register <a href="References">Trait References</a> using data packs but I have plans to implement a more global system with config later.