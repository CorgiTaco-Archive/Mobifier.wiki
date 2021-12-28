This page will cover the available conditions that come shipped with Mobifier by default
# Attribute Condition
The attribute condition lets you check a mob's current attributes such as HP or attack damage with a [double comparator](https://github.com/CorgiTaco/Mobifier/wiki/Double-Comparator).

```json
  "conditions_to_apply": [
    {
      "attribute_is": {
        "minecraft:generic.max_health": ">=5"
      },
      "type": "mobifier:attribute_is"
    }
  ]
```