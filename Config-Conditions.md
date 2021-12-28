This page will cover the available conditions that come shipped with Mobifier by default
# Attribute Condition
* The attribute condition lets you check a mob's current attributes such as HP or attack damage with a [double comparator](https://github.com/CorgiTaco/Mobifier/wiki/Double-Comparator). 
* This requires all listed checks to pass.

```json
  "conditions_to_apply": [
    {
      "attribute_is": {
        "minecraft:generic.max_health": ">=5"
      },
      "type": "mobifier:attribute"
    }
  ]
```

# Biome Category Condition
* This condition checks whether or not a the biome a mob is in is within the given biome category. The following biome categories are acceptable arguments: `none`, `taiga`, `extreme_hills`, `jungle`, `mesa`, `plains`, `savanna`, `icy`, `the_end`, `beach`, `forest`, `ocean`, `desert`, `river`, `swamp`, `mushroom`, `nether`, `underground` (1.17+).
* Requires the mob to be in one of these biome categories to pass.
```json
  "conditions_to_apply": [
    {
      "biome_category_is": [
        "icy"
      ],
      "type": "mobifier:biome_category"
    }
  ]
```
# Blocks Are Condition

* This condition checks whether or not block(s) are at an offset position from the entity.

```json
{
  "conditions_to_apply": [
    {
      "has": [
        {
          "is": [
            "minecraft:snow_block"
          ],
          "offset": [
            0,
            -1,
            0
          ]
        }
      ],
      "type": "mobifier:blocks_are"
    }
  ]
}
```

# Blockstates Are Condition
* This condition checks whether or not blockstate(s) are at an offset position from the entity.

```json
  "conditions_to_apply": [
    {
      "has": [
        {
          "is": [
            {
              "Name": "minecraft:oak_sapling",
              "Properties": {
                "stage": "0"
              }
            }
          ],
          "offset": [
            0,
            -1,
            0
          ]
        }
      ],
      "type": "mobifier:blockstates_are"
    }
  ]
```

# Chance Condition
* Lets you argue a percentage chance of this condition passing based off the world's random
```json
{
  "conditions_to_apply": [
    {
      "chance": 0.5,
      "type": "mobifier:chance"
    }
  ]
}
```

# Difficulty Condition
* Let's you argue whether or not the world difficulty will let this condition pass.
```json
{
  "conditions_to_apply": [
    {
      "difficulty_is": {
        "PEACEFUL": false,
        "EASY": true,
        "NORMAL": true,
        "HARD": true
      },
      "type": "mobifier:difficulty"
    }
  ]
}
```

# Every Amount of Days Condition
* Specify every amount of days that this condition will work. I.e: This condition only works on every 5th day(Day 5, 10, 15, 20, 25...)
* `offset` & `day_length` fields are optional.
* `offset` is a shift in days. I.e: `offset=2` would mean that if you specified the condition passes every 5 days, the condition would pass on the world's day 7, 13, 18, 23...
* `amount_of_days` allows you to specify multiple values. I.e: If you specify `"amount_of_days": [5, 7]` the condition will pass every 5th & 7th day.
```json
{
  "conditions_to_apply": [
    {
      "amount_of_days": [
        5, 
        7
      ],
      "offset": 3,
      "day_length": 24000
      "type": "mobifier:every_amount_of_days"
    }
  ]
}
```

# Has In Hand Condition
* Let's you check what's in a mob's `MAIN_HAND` or `OFF_HAND`.
* Each hand uses an [item stack check](https://github.com/CorgiTaco/Mobifier/wiki/Item-Stack-Check).
* Requires all conditions specified to pass.
```json
  "conditions_to_apply": [
    {
      "has_in_hand": {
        "MAIN_HAND": {
          "item": "minecraft:diamond_sword",
          "durability_is": ">500",
          "enchantment_check": {
            "minecraft:sharpness": ">1"
          }
        },
        "OFF_HAND": {
          "item": "minecraft:torch",
          "stack_size_is": ">32"
        }
      },
      "type": "mobifier:has_in_hand"
    }
  ]
```

# In Dimension Condition
* Requires the mob to be in any of the specified dimensions to pass.
```json
  "conditions_to_apply": [
    {
      "dimension_is": [
        "minecraft:overworld",
        "minecraft:end"
      ],
      "type": "mobifier:dimension"
    }
  ]
```

# Inside Structure Condition
* Checks whether or not a mob is inside a structure(or a structure piece if `in_piece` is true) by checking the mob's position against the structure's bounding box.
* `in_piece` field is optional.
```json
  "conditions_to_apply": [
    {
      "structure_is": [
        "minecraft:desert_pyramid"
      ],
      "in_piece": true,
      "type": "mobifier:inside_structure"
    }
  ]
```

# Is Dead Or Dying Condition
* Checks if the mob is dead or dying.
* This condition has no fields.
```json
  "conditions_to_apply": [
    {
      "type": "mobifier:is_dead_or_dying"
    }
  ]
```