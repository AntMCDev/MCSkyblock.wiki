## Sub Island Configuration
Please see [Configuring-Sub-Islands](https://github.com/AntMCDev/MCSkyblock/wiki/Configuring-Sub-Islands) for a deeper understanding of the sub island configuration.

## Alter vanilla islands 
By default there should be a file called **/config/mcskyblock/biomes/vanilla.json**, feel free to edit this file to your liking.

## [Example] Oh The Biomes You Go
Create a new file in **/config/mcskyblock/biomes/** called **byg.json** and add the blocks you want to have generate for any biomes (including modded blocks). Below is an example of adding one of the custom biomes from _Oh The Biomes You Go_:

```json
[
  {
    "biome": "byg:allium_fields",
    "base": "minecraft:grass_block",
    "accessory": "byg:red_oak_sapling"
  }
]
``` 

