# General
This should support modded biomes and blocks added to the Fabric/Forge registries - provided that the mods that add those are higher in the loadorder than this mod

## Example format
### Biome config file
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

### General config file
There are additional properties for configuring sub islands in the main **mcskyblock.json** configuration file:
```
worldGen > SUB_ISLAND_DISTANCE // The distance from the world origin before sub islands begin to spawn
worldGen > SUB_ISLAND_RADIUS   // The circle-based radius of the sub island
worldGen > SUB_ISLAND_DEPTH    // The depth of the island, tapers off at a rate of radius-x, where x is the current depth
```

## Version 3.1.5+
Sub islands can be configured using the **/config/mcskyblock/biomes/** directory in v3.1.5+. It is advisable to store your settings in a file that corresponds to a specific mod - for example, for the BYG mod, store the settings in byg.json - for vanilla biomes, use vanilla.json. For a full example, see: [https://github.com/AntMCDev/MCSkyblock/wiki/How-to-add-custom-biome's-for-sub-islands](https://github.com/AntMCDev/MCSkyblock/wiki/How-to-add-custom-biome's-for-sub-islands)

## Version 3.1.3 / 3.1.4
Sub islands can be configured using the **mcskyblock-biomes.json** file in v3.1.3+