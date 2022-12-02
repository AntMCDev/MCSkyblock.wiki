# Configuration

```
preset: "Classic"   - A classic skyblock experience, just a starting island and a tree with no generated structures (the bounding boxes still generate). 
                      All items are obtainable in this mode.
        "Hybrid"    - You start on a fairly large island, a tree and several different structures generate in the world. Some recipes are disabled compared 
                      to other modes, however all items are still obtainable making use of structures.
        "One Block" - Similar to the classic experience, except you start on a single block with no tree. Snow is the key to progressing in this mode. All 
                      items are obtainable.
        "Custom"    - Way the way you want! However, note that disabling certain configuration options may stop you from being able to get those items.

achievementsEnabled: [true / false] - Enable skyblock-specific achievements
```

## World Generation
```
IS_OVERWORLD_SKYBLOCK: [true / false]   - Generate Overworld as a void?
IS_NETHER_SKYBLOCK:    [true / false]   - Generate Nether as a void?
IS_END_SKYBLOCK:       [true / false]   - Generate End as a void?
GENERATE_MAIN_ISLAND:  [true / false]   - Generate player islands?
MAIN_ISLAND_RADIUS:    [1 >= x >= 10] - Circle-based radius of player islands?
MAIN_ISLAND_DEPTH:     [1 >= x >= 5]  - Depth of player islands (radius tapers of at a rate of radius--)?
MAIN_ISLAND_TREE:      [true / false]   - Generate a tree on player islands?
MAIN_ISLAND_COUNT:     [integer]      - Max player island count (collision may prevent this many from actually spawning)
GENERATE_SUB_ISLANDS:  [true / false]   - Generate biome islands?
SUB_ISLAND_DISTANCE:   [x >= 32]      - The distance at which player islands / biome islands spawn?
SUB_ISLAND_RADIUS:     [1 >= x >= 7]  - Radius of biome islands?
SUB_ISLAND_DEPTH:      [1 >= x >= 5]  - Depth of biome islands?
```

## Structures
```
GEN_ANCIENT_CITY     [true / false]  - Spawn ancient cities?
GEN_BASTION_REMNANT  [true / false]  - Spawn bastions?
GEN_BURIED_TREASURE  [true / false]  - Spawn buried treasure?
GEN_DESERT_PYRAMID   [true / false]  - Spawn desert pyramids?
GEN_END_CITY         [true / false]  - Spawn end cities?
GEN_FORTRESS         [true / false]  - Spawn nether fortresses?
GEN_IGLOO            [true / false]  - Spawn igloos?
GEN_JUNGLE_TEMPLE    [true / false]  - Spawn jungle temples?
GEN_MINESHAFT        [true / false]  - Spawn mineshafts?
GEN_NETHER_FOSSIL    [true / false]  - Spawn nether fossils?
GEN_OCEAN_MONUMENT   [true / false]  - Spawn ocean monuments?
GEN_OCEAN_RUIN       [true / false]  - Spawn ocean ruins?
GEN_PILLAGER_OUTPOST [true / false]  - Spawn pillager outposts?
GEN_RUINED_PORTAL    [true / false]  - Spawn ruined portals?
GEN_SHIPWRECK        [true / false]  - Spawn shipwrecks?
GEN_STRONGHOLD       [true / false]  - Spawn  strongholds?
GEN_SWAMP_HUT        [true / false]  - Spawn swamp huts?
GEN_VILLAGE          [true / false]  - Spawn villages?
GEN_WOODLAND_MANSION [true / false]  - Spawn woodland mansions?
GEODE_WEIGHT         [0 <= x <= 100] - Geode spawn weighting?
```

## Drops
```
PHANTOM_ELYTRA            [true / false] - Phantoms drop Elytra? (player kill - 1% with a 5% looting boost)
ENDER_DRAGON_HEAD         [true / false] - Ender Dragons drop Dragon Heads? (guaranteed)
DROWNED_GOLD              [true / false] - Drowned drop Gold? (player kill - 5% chance with a 5% looting boost)
HUSK_SAND                 [true / false] - Husks drop Sand? (50% chance)
RAVAGER_SCULK_SHRIEKER    [true / false] - Ravagers drop Active Sculk Shriekers? (player kill - 5% with a 5% looting boost)
TROPICAL_FISH_CORAL       [true / false] - Tropical Fish drop Coral? (70% chance)
BRUTE_ANCIENT_DEBRIS      [true / false] - Piglin Brutes drop Ancient Debris? (player kill - 5% with a 5% looting boost)
FISHING_COCOA_BEANS       [true / false] - Fishing in the Jungle give Cocoa Beans? (weight: 10)
CONDITIONAL_CREEPER_DISCS [true / false] - Creepers give conditional discs? (skeleton kill in nether: pigstep, in stronghold: otherworld, in ancient city: disc 5 fragment - same odds as other discs)
```