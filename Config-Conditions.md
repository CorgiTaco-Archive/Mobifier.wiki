# Config conditions
## Attribute Condition
The attribute condition lets you check a mob's current attributes such as HP or attack damage with a double(decimal) comparator.

The double comparator functions like so: "<comparator> <decimal/integer>". 

I.e: 
x = Attribute

`">=5"` (x greater than or equal to 5)

`"<=10"` (x less than or equal to 10)

`"<25"` (x less than to 25)

`">13"` (x greater than or equal to 13)

`"==10"` (x is equal to 10)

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