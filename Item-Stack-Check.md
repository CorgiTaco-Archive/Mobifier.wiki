Item stack check lets you check the different properties of item (stacks).
* `item` is the registry ID of the item being checked.
* `durability_is`, `stacksize_is`, `enchantment_check` are optional fields but one must be specified in order for this condition to function.
* `durability_is` & `stacksize_is` use a [double comparator](https://github.com/CorgiTaco/Mobifier/wiki/Double-Comparator) to check the value.
* `enchantment_check` lets you check the level of a specific enchantment with a [double comparator](https://github.com/CorgiTaco/Mobifier/wiki/Double-Comparator) to check the value.

```json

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
  }
```