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

# 
