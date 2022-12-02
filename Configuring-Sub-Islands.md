Sub islands can be configured using the **mcskyblock-biomes.json** file in v3.1.3+. This should support modded biomes and blocks added to the Fabric/Forge registries - provided that the mods that add those are higher in the loadorder than this mod. The format of the JSON file is as follows:

```
[
  {
    "biome": "minecraft:plains",
    "base": "minecraft:grass_block",   // optional
    "fluid": "minecraft:water",        // optional
    "accessory": "minecraft:sunflower" // optional
  }
]
```

There are additional properties for configuring sub islands in the main **mcskyblock.json** configuration file:
```
worldGen > SUB_ISLAND_DISTANCE // The distance from the world origin before sub islands begin to spawn
worldGen > SUB_ISLAND_RADIUS   // The circle-based radius of the sub island
worldGen > SUB_ISLAND_DEPTH    // The depth of the island, tapers off at a rate of radius-x, where x is the current depth
```
