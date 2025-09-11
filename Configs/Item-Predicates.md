This page covers a more detailed explaination for the item predicates that is used in these configs:

- **Items** sub-config in cost configs such as Costs / Grave Opening-Breaking Costs / Items
- Player / **Blacklist Items** config

## Note

Make sure to ignore all new lines in the NBT syntax or examples.

For example in this example:

```
[
   {
      items: [
         minecraft:diamond"
      ],
      count: {
         min: 5
      }
   }
]
```

Since you can't use new lines in chat, you have to get rid of all new lines. So something like this:

```
/function sgrave2:internal/config/change/costs/grave_generation_costs/with_item/items/change_list {value:[{items: ["minecraft:diamond"], count: {min: 5}}]}
```

In most cases, spaces are ignored. You can also replace `"` with `'`. In most cases, you can also omit `minecraft:`; so these are all correct and have the same results:

```
{value:[{items:["minecraft:diamond"],count:{min:5}}]}

{ value : [ { items:["diamond"]  , count:    {min:5}}]}

{value :[{items: ['minecraft:diamond'], count: {min:5}}]}
```

## Format

The format is <code>{value: [<i>item_predicate</i>, <i>item_predicate</i>, ...]}</code>.

If the item passes at least one of the `item_predicate`s, the item will be matched by the config.

`item_predicate` format:

<pre><code>{
   items: <i>item</i>,
   count: {
      min: <i>min_count</i>,
      max: <i>max_count</i>
   },
   components: <i>data_components</i>,
   predicates: <i>data_component_predicates</i>
}
</code></pre>

> [!NOTE]
>
> Other fields might exist, such as `remove` or `operation` field. These fields don't have anything to do with the item predicate and are used for the config. They are explained in the description (tooltip) of the config.

- <i>`item`</i>:\
   A list of IDs of items (e.g. minecraft:diamond, minecraft:diamond_sword, travelersbackpack:standard). The item only needs to match one of these IDs.

   You can find the ID of an item in its tooltips (if it's not there, use F3+H to show it).

   **Format 1:** <code>["<i>item_id</i>", "<i>item_id</i>", ...]</code>

   Example: `["minecraft:diamond", "minecraft:diamond_sword", "travelersbackpack:standard"]`: Matches diamonds, diamond swords and standard backpacks from [traveler's backpack](https://modrinth.com/mod/travelersbackpack) mod.

   **Format 2:** <code>"<i>item_id</i>"</code>

   Equivalent to <code>["<i>item_id</i>"]</code>

   **Format 3:** <code>"#<i>item_tag</i>"</code>

   Example: `"#minecraft:bundles"`: Matches all types of bundles (i.e. all colors of bundles).

   You can find a list of all item tags [here](<https://minecraft.wiki/w/Item_tag_(Java_Edition)>).

- <i>`min_count`</i> and <i>`max_count`</i>:\
   The minimum and maximum stack size of the item.

   The number you see on bottom right corner of items that is usually from 1 to 64? That is the stack size of the item.

   Example: `{items: "minecraft:diamond", count: {min: 5, max: 63}}`: Matches all diamonds that have a stack size from 5 to 63.

- <i>`data_components`</i>: See [data components](#data-components).

- <i>`data_component_predicates`</i>: See [data component predicates](#data-component-predicates).

## Data components

All items have something called data components, which determines how the item behaves.

It's generally not recommended to use `data_components` because the item only matches if each entry exactly matches the respective item's data component's value. You'd generally want to use [data component predicates](#data-component-predicates) instead.

> [!NOTE]
>
> Some behaviors of items are not controlled by data components. Things like bow charging speed cannot be modified or checked by data components and are hardcoded in the game. For a full list see [this wiki page](https://minecraft.wiki/w/Java_Edition_hardcoded_item_properties).

Format:

<pre><code>{
   "<i>data_component_id</i>": <i>value</i> 
   "<i>data_component_id</i>": <i>value</i>,
   ...
}</code></pre>

Example (1.21.2+):

```
components: {
   "minecraft:enchantments": {
      "minecraft:sharpness": 4
   }
}
```

Checks if the item <u>only</u> has a Sharpness IV enchantment.

There are many data components, but I'm not going to only list any of them because all useful data components have a predicate version of themselves. For a list of data components see [this Minecraft wiki page](https://minecraft.wiki/w/Data_component_format#List_of_components).

## Data component predicates

Data component predicates fix the issue for the <i>`data_component`</i> field having to match the exact value of the item data component. 

They are way better than data components when used in item predicates, but only a few data components have a data component predicate version (all of which are actually useful, so don't worry about it.)

Format:

<pre><code>{
   "<i>data_component_predicate_id</i>": <i>value</i> 
   "<i>data_component_predicate_id</i>": <i>value</i>,
   ...
}</code></pre>

Here is a list of what <i>`data_component_predicate_id`</i> can be: ([Full list and more detailed explaination](https://minecraft.wiki/w/Data_component_predicate#List_of_data_component_predicate_types))

### minecraft:enchantments

A list of conditions for the enchantment, seperated by commas (`,`) enclosed in square brackets (`[]`). All conditions must pass.

Condition format:

<pre><code>{
   enchantments: <i>enchantment</i>,
   levels: {
      min: <i>min_level</i>,
      max: <i>max_level</i>
   }
}
</code></pre>

> [!TIP]
>
> You can get a list of all enchantment IDs through the suggestions in `/enchant` command.

- <i>`enchantment`</i>:

   A list of enchantment IDs. The item must have at least one of the enchantments specified here.

   Format:
   <pre><code>[
      "<i>enchantment_id</i>",
      "<i>enchantment_id</i>",
      ...
   ]</code></pre>

- <i>`min_level`</i> and <i>`max_level`</i>:

   The minimum and maximum enchantment level.

Examples:

```
{
   predicates: {
      "minecraft:enchantments": [
         {
            enchantments: ["minecraft:sharpness"],
            levels: {
               min: 4,
               max: 5
            }
         }
      ]
   }
}
```

Matches all items that have the Sharpness enchantment level 4 or 5.

<hr>

```
{
   predicates: {
      "minecraft:enchantments": [
         {
            enchantments: [
               "minecraft:sharpness",
               "minecraft:looting"
            ],
            levels: {
               min: 3,
               max: 4
            }
         }
      ]
   }
}
```

Matches all items that have at least one of these enchantments: Looting III, Looting IV, Sharpness III, Sharpness IV.

<hr>

```
{
   predicates: {
      "minecraft:enchantments": [
         {
            enchantments: [
               "minecraft:sharpness"
            ]
         },
         {
            enchantments: [
               "minecraft:looting"
            ]
         }
      ]
   }
}
```

Matches all items that have both Sharpness and Looting enchantments.

### minecraft:stored_enchantments

Like `minecraft:enchantments`, but for enchanted books. The format is the exact same, with the only difference being the data component predicate name (i.e. `minecraft:stored_enchantments` instead of `minecraft:enchantments`).

### minecraft:damage

Checks the amount of damage (i.e. max durability minus durability) and durability of the item.

Format:

<pre><code>{
   "minecraft:damage": {
      damage: {
         min: <i>min_damage</i>,
         max: <i>max_damage</i>
      },
      durability: {
         min: <i>min_durability</i>,
         max: <i>max_durability</i>
      }
   }
}
</code></pre>

Examples:

`{"minecraft:damage": {damage: {max: 0}}}`: Matches all items that are not damaged at all.

`{"minecraft:damage": {durability: {min: 10, max: 130}}}`: Matches all items that are have a durability that is from 10 to 130.

`{"minecraft:damage": {damage: {max: 0}, durability: {min: 1561, max: 1561}}}`: Matches all items that have a durability of 1561 and are not damaged (i.e. all undamaged items that have a max durability of 1561)

### minecraft:container

Checks for items inside a container (shulker boxes, chests, barrels, etc). Normally, shulker boxes are the only container that can store items inside them when in item form, so this is mostly used for shulker boxes.

> [!NOTE]
>
> Bundles are <u>not</u> considered a container, so this data component predicate doesn't apply to bundles. If you want to check for items inside a bundle, use [`minecraft:bundle_contents`](#minecraftbundle_contents) data component predicate instead.

Format:

<pre><code>{
   "minecraft:container": {
      items: {
         contains: <i>item_test</i>,
         size: {
            min: <i>min_size</i>,
            max: <i>max_size</i>
         }
      }
   }
}
</code></pre>

- <i>`item_test`</i>: A list of item predicates. Each item predicate must be matched by an item stack inside the container.

   > [!NOTE]
   >
   > If you don't know what item predicates are, it's basically what this page is about. So yes, you can have an item predicate inside an item predicate.

   Format:
   <pre><code>[
      <i>item_predicate</i>,
      <i>item_predicate</i>,
      ...
   ]</code></pre>

   > [!WARNING]
   >
   > The items inside the conatiner are <u>not</u> the one getting matched, it's the container itself that is getting matched. 
   >
   > For example; `{predicates: {"minecraft:container": {contains: [{items: "minecraft:netherite_ingot"}]}}` will not match all netherite ingots inside of a container; it would match all containers that have a netherite ingot.

- <i>`min_size`</i> and <i>`max_size`</i>: The minimum and maximum size of (aka. the number of item stacks in) the container.

Examples:

```
{
   "minecraft:container": {
      items: {
         contains: [
            {
               items: [
                  "minecraft:diamond_shovel",
                  "minecraft:diamond"
               ]
            }
         ]
      }
   }
}
```

Matches all containers that have either a diamond or a diamond shovel.

<hr>

```
{
   "minecraft:container": {
      items: {
         contains: [
            {
               items: [
                  "minecraft:diamond_shovel"
               ]
            },
            {
               items: [
                  "minecraft:diamond"
               ]
            }
         ]
      }
   }
}
```

Matches all containers that have both a diamond and a diamond shovel.

<hr>

```
{
   "minecraft:container": {
      items: {
         size: {
            max: 2
         }
      }
   }
}
```

Matches all containers that have no more than 2 slots filled.

<hr>

```
{
   "minecraft:container": {
      items: {
         contains: [
            {
               items: "minecraft:diamond"
            },
            {
               items: "minecraft:diamond_boots"
            }
         ]
         size: {
            max: 3
         }
      }
   }
}
```

Matches all containers that have no more than 3 slots filled. One slot is a diamond item stack and another slot is a diamond boots item stack.

### minecraft:bundle_contents

Like `minecraft:containers`, but for bundles. The format is the exact same, with the only difference being the data component predicate name (i.e. `minecraft:bundle_contents` instead of `minecraft:containers`).
