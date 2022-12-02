# Configuration

```
preset: "Classic"   - A classic skyblock experience, just a starting island and a tree with no generated structures (the bounding boxes still generate). 
                      All items are obtainable in this mode.
        "Hybrid"    - You start on a fairly large island, a tree and several different structures generate in the world. Some recipes are disabled compared 
                      to other modes, however all items are still obtainable making use of structures.
        "One Block" - Similar to the classic experience, except you start on a single block with no tree. Snow is the key to progressing in this mode. All 
                      items are obtainable.
        "Custom"    - Way the way you want! However, note that disabling certain configuration options may stop you from being able to get those items.

achievementsEnabled: [true/false] - Enable skyblock-specific achievements
```

## World Generation
```
IS_OVERWORLD_SKYBLOCK: [true/false]   - Generate Overworld as a void?
IS_NETHER_SKYBLOCK:    [true/false]   - Generate Nether as a void?
IS_END_SKYBLOCK:       [true/false]   - Generate End as a void?
GENERATE_MAIN_ISLAND:  [true/false]   - Generate player islands?
MAIN_ISLAND_RADIUS:    [1 >= x >= 10] - Circle-based radius of player islands?
MAIN_ISLAND_DEPTH:     [1 >= x >= 5]  - Depth of player islands (radius tapers of at a rate of radius--)?
MAIN_ISLAND_TREE:      [true/false]   - Generate a tree on player islands?
MAIN_ISLAND_COUNT:     [integer]      - Max player island count (collision may prevent this many from actually spawning)
GENERATE_SUB_ISLANDS:  [true/false]   - Generate biome islands?
SUB_ISLAND_DISTANCE:   [x >= 32]      - The distance at which player islands / biome islands spawn?
SUB_ISLAND_RADIUS:     [1 >= x >= 7]  - Radius of biome islands?
SUB_ISLAND_DEPTH:      [1 >= x >= 5]  - Depth of biome islands?
```

## Structures
```
GEN_ANCIENT_CITY
GEN_BASTION_REMNANT
GEN_BURIED_TREASURE
GEN_DESERT_PYRAMID
GEN_END_CITY
```