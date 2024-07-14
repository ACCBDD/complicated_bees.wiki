The vast majority of configuration for this mod can be done through datapacks. 

# Product
A Product is an internal data structure that is used in Comb and Species definitions. It is essentially a representation for an item stack that can take nbt data, item count, and chance. It is defined as follows:

```json
{
      "item": "RESOURCE LOCATION",
      "count": "POSITIVE INT - OPTIONAL, DEFAULT 1",
      "nbt": {
         "NBT DATA - OPTIONAL, DEFAULT EMPTY"
      },
      "chance": "FLOAT BETWEEN 1 AND 0 - OPTIONAL, DEFAULT 1"
}
```

The fields here are self-explanatory.

# Chromosome
A Chromosome is an internal data structure that is used in [Species](#species) definitions. It is a representation for a list of genes and their data. It is *generally* defined as follows:

```json
{  
  "GENE RESOURCE LOCATION": {
    "data": "DATA - OPTIONAL, DEFAULT VARIES BY GENE",
    "dominant": "BOOLEAN - OPTIONAL, DEFAULT TRUE"
  }
}
```

The fields here are self-explanatory. For more information on the available base mod genes, check out the Genes page.

# Comb
A Comb is a special item that a centrifuge can turn into other items. In the datapack folder structure, it belongs in the `complicated_bees/comb` folder. It is defined as follows:

```json
{
  "outer_color": "HEX STRING",
  "inner_color": "HEX STRING",
  "products": [
    "COMMA SEPARATED LIST OF Products - OPTIONAL, DEFAULT EMPTY"
  ]
}
```

* The `outer_color` and `inner_color` fields define the tinting of the comb item. 
* The `products` list defines the [Products](#product) that the comb will produce in the centrifuge.

# Species
A Species defines a species of bee available in the mod. In the datapack folder structure, it belongs in the `complicated_bees/species` folder. It is defined as follows:

```json
{
  "dominant": "BOOLEAN - OPTIONAL, DEFAULT FALSE",
  "color": "HEX STRING",
  "products": [
    "COMMA SEPARATED LIST OF Products - OPTIONAL, DEFAULT EMPTY"
  ],
  "specialty_products": [
    "COMMA SEPARATED LIST OF Products - OPTIONAL, DEFAULT EMPTY"
  ],
  "default_chromosome": "Chromosome DEFINITION - OPTIONAL, DEFAULT EMPTY"
}
```

* The `dominant` field defines whether this species is dominant or not. 
* The `color` field defines the outline color of bees where this species is genetically active. 
* The `products` field defines [Products](#product) this species will normally produce.
* The `specialty_products` field defines [Products](#product) this species will produce when ecstatic (all bee requirements are exactly satisfied - i.e. temperature and humidity are exact, not tolerated)
* The `default_chromosome` field defines a [Chromosome](#chromosome) that the species will use as its 'purebred' version dropping from hives as well as the chromosome that will generate on a bee when a `Mutation` creates this species.

# Flower
A Flower is a set of blocks that will count as satisfying a `complicated_bees:flower` gene pointing to said Flower. In the datapack folder structure, it belongs in the `complicated_bees/flower` folder. It is defined as follows:

```json
{
  "blocks": [
    "COMMA SEPARATED LIST OF RESOURCE LOCATIONS - OPTIONAL, DEFAULT EMPTY"
  ],
  "tags": [
    "COMMA SEPARATED LIST OF BLOCK TAGS - OPTIONAL, DEFAULT EMPTY"
  ]
}
```

* The `blocks` field defines a list of blocks that will count as this `Flower`.
* The `tags` field defines a list of block tags that will count as this `Flower`.

# Mutation
A Mutation is a 'recipe' that takes two species and has a chance of producing a third species. Every time two chromosomes combine, if the two chromosomes can result in a `Mutation`, the mod will roll to see if a `Mutation` occurs. If it does, the game wholesale replaces the resulting chromosome with the result `Species'` `default_chromosome`. In the datapack folder structure, it belongs in the `complicated_bees/mutation` folder. It is defined as follows:

```json
{
  "first": "Species RESOURCE LOCATION",
  "second": "Species RESOURCE LOCATION",
  "result": "Species RESOURCE LOCATION",
  "chance": "FLOAT BETWEEN 1 AND 0"
}
```

* The `first`, `second`, and `result` fields are resource locations pointing to [Species](#species) for their respective roles.
* The `chance` field defines the chance that a collision of the `first` and `second` species will result in the `result` [Species](#species).