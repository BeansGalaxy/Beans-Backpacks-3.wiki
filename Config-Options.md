<h1 align="center">Common &nbsp; </h1>

### `keep_back_on_death` <br>
On death, will the player retain the items in the Back Slot.

**Choices:** <br>&nbsp; 
`KeepInventory`: Drops or keeps the Back Slot depending on the KeepInventory Gamerule <br>&nbsp; 
`Always`: Always keeps the Back Slot on death <br>&nbsp; 
`Never`: Always drops the Back Slot on death

*Default:* `KeepInventory`

<h1 align="center">Client &nbsp; </h1>

### `back_slot_pos` & `back_and_utility_direction`
Determines the location of the Back Slot and the corresponding Utilities in the player's inventory. `back_slot_pos` dictates where the Back Slot is located and `back_and_utility_direction` determines the direction the Utilities are relative to the Back Slot

**Choices:** `UP`, `RIGHT`, `DOWN`, `LEFT` <br>
*Default:* `UP`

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