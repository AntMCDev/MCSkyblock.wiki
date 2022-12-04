## Customizing the spawn chest.

MCSkyblock comes with the option to generate a chest at the main island(_MAIN_ISLAND_CHEST_). One can customize the contents of the chest to there liking. The json file to do such is located **/config/mcskyblock/loot/spawn_loot.json**

Each json object has the following options.

**item:** The item that you would like to add to the chest.

**count:** The amount of the _item_ that you would like to spawn in the chest.

**pos:** Indicates which slot in the chest the item or items should be placed. The minimum number is 0 while the max slot is 26. Please do not add multi items to the same pos.

### General Config
Make sure that the MAIN_ISLAND_CHEST setting under worldGen in the main config is set to true.

## Default Settings
Below is the default settings when the _MAIN_ISLAND_CHEST_ is set to true.
```json
[
  {
    "item": "minecraft:ice",
    "count": 1,
    "pos": 0
  },
  {
    "item": "minecraft:lava_bucket",
    "count": 1,
    "pos": 1
  },
  {
    "item": "minecraft:sugar_cane",
    "count": 1,
    "pos": 9
  },
  {
    "item": "minecraft:sea_pickle",
    "count": 1,
    "pos": 10
  },
  {
    "item": "minecraft:obsidian",
    "count": 10,
    "pos": 26
  },
  {
    "item": "minecraft:glow_berries",
    "count": 1,
    "pos": 11
  }
]
```