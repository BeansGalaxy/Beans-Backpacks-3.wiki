This mod is made possible by leveraging the new Data Components added in 1.20.5. By using commands you're able to turn any item into a backpack, lunch box, quiver or vial. As a general rule, the items that can be inserted into these cannot be items not allowed in shulker boxes or items that have another trait. Later in the wiki when I say "holds all kinds of items", refer to this. Here are examples how to give a player a diamond that acts like the various storage types. Be aware that items already with unique functions like buckets or vanilla bundles might not work correctly with these components attached. 

As example, we will use the give command. To add data components to items, follow the item's id with square brackets. Inside the brackets is where you will write the components like this: <br>
`/give @p minecraft:diamond[beansbackpacks:bundle={size:4,sound:"HARD"}]`.

All traits have a optional `sound` field that determines the sound of inserting/removing items. The options for sounds are: `HARD`, `SOFT`, `VWOOMP`, `CRUNCH`, and `CLAY`. With the field excluded from the command the sound will default to `HARD`

# What are Traits?

Traits are the term used for the Data Components that must be applied to a item to convert it to one of the many storage types this mod adds. Only a single trait should be on an item at a time or else unexpected results might occur. Below are the technical IDs for each trait that this mod adds.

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

# Other Components

### `beansbackpacks:placeable`
**Fields:** `custom_model`/`backpack_texture`, `sound`

When attached to an item, right clicking will place it down as an entity. If a trait is present then the entity will be converted into a backpack with functionality unique to that trait such as opening a menu when right clicked. The `custom_model` & `backpack_texture` fields determine the appearance of the backpack. Either one or none of them can be present at a time, if none are included then no model will be provided.

`custom_model` takes a reference to a [.json item model](https://minecraft.wiki/w/Model#Item_models). Models are saved in a Resource Pack under the file path `assets/[namespace]/models/backpack/`. If I were to reference the file `assets/namespace/models/backpack/example.json`, the custom model field would look like `custom_model: "namespace:backpack/example"`. 

`backpack_texture` takes a reference to a .png texture. The texture given will re-skin the default backpack model and display trims if any are present. If the texture I want to use is located at `assets/namespace/textures/backpack/example.json`, I would write `backpack_texture: "namespace:backpack/example"`

The `sound` field determines what the entity will sound like when damaged, destroyed, or placed


### `beansbackpacks:equipable`
**Fields:** `slots`, `equipment_model`/`backpack_texture`, `trait_removable`, `sound_event`

The equipable component allows for any item to be worn in the slot determined by the `slots` field. For example if I wanted the item to be equipable in the boots slot, the component would look like `[beansbackpacks:equipable={slots:"feet"}]` The option for slots are:

| *name*          | "feet" |  "legs"  |  "chest"   | "head" |    "armor"     | "body" |    "torso"     |
|-----------------|--------|----------|------------|--------|----------------|--------|----------------|
| ***equipment*** | boots  | leggings | chestplate | helmet | any armor slot |  back  | chest and back |

The next fields `equipment_model` & `backpack_texture` again determine the appearance of the equipment. `backpack_texture` is written the same as it is in the placeable component, but `equipment_model` is similar but more complex than `custom_model`. We need to attach the correct [.json item model](https://minecraft.wiki/w/Model#Item_models) to the correct limb. Continuing with the boots example above, we can attach models to each leg by writing: <br>
`{leftLeg:"namespace:backpack/left_model",rightLeg:"namespace:backpack/right_model"}`

| *name*     | "head" | "body" | "leftArm" | "RightArm" | "leftLeg" | "rightLeg" | "back" |
|------------|--------|---------|-----------|------------|-----------|------------|--------|
| ***limb*** |  Head  |  Torso  | Left Arm  | Right Arm  | Left Leg  | Right Leg  | **Note Below* |

\*The selector "`back`" attaches the model to the same place as "`body`" but has some conditions. With a chestplate equipped, the model moves up and backwards by 1 pixel. While the player is crouching, the model moves downwards by one pixel.

`trait_removable` is a simple `:true` or `:false` which determines if the item can be unequipped if it also has a trait currently storing anything. If set to true, the item will control like a bundle where right click inserts items. By default it is set to false and the item will need to be placed in the slot to be controlled with left or right click.

Finally the field `sound_event` optionally asks for a reference to an in game sound to play once the item is equipped. The best way to test in-game sounds would be to run the `/playsound` command. If `sound_event` is excluded, there will be no sound when the item is equipped.

After filling out each field to display the models on both legs while equipped in the boots slot and play an equip sound should look like this: <br>
`[beansbackpacks:equipable={slots:"feet",model:{leftLeg:"namespace:backpack/left_model",rightLeg:"namespace:backpack/right_model"},sound_event:"example:sound"}]`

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

# Item Model Predicates

Both the Equipable and Placeable Components leverage Item Models to allow for customization. [Item Model Predicates](https://minecraft.wiki/w/Tutorials/Models#Item_predicates) is an advanced way to modify the item's model under specific conditions. The Minecraft Wiki has a full list of vanilla conditions you can check out [HERE](https://minecraft.wiki/w/Tutorials/Models#Item_predicates), and this mod adds a few we'll go over now.

### `"fullness"`

This predicate measures the amount of storage used. `0` being completely empty, and `1` being completely full. As soon as an item is stored the scale begins at `0.1`, the climbs to `1` the closer to full it gets.

### `"no_gui"`

This predicate tests the whether the item is being rendered from inside a GUI, Item Frame or on the ground. `0` if it is and `1` if it's not. Similar to how Spyglasses and Tridents are rendered as a 2D Object in the inventory, but as a 3D Model in a player's hand. Although Spyglasses and Tridents are hardcoded into the game, in their case `1` would display their model and `0` would display as an item.

### `"eating"`

This predicate tests if the item has the `lunch` trait and is currently being used. Use the value `1` for when it's being eaten from and `0` if not.

<h3 align="right"><br>Tecnical Overview<br><a href="References">References</a></h3>