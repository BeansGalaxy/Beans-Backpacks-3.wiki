Welcome to the Beans-Backpacks-3 wiki!

On the surface this looks like a simple backpack-like mod but there are many features for mod pack creators that can be used to customize the mod entirely. Firstly we will get an understanding of the default features in the mod before we can start modifying them.

# Basic Overview

This mod introduces many new bundle-like items that all build off of the improved bundle mechanics. Lets introduce you to the overhauled bundle first.

### Bundles

Bundles can now be dyed similar to leather armor. While holding an item in your inventory's cursor and right clicking a bundle will insert that item into it's inventory. Right clicking again with an empty cursor will take an item out. Scrolling with the mouse wheel will change the selected item you want to interact with.

Left Clicking a bundle picks it up like a normal item. Right clicking another item while holding a bundle will store that other item. Right click + dragging a bundle will pick up all the items you drag over, similarly, left click + dragging will place an item from the bundle in every empty slot you drag over. Holding CTRL + Q will drop the selected item stack from the bundle's inventory. 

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

While potions are the focus of this item, you can instantly consume Honey Bottles, extinguish yourself with a Water Bottle or store Milk Buckets to instantly clear any status effects. Using a Milk Bucket returns the bucket to the player and does not destroy it.

### Quiver

The Quiver handles much differently than most bundle items. Firstly it only stores arrows (As expected). Using a Bow/Crossbow with the quiver equipped in either the offhand or body slot will pull arrows from the quiver. Although the Quiver is equipment, the controls are similar to the Bundles and not the Backpacks. It can also be un-equipped from the inventory at any time whether it's storing arrows or not.

## Non-Bundle-Like Containers

These are additional containers that function much differently than the previous Bundle-Backpack items. Most simmilarly is the bulk storage so we will start there.

### Bulk

The Bulk Storage uses similar controls to the bundle items, however, it can only store one kind of item. Item dragging, CTRL + Q, and other functionality is all the same.

### Chest

The Chest Storage is not in the default game but is accessible through commands and data-packs. The Chest Storage uses the same drag mechanics as bundles, but the items are accessed differently through the inventory. CTRL + Clicking the item opens it's inventory, where items can be inserted, removed, and arranged like a vanilla container. Letting go of CTRL hides the Chest's Storage so you can see the menu of the previous container, Hold CTRL again to pull back up the container. When right-clicking with a Chest Storage item your inventory will open with the chest storage ready but hidden.

The Chest Storage is experimental for now and has no plans to be implemented into the default mod. To play with it use the command `/give @p minecraft:item[beansbackapcks:chest={rows:2,columns,2}]` to give yourself a item with a 2x2 Chest Storage. Due to the customizability of the mod through data-packs, this storage option was included to give mod-pack creators the choice to change the default bundle-like mechanics of Backpacks into a more familiar backpack mod.

### Bucket

The Netherite Bucket holds multiple buckets in a single item. In the inventory, using a Netherite Bucket on a bottle or bucket will fill the Bucket or Clicking a bottle/bucket on the Netherite Bucket will do the same. Empty buckets/bottles will drain the Netherite Bucket.

Right clicking the Netherite Bucket on a block or cauldron will work as expected like a normal bucket.

### Experience

Right Clicking with the Vial o' Enchanting removes experience from the player if empty, then returns that experience once clicked when filled. The amount of XP that is stores may be misleading since the more levels a player has, the slower it is to reach the next level. 

By default the Vial o' Enchanting stores 21 Levels. Using an empty vial while a player has 30 Levels, the vial will be completely full and the player will be left with 27 Levels. If a player with no experience uses that full vial, they will be brought to 21 Levels as expected.

### Battery

Finally we have the battery. This storage holds energy and can be charged and discharged while using tech mods. Clicking a item onto this storage will insert it and begin charging it. For now each tech mod's battery needs to be individually implemented to support charging with this storage and that is incomplete as of now, thus, this storage is not in the default game.

## Placed Backpacks

Backpacks that have been placed can be interacted with in unique ways to retrieve their items. The default Backpacks open a menu similar to the tooltip you see when hovering over the item in the inventory. Whit the menu open you can use your mouse to move the items between the Backpack and your hotbar. 

# Technical Overview

