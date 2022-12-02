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
GEN_ANCIENT_CITY     [true/false]    - Should ancient cities spawn?
GEN_BASTION_REMNANT  [true/false]    - Should bastions spawn?
GEN_BURIED_TREASURE  [true/false]    - Should buried treasure spawn?
GEN_DESERT_PYRAMID   [true/false]    - Should desert pyramids spawn?
GEN_END_CITY         [true/false]    - Should end cities spawn?
GEN_FORTRESS         [true/false]    - Should nether fortresses spawn?
GEN_IGLOO            [true/false]    - Should igloos spawn?
GEN_JUNGLE_TEMPLE    [true/false]    - Should jungle temples spawn?
GEN_MINESHAFT        [true/false]    - Should mineshafts spawn?
GEN_NETHER_FOSSIL    [true/false]    - Should nether fossils spawn?
GEN_OCEAN_MONUMENT   [true/false]    - Should ocean monuments spawn?
GEN_OCEAN_RUIN       [true/false]    - Should ocean ruins spawn?
GEN_PILLAGER_OUTPOST [true/false]    - Should pillager outposts spawn?
GEN_RUINED_PORTAL    [true/false]    - Should ruined portals spawn?
GEN_SHIPWRECK        [true/false]    - Should shipwrecks spawn?
GEN_STRONGHOLD       [true/false]    - Should strongholds spawn?
GEN_SWAMP_HUT        [true/false]    - Should swamp huts spawn?
GEN_VILLAGE          [true/false]    - Should villages spawn?
GEN_WOODLAND_MANSION [true/false]    - Should woodland mansions spawn?
GEODE_WEIGHT         [0 <= x <= 100] - Geode spawn weighting?
```

## Drops
```
PHANTOM_ELYTRA
ENDER_DRAGON_HEAD
```