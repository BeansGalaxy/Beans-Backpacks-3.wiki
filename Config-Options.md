<h1 align="center">Server & Singleplayer &nbsp; </h1>

### `shorthand_size` <br>
Determines the size of the Shorthand

*Default:* `2`

### `shorthand_additions` <br>
Accepts selected items to be stored in the Shorthand. Items are written in a list as `namespace:id` and seperated by commas.

### `shorthand_breaks_tool` <br>
By default, the shorthand will **not** select a tool if it's on it's last durability. Setting this to `true` will ignore the durability and break the tool anyways.

*Default:* `false`

### `extend_shorthand_by_advancement`
By default, the Shorthand gets extended once the player reaches Level 30 & once the player reaches the End. These goals can be changed since the system to expand these slots are dependent on Vanilla Achievements. Adding the namespaced id of the achievement to the list will expand the   slots by one for each achievement gained.

*Default:* `[story/enter_the_end, beansbackpacks:shorthand/level_30]`


## Keep Inventory

### `keep_back_on_death` <br>
On death, will the player retain the items in the Back Slot.

*Default:* `false`

### `keep_shorthand_on_death` <br>
On death, will the player retain the items in the Shorthand.

*Default:* `false`

## Miscallaneous

### `do_nbt_stacking` <br>
NBT Stacking is an experimental feature which allows items which are able to stack but typically wouldn't due to mismatched NBT to combine into a stack. 

*Default:* `false`

<h1 align="center">Client &nbsp; </h1>

### `shorthand_control`
The shorthand has 2 ways to equip a tool. Manually through a key press, and Automatically through attacking a block with the correct tool. This config option lets you control how the Key Press equips the Shorthand and if Auto Equip is enabled.

| Control | Auto Equip | Key Press |
|-|-|-|
| **Fixed** | Disabled | Press |
| **Hard**  | Enabled  | Press |
| **Mixed** | Enabled  | Hold  |
| **Soft**  | Disabled | Hold  |

*Default:* `Hard`

### `back_slot_pos` & `back_and_utility_direction`
Determines the location of the Back Slot and the corresponding Utilities in the player's inventory. `back_slot_pos` dictates where the Back Slot is located and `back_and_utility_direction` determines the direction the Utilities are relative to the Back Slot

**Choices:** `UP`, `RIGHT`, `DOWN`, `LEFT` <br>
*Default:* `UP`

### `shorthand_hud_location` <br>
Determines if the Shorthand HUD element will be near the hotbar like how the offhand is on the opposite side, or if the HUD element will be far from the hotbar in the corner of the screen. The Tool Bar HUD element will take the opposite choice.

**Choices:** `NEAR_CENTER`, `FAR_CORNER` <br>
*Default:* `NEAR_CENTER`

### `disable_equipable_render` <br>
Disables backpacks and `beansbackpacks:equipable` rendering on the player.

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