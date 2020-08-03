# General
This section covers customization of Dungeon Crawl with datapacks. It is highly recommended to become familiar with the JSON-format before you start editing. Infomation on how to create a datapack can be found on the [Minecraft Wiki](https://minecraft.gamepedia.com/Data_Pack).
# Loot
## The Datapack Structure
### Loot Tables
All loot tables used for chests and similiar blocks are located at **data/dungeoncrawl/loot_tables/chests/**.
Currently, it contains the following loot tables:
File Name | Use Case
--------- | --------
kitchen.json | **currently unused**
library.json | Used in the large node with bookshelves.
secret_room.json | Used in the secret room.
stage_1.json | Used in the first layer of a dungeon.
stage_2.json | Used in the second layer of a dungeon.
stage_3.json | Used in the third layer of a dungeon.
stage_4.json | Used in the fourth layer of a dungeon.
stage_5.json | Used in the fifth layer of a dungeon.
supply_chest.json | Used in the starter room.
treasure_room.json | Used in the final loot room.

Additionally, other loot tables are stored in **data/dungeoncrawl/loot_tables/misc/**

File Name | Use Case
--------- | --------
dispenser_1.json | Automatically applied to all dispensers on the first layer of a dungeon.
dispenser_2.json | Automatically applied to all dispensers on the second layer of a dungeon.
dispenser_3.json | Automatically applied to all dispensers on the third and all following layers of a dungeon.

To change any of the loot tables, simply override it's file with a datapack.

### Treasure Files
In Addition to the loot tables, there are also treasure item files located at **data/dungeoncrawl/treasure/**.
These files are very similiar to loot_tables and are used to determine the item that is used when the **dungeoncrawl:random_item** loot function is used during loot generation for a chest. Each entry must and can only have a value for the item's resource name and it's weight:
```json
{
    "item": "minecraft:leather_boots",
    "weight": 1
}
```
A complete treasure file could look like this:
```json
[
  {
    "item": "minecraft:leather_boots",
    "weight": 1
  },
  {
    "item": "minecraft:leather_leggings",
    "weight": 1
  },
  {
    "item": "minecraft:leather_chestplate",
    "weight": 1
  },
  {
    "item": "minecraft:leather_helmet",
    "weight": 1
  },
  {
    "item": "minecraft:chainmail_boots",
    "weight": 1
  },
  {
    "item": "minecraft:chainmail_leggings",
    "weight": 1
  },
  {
    "item": "minecraft:chainmail_chestplate",
    "weight": 1
  },
  {
    "item": "minecraft:chainmail_helmet",
    "weight": 1
  },
  {
    "item": "minecraft:wooden_pickaxe",
    "weight": 3
  },
  {
    "item": "minecraft:wooden_axe",
    "weight": 2
  },
  {
    "item": "minecraft:wooden_hoe",
    "weight": 2
  },
  {
    "item": "minecraft:stone_pickaxe",
    "weight": 4
  },
  {
    "item": "minecraft:iron_shovel",
    "weight": 2
  },
  {
    "item": "minecraft:stone_hoe",
    "weight": 2
  },
  {
    "item": "minecraft:stone_axe",
    "weight": 2
  }
]
```
For more information on how the treasure files are used, see the [Loot Function](https://github.com/XYROC/DungeonCrawl/wiki/Datapack-Customization#random--item) section.
All treasure files can be overwritten by a datapack.

## Loot Functions
Dungeon Crawl provides several loot functions. All of those loot functions and their effect, requirements, etc... are explained and listed below.
### Enchanted Book
Name: **dungeoncrawl:enchanted_book**

Required Additional Information: **stage**

*The stage parameter determines the loot level of the item. This should be equal to the stage (dungeon layer) the loot table  with this function gets used in in most cases. Please note that this parameter might get renamed to "loot_level" in the future.*

Effect: Creates an enchanted book. The enchantment level depends on the loot level (stage parameter).*

Implementation Example:
```json
{
    "type": "item",
    "name": "minecraft:air",
    "weight": 1,
    "functions": [
        {
            "function": "dungeoncrawl:enchanted_book",
            "stage": 1
        }
    ]
}
```
*The item name "minecraft:air" does not matter in this case, since an enchanted book gets created by the loot function anyway.*

### Material Blocks
Name: **dungeoncrawl:material_blocks**

Required Additional Information: **None**

Effect: Creates a stack of 16 - 32 blocks of the material block of either a theme or a sub-theme fitting for the biome the chest is in.

Implementation Example:
```json
{
    "type": "item",
    "name": "minecraft:air",
    "weight": 1,
    "functions": [
        {
            "function": "dungeoncrawl:material_blocks"
        }
    ]
}
```
*The item name "minecraft:air" does not matter in this case, since a stack of blocks gets created by the loot function anyway.*
### Random  Item
Name: **dungeoncrawl:random_item**

Required Additional Information: **stage**
*The stage parameter determines the loot level of the item. This should be equal to the stage (dungeon layer) the loot table  with this function gets used in in most cases. Please note that this parameter might get renamed to "loot_level" in the future.*

Effect: Creates a random enchanted item based on the loot level (stage parameter).

This function uses the treasure files based on the rule below. For more information on that, visit the [Treasure Files](https://github.com/XYROC/DungeonCrawl/wiki/Datapack-Customization#treasure--files) section.
Loot Level | Treasure File
---------- | -------------
1 | data/dungeoncrawl/treasure/stage_1.json
2 | data/dungeoncrawl/treasure/stage_2.json
3 | data/dungeoncrawl/treasure/stage_3.json
4 | data/dungeoncrawl/treasure/stage_4.json
All other levels | data/dungeoncrawl/treasure/stage_5.json

Implementation Example:
```json
{
    "type": "item",
    "name": "minecraft:air",
    "weight": 6,
    "functions": [
        {
            "function": "dungeoncrawl:random_item",
            "stage": 1
        }
    ]
}
```
*The item name "minecraft:air" does not matter in this case, since a random item gets created by the loot function anyway.*
### Random Potion
Name: **dungeoncrawl:random_potion**

Required Additional Information: **stage**
*The stage parameter determines the loot level of the item. This should be equal to the stage (dungeon layer) the loot table  with this function gets used in in most cases. Please note that this parameter might get renamed to "loot_level" in the future.*

Effect: Creates a random potion based on the loot level (stage parameter).

Implementation Example:
```json
{
    "type": "item",
    "name": "minecraft:air",
    "weight": 1,
    "functions": [
        {
            "function": "dungeoncrawl:random_potion",
            "stage": 1
        }
    ]
}
```
...
### Shield
Name: **dungeoncrawl:shield**

Required Additional Information: **None**

Effect: Creates a shield with random patterns.

Implementation Example:
```json
{
    "type": "item",
    "name": "minecraft:shield",
    "weight": 1,
    "functions": [
        {
            "function": "dungeoncrawl:shield"
        }
    ]
}
```

### Suspicious Stew
Name: **dungeoncrawl:suspicious_stew**

Required Additional Information: **None**

Effect: Creates a suspicious stew with various random effects.

Implementation Example:
```json
{
    "type": "item",
    "name": "minecraft:air",
    "weight": 1,
    "functions": [
        {
            "function": "dungeoncrawl:suspicious_stew"
        }
    ]
}
```
---
# Theming
## Custom Themes
A theme defines the primary look of a dungeon, with each one of them having a unique ID (integer). If a theme uses an ID that is already in use by another theme, it will override that theme. For example, if you were to override the default theme with the id zero, then all you have to do is create a new theme with the same id (zero) and it will replace the original theme. Overriding the same ID multiple times is not recommended.

To see a list of all used model ids, visit the [IDs section](https://github.com/XYROC/DungeonCrawl/wiki/IDs).

A normal theme does have the parameters "normal", "solid", "stairs", "solid_stairs", "floor", "material", and "wall":

Name | Use Case
---- | --------
normal | A non-solid block
solid | A solid block
stairs | Non-solid stairs
solid_stiars | Solid stairs
floor | The floor (non-solid)
material | Currently only used as loot in chests. (Loot function "dungeoncrawl:material_blocks") (non-solid)
wall | A wall block (e.g. cobblestone wall). Used rarely, if at all. (non-solid)

*Solid blocks replace air during the dungeon generation while non-solid ones do not. View the [models section](https://github.com/XYROC/DungeonCrawl/wiki/Datapack-Customization#models) for more information.*

To create a theme, you will have to assign a value to each of those parameters. Each parameter can either have a value of the type "block" or of the type "random_block". As you probably expected, the "block" type does contain exactly one block while the "random_block" type contains multiple "block" type entries that have a weight value. The weight value defines, how likely an entry is to be chosen from all others. The higher the weight the higher the chance. If entry A has twice the weight of entry B, then chance of entry A to be chosen is twice as high as the chance of entry B.

Here is an example for the "block" and "random_block" types: 
*(The parameter "normal" is assigned a value of the type "block", while "solid" is assigned one of the type "random_block")*

```json
{
    "normal": {
        "type": "block",
        "block": "minecraft:cobblestone"
    },
    "solid": {
        "type": "random_block",
        "blocks": [
            {
                "block": "minecraft:stone_bricks",
                "weight": 1
            },
            {
                "block": "minecraft:cracked_stone_bricks",
                "weight": 3
            }
        ]
    }
}
```
If you wish, you can also add extra BlockState data to a block entry. The given properties will then be applied to the block (if applicable).
Example: 

```json
{
    "type": "block",
    "block": "minecraft:smooth_stone_slab",
    "data": {
        "type": "double"
    }
}
```
*Note the "data" section in the block entry.*

To find out the names of a block's properties and its values, inspect a block ingame with F3 and look at the properties on the right:
![](http://xiroc.ovh/old/dungeoncrawl/wiki/blockstate.png)

Now, all that remains to do is to assign a value to each parameter, set a value for the "id" field and set "type" to "theme" to mark the file as a theme file.

A finished theme could look like this:
```json
{
	"type": "theme",
	"id": 128,
	"theme": {
		"normal": {
			"type": "random_block",
			"blocks": [
				{
					"block": "minecraft:cobblestone",
					"weight": 1
				},
				{
					"block": "minecraft:smooth_stone_slab",
					"data": {
						"type": "double"
					},
					"weight": 1
				}
			]
		},
		"solid": {
			"type": "block",
			"block": "minecraft:piston",
			"data": {
				"facing": "up"
			}
		},
		"floor": {
			"type": "block",
			"block": "minecraft:cracked_stone_bricks"
		},
		"stairs": {
			"type": "block",
			"block": "minecraft:cobblestone_stairs"
		},
		"solid_stairs": {
			"type": "block",
			"block": "minecraft:stone_brick_stairs"
		},
		"material": {
			"type": "block",
			"block": "minecraft:cracked_stone_bricks"
		},
		"wall": {
			"type": "block",
			"block": "minecraft:cobblestone_wall"
		}
	}
}
```

Once you have your finished theme file, place it in the datapack directory **data/dungeoncrawl/theming/themes/** or a subdirectory of it. Generally, all theming-related files (themes, sub-themes, randomizers, mappings) have to be located somewhere in **data/dungeoncrawl/theming/**.

## Custom Sub-Themes (Coming Soon)

## Custom Theme Mappings (Coming Soon)

## Custom Theme Randomizers (Coming Soon)

# Models
## Model Creation (Coming Soon)

## Custom Models (Coming Soon)