This mod is made possible by leveraging the new Data Components added in 1.20.5. By using commands you're able to turn any item into a backpack, lunch box, quiver or vial. As a general rule, the items that can be inserted into these cannot be items not allowed in shulker boxes or items that have another trait. Later in the wiki when I say "holds all kinds of items", refer to this. Here are examples how to give a player a diamond that acts like the various storage types. Be aware that items already with unique functions like buckets or vanilla bundles might not work correctly with these components attached. 

As example, we will use the give command. To add data components to items, follow the item's id with square brackets. Inside the brackets is where you will write the components like this: <br>
`/give @p minecraft:diamond[beansbackpacks:bundle={size:4,sound:"HARD"}]`.

All traits have a optional `sound` field that determines the sound of inserting/removing items. The options for sounds are: `HARD`, `SOFT`, `VWOOMP`, `CRUNCH`, and `CLAY`. With the field excluded from the command the sound will default to `HARD`

### `beansbackpacks:bundle` 
**Fields:** `size`, `sound`

The bundle traits holds all kinds of items. The `size` field determines how many weighted stacks can be stored. One weighted stack can equal either 64 Cobblestone, 16 Ender Pearls, 32 Seeds and 8 Eggs, or 1 Iron Sword. 

### `beansbackpacks:lunch` 
**Fields:** `size`, `sound`

Holds only items with the `minecraft:food` component. Right clicking while holding this item will begin consuming the item selected with the scroll wheel in the inventory.

### `beansbackpacks:alchemy` 
**Fields:** `size`, `sound`

Holds Potions, Water Bottles, Honey Bottles, and Milk Buckets. Right clicking while holding this item with a Potion selected will immediately use the Potion and grant the player the effects while destroying the Glass Bottle instead of returning it. Selecting a Water Bottle will extinguish the player while consuming the Glass Bottle. Selecting a Honey Bottle will immediately fill the player's hunger while \**you guessed it*\* consuming the Glass Bottle. And finally, using a Milk Bucket will remove any effects the player has **but** will return the Empty Bucket to the player's inventory.

### `beansbackpacks:quiver` 
**Fields:** `size`, `sound`

Holds Arrows. With the Quiver trait equipped in the offhand, a Bow or Crossbow will search for it and use any arrows stored inside. Quivers store their items as traditional slots instead of weighted stacks, meaning if the field `size` was 2, only 1 Tipped Arrow of Splashing and 1 Spectral Arrow would fill up the quiver and only 63 more Tipped Arrow of Splashing and 63 more Spectral Arrows would fit. Just like if a chest had 2 slots. By attaching the `equipable={slots:"body"}` component to the item as well means the quiver can be equipped and the arrows can be accessed while in that slot.

### `beansbackpacks:chest` 
**Fields:** `rows`, `columns`, `sound`

Holds all kinds of items. CTRL + Clicking the Chest item will open a menu where you can move items to and from it's inventory and the screen you accessed the menu from. Releasing CTRL will hide the chest's menu until CTRL is pressed again.

### `beansbackpacks:bulk` 
**Fields:** `size`, `sound`

Holds all kinds of items while the `size` field multiplies the item's stack size by that amount. Items can have different components but all item ids must match to be stored in this container.

### `beansbackpacks:experience` 
**Fields:** `size`, `sound`

Holds experience points. `size` determines how many total levels can be held but when storing and retrieving XP, the amount will be taken as points and not levels. For example 7 Levels is 91 total points, but 26 Levels is 997 points. To get to level 27 you'd need 92 points or 7 Levels and a point.

### `beansbackpacks:bucket` 
**Fields:** `size`, `sound`

Holds fluids. `size` determines how many Buckets it can hold. Collecting fluids with bottles or smaller increments than a whole bucket will drain a portion of a bucket.

### `beansbackpacks:battery` 
**Fields:** `size`, `speed`, `sound`

\*\****WORK IN PROGRESS***** Holds energy and a single item. Placing an item inside of the battery will begin to transfer energy from the battery to the item. Although I think this is a great idea for Mod Packs, the charging mechanic needs to be implemented for each unique mod. Because of that, this trait unstable in it's current state. If a mod is not supported, the battery will discharge while the stored item does not take any charge.

## Other Components

### `beansbackpacks:placeable`
**Fields:** `model`, `sound`

