Sub islands can be configured using the **mcskyblock-biomes.json** file in v3.1.3+. The format of the JSON file is as follows:

```json
[
  {
    "biome": "minecraft:plains",
    "base": "minecraft:grass_block",   // optional
    "fluid": "minecraft:water",        // optional
    "accessory": "minecraft:sunflower" // optional
  }
]
```

There are additional properties for configuring sub islands in the main * mcskyblock.json configuration file:
```
worldGen > SUB_ISLAND_DISTANCE // The distance from the world origin before sub islands begin to spawn
worldGen > SUB_ISLAND_RADIUS   // The circle-based radius of the sub island
worldGen > SUB_ISLAND_DEPTH    // The depth of the island, tapers off at a rate of radius-x, where x is the current depth
```
