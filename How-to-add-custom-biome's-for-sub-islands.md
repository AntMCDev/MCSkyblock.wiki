## Sub Island Configuration
On the load of mcskyblock, it looks in mincrafts directory -> ```config/mcskyblock/biomes``` for a biomes json configuration file. 

Below is a list of all the options that you can use to alter the islands and how they are setup.

**biome:(mandatory)** The name of the biome for the island.

**base:(mandatory)**  This is the base block of the island. Most the time this is "mincraft:grass_block".

**fluid:(optional)** A type of fluid that you would like to pool the island with. example: "mincraft:water"

**accessory(optional)**:  The top center block of the island. This is used for saplings and other misc blocks. example:  "minecraft:oak_sapling" 

## Alter vanilla islands 

By default there should be a file called  ```Minecraft-Folder/conf/mcskyblock/biomes/vanilla.json```  feel free to edit this file to your liking.

## Oh the biomes you go example 

create a new file in ```Minecraft-Folder/conf/mcskyblock/biomes/```  called ```byg.json```

start to add the custom blocks and biomes.  Below is an example of adding one of the custom biomes from oh the biomes you go.


```json
[
  {
    "biome": "byg:allium_fields",
    "base": "minecraft:grass_block",
    "accessory": "byg:red_oak_sapling"
  }
]
``` 