When attached to an item, right clicking will place it down as an entity. If a trait is present then the entity will be converted into a backpack with functionality unique to that trait such as opening a menu when right clicked. The `model` field optionally takes a reference to a [.json item model](https://minecraft.wiki/w/Model#Item_models). Models are saved in a Resource Pack under the file path `assets/[namespace]/models/backpack/`. The `sound` field determines what the entity will sound like when damaged, destroyed, or placed


### `beansbackpacks:equipable`
**Fields:** `slots`, `model`, `trait_removable`, `sound_event`

The equipable component allows for any item to be worn in the slot determined by the `slots` field. For example if I wanted the item to be equipable in the boots slot, the component would look like `[beansbackpacks:equipable={slots:"feet"}]` The option for slots are:

| *name*          | "feet" |  "legs"  |  "chest"   | "head" |    "armor"     | "body" |    "torso"     |
|-----------------|--------|----------|------------|--------|----------------|--------|----------------|
| ***equipment*** | boots  | leggings | chestplate | helmet | any armor slot |  back  | chest and back |

The next field `model` is more complex compared to placeable's model but similar. We need to attach the correct [.json item model](https://minecraft.wiki/w/Model#Item_models) to the correct limb. Continuing with the boots example above, we can attach models to each leg by writing: <br>
`{leftLeg:"namespace:backpack/left_model",rightLeg:"namespace:backpack/right_model"}`

| *name*     | "head" | "body" | "leftArm" | "RightArm" | "leftLeg" | "rightLeg" | "back" |
|------------|--------|---------|-----------|------------|-----------|------------|--------|
| ***limb*** |  Head  |  Torso  | Left Arm  | Right Arm  | Left Leg  | Right Leg  | **Note Below* |

\*The selector "`back`" attaches the model to the same place as "`body`" but has some conditions. With a chestplate equipped, the model moves up and backwards by 1 pixel. While the player is crouching, the model moves downwards by one pixel.

`trait_removable` is a simple `:true` or `:false` which determines if the item can be unequipped if it also has a trait currently storing anything. If set to true, the item will control like a bundle where right click inserts items. By default it is set to false and the item will need to be placed in the slot to be controlled with left or right click.

Finally the field `sound_event` optionally asks for a reference to an in game sound to play once the item is equipped. The best way to test in-game sounds would be to run the `/playsound` command. If `sound_event` is excluded, there will be no sound when the item is equipped.

After filling out each field to display the models on both legs while equipped in the boots slot and play an equip sound should look like this: <br>
`[beansbackpacks:equipable={slots:"feet",model:{leftLeg:"namespace:backpack/left_model",rightLeg:"namespace:backpack/right_model"},sound_event:"example:sound"}]`

## Item Model Predicates

Both the Equipable and Placeable Components leverage Item Models to allow for customization. [Item Model Predicates](https://minecraft.wiki/w/Tutorials/Models#Item_predicates) is an advanced way to modify the item's model under specific conditions. The Minecraft Wiki has a full list of vanilla conditions you can check out [HERE](https://minecraft.wiki/w/Tutorials/Models#Item_predicates), and this mod adds a few we'll go over now.

### `"fullness"`

This predicate measures the amount of storage used. `0` being completely empty, and `1` being completely full. As soon as an item is stored the scale begins at `0.1`, the climbs to `1` the closer to full it gets.

### `"no_gui"`

This predicate tests the whether the item is being rendered from inside a GUI, Item Frame or on the ground. `0` if it is and `1` if it's not. Similar to how Spyglasses and Tridents are rendered as a 2D Object in the inventory, but as a 3D Model in a player's hand. Although Spyglasses and Tridents are hardcoded into the game, in their case `1` would display their model and `0` would display as an item.

### `"eating"`

This predicate tests if the item has the `lunch` trait and is currently being used. Use the value `1` for when it's being eaten from and `0` if not.

## References

References are where all of the data driven aspects of this mod come together. The `beansbackpacks:reference` Component holds a reference to a .json file which declares a; Trait Component, Equipable Component, Placeable Comonent, and Attribute Modifiers Component. This section brings all of the prior technical aspects of the mod into one. Play around with the commands and understand how to write Traits, Equipable, and Placeable Components first before beginning this section. Its a doosy...

The Reference Component is simply written as `[beansbackpacks:reference="namespace:example"]` 

`namespace:example` would reference the .json file at `data/namespace/trait_ids/example.json` where all the information about the reference is stored. Inside of that file we need to now describe the Trait, Equipable, Placeable, and Attribute Components.

### Traits

Traits are written similar to how they are seen in the /give command with a few key differences. Since we are specifically looking for a trait, there's no need for the `beansbackpacks:` prefix. Also instead of an `=` to begin the fields, we'll use `:`. Here are examples of the bundle, chest, and bucket traits.


<table>
<thead><tr>
<th class="tg-0lax">Chest</th>
<th class="tg-0lax">Bundle</th>
<th class="tg-0lax">Bucket</th>
</tr>
</thead>
<tbody><tr><td>

```json

  "chest": {
    "rows": 3,
    "columns": 9
  }

```

</td><td>

```json

  "bundle": {
    "size": 3,
    "sound": "crunch"
  }

```

</td><td>

```json

  "bucket": {
    "size": 3
  }
```
</td></tr></tbody></table>


### Equipable

What better place to wear this chest than our chest? Next we'll add an Equipable Component to the reference. 

```json

  "equipable": {
    "slots": "chest"
  }

```

### Placeable

```json

  "placeable": {
    "model": "namespace:item_model"
  }

```

### Attribute Modifiers

Modifiers are something we have not covered yet. They are a vanilla feature responsible for Armor Protection, Weapon Damage, Health, and able to change a mobs Scale, Speed, or Gravity. You can read more about them on [The Minecraft Wiki](https://minecraft.wiki/w/Attribute). In our case lets make the player feel like they're on the moon by decreasing Gravity by half, and adding to the distance they can safely fall from.

```json

  "modifiers": [
    {
      "type": "generic.gravity",
      "amount": -0.5,
      "slot": "feet",
      "id": "namespace:example_modifier",
      "operation": "add_multiplied_base"
    },
    {
      "type": "generic.safe_fall_distance",
      "amount": 4,
      "slot": "feet",
      "id": "rose_boot_step",
      "operation": "add_value"
    }
  ]

```

### Using The Reference

To finish and save our reference we'll save it to `data/namespace/trait_ids/example.json`. The final file should look something like this once it's all together.

```json

{
  "chest": {
    "rows": 3,
    "columns": 9
  },
  "equipable": {
    "slots": "chest"
  },
  "placeable": {
    "model": "namespace:item_model"
  },
  "modifiers": [
    {
      "type": "generic.gravity",
      "amount": -0.5,
      "slot": "chest",
      "id": "example_modifier",
      "operation": "add_multiplied_base"
    },
    {
      "type": "generic.safe_fall_distance",
      "amount": 4,
      "slot": "chest",
      "id": "example_modifier",
      "operation": "add_value"
    }
  ]
}

```

Running the command `/give @p iron_ingot[beansbackapcks:reference="namespace:example"]` will give us an Iron Ingot that once equiped in the Chestplate Slot will grant us moon-like gravity and will be able to hold a chest's worth of items while being placeable as an entity... phew. Take a look at [the built-in trait_ids](https://github.com/BeansGalaxy/Beans-Backpacks-3/tree/master/common/src/main/resources/data/beansbackpacks/trait_ids) that are responsible for all the items added by the mod. `rose_boots.json` and `gold_backpack.json` are great examples to *reference* if you need help.

If by chance you'd like to modify existing values, just create a .json file with a matching name and file path in your data-pack to override it.

## Ender Items

Ender items allow for traits to be accessed globally. All Ender Items referencing the same trait and created by the same player will access the same inventory. Similar to Ender Chests, but your friend could access your items if you create one and give it to them. By default, the Empty Ender Pouch works like a bundle and references the `trait_id` "`vanilla_bundle`". The `beansbackpacks:bundle` item references the exact same `vanilla_bundle.json` but because of the component and being on the `beansbackapcks:ender_pouch` item, the inventory is synced between all Ender Pouches with the matching component. 

Lets walk though an example to make this more clear. The Lunch Box item holds 2 stacks of edible items because it references the Trait ID `beansbackpacks:lunchbox`. Running this give command will give the player an Empty Ender Pouch item which references that same Trait ID that the Lunch Box references. <br>
`/give @a beansbackpacks:empty_ender_pouch[beansbackpacks:empty_ender="beansbackpacks:lunch_box"]` 

The Empty Ender Pouch item we've just created can now see the Traits of the reference. In order to point it to any data like Item Stacks or Fluid Amounts we'll also need a player to specify where that data is. Right-Clicking the item while holding it will create an entry for your player and allow you to start using the Ender Pouch just like the Lunch Box. Unlike the other Components in this mod, `beansbackpacks:empty_ender` only works while on the Empty Ender Pouch Item. 
