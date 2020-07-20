# Theming
**This section requires knowledge of the JSON-format**
## Custom Themes
A theme defines the primary look of a dungeon, with each one of them having a unique ID (integer). If a theme uses an ID that is already in use by another theme, it will override that theme. For example, if you were to override the default theme with the id zero, then all you have to do is create a new theme with the same id (zero) and it will replace the original theme. Overriding the same ID multiple times is not recommended.

A normal theme does have the parameters "normal", "solid", "stairs", "solid_stairs", "floor", "material", and "wall":

Name | Use Case
---- | --------
normal | The default non-solid block
solid | The default solid block
stairs | The non-solid stairs
solid_stiars | The solid stairs
floor | Used for the floor block type (non-solid)
material | Currently only used as loot in chests. (Loot function "dungeoncrawl:material_blocks") (non-solid)
wall | A wall block (e.g. cobblestone wall). Used rarely, if at all. (non-solid)

*Solid blocks replace air during the dungeon generation while non-solid ones do not. View the models section for more information.*

To create a theme, you will have to assign a value to each of those parameters. Each parameter can either have a value of the type "block" or of the type "random_block". As you probably expected, the "block" type does contain exactly one block while the "random_block" type contains multiple "block" type entries that have a weight value. The weight value defines, how likely an entry is to be chosen from all others. The higher the weight the higher the chance. If entry A has twice the weight of entry B, then chance of entry A to be chosen is twice as high as the chance of entry B.

Here is an example for the "block" and "random_block" types: 
*(The parameter "normal" is assigned a value of the type "block", while "solid" is assigned one of the type "random_block")*

```
"normal": {
    "type": "block",
    "block": "minecraft:cobblestone"
},
"solid": {
    "type": "random_block,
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
```
If you wish, you can also add extra BlockState data to a block entry. The given properties will then be applied to the block (if applicable).
Example: 

```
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
![](http://xiroc.ovh/dungeoncrawl/wiki/blockstate.png)

Now, all you have to do is assign a value to each parameter, set a value for the "id" field and set "type" to "theme" to mark the file as a theme file.

A finished theme could look like this:
```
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
