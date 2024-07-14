Combs are special items that a centrifuge can turn into other items. In the datapack folder structure, they belong in the `complicated_bees/comb` folder. They are defined as follows:

```json
{
  "outer_color": "HEX STRING",
  "inner_color": "HEX STRING",
  "products": [
    {
      "item": "RESOURCE LOCATION",
      "count": "POSITIVE INT - OPTIONAL, DEFAULT 1",
      "nbt": {
         "NBT DATA - OPTIONAL, DEFAULT EMPTY"
      },
      "chance": "FLOAT BETWEEN 1 AND 0 - OPTIONAL, DEFAULT 1"
    }
  ]
}
```

The `outer_color` and `inner_color` fields define the tinting of the comb item. The `products` list defines a list of `Products` that the comb will produce in the centrifuge.