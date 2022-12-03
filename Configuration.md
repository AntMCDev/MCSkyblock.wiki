# Configuration

```
preset: "Classic"   - A classic skyblock experience, just a starting island and a tree with no generated structures (the bounding boxes still generate). All items are obtainable in this mode.
        "Hybrid"    - You start on a fairly large island, a tree and several different structures generate in the world. Some recipes are disabled compared to other modes, however all items are still obtainable making use of structures.
        "One Block" - Similar to the classic experience, except you start on a single block with no tree. Snow is the key to progressing in this mode. All items are obtainable.
        "Custom"    - Way the way you want! However, note that disabling certain configuration options may stop you from being able to get those items.

achievementsEnabled: [true / false] - Enable skyblock-specific achievements
```

## World Generation
```
IS_OVERWORLD_SKYBLOCK: [true / false] - Generate Overworld as a void?
IS_NETHER_SKYBLOCK:    [true / false] - Generate Nether as a void?
IS_END_SKYBLOCK:       [true / false] - Generate End as a void?
GENERATE_MAIN_ISLAND:  [true / false] - Generate player islands?
MAIN_ISLAND_CHEST:     [true / false] - Start with a bonus chest on the main island. Chest has a lava bucket, ice, sugar cane, a sea pickle, a glow berry and ten obsidian. based on the starting chest from dr trogs skyblock map(4.11.2).
MAIN_ISLAND_RADIUS:    [1 >= x >= 10] - Circle-based radius of player islands?
MAIN_ISLAND_DEPTH:     [1 >= x >= 5]  - Depth of player islands (radius tapers of at a rate of radius--)?
MAIN_ISLAND_DISTANCE:  [x >= 32]      - The distance at which player islands / biome islands spawn?
MAIN_ISLAND_TREE:      [true / false] - Generate a tree on player islands?
MAIN_ISLAND_COUNT:     [integer]      - Max player island count (collision may prevent this many from actually spawning)
MAIN_ISLAND_CHEST:     [true / false] - Should player islands generate with a chest?
GENERATE_SUB_ISLANDS:  [true / false] - Generate biome islands?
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

## Trading
```
WANDERING_TRADER_SPONGE           [true / false] - Wandering Traders give Sponges? (3 emeralds for 1, 8 uses - common)
WANDERING_TRADER_GLOW_LICHEN      [true / false] - Wandering Traders give Glow Lichen? (3 emeralds for 1, 8 uses - common)
WANDERING_TRADER_LAVA_BUCKET      [true / false] - Wandering Traders give Glow Berries?(3 emeralds for 1, 8 uses - common)
WANDERING_TRADER_GLOW_BERRIES     [true / false] - Wandering Traders give Two-Tall Flowers? - including tall grass and large fern (5 emeralds for 1, 1 use - rare)
WANDERING_TRADER_CHORUS_FLOWER    [true / false] - Wandering Traders give Lava Buckets? (5 emeralds for 1, 4 uses - rare)
WANDERING_TRADER_TWO_TALL_FLOWERS [true / false] - Wandering Traders give Chorus Flowers? (6 emeralds for 1, 6 uses - rare)
MASON_DEEPSLATE                   [true / false] - Masons give Cobbled Deepslate? (Lv3 - 1 emerald for 16, 16 uses)
MASON_TUFF                        [true / false] - Masons give Tuff? (Lv3 - 1 emerald for 16, 16 uses)
MASON_CALCITE                     [true / false] - Masons give Calcite? (Lv3 - 1 emerald for 16, 16 uses)
CLERIC_SHULKER_SHELL              [true / false] - Clerics give Shulker Shells? (Lv5 - 20 emeralds for 2, 3 uses)
CLERIC_ECHO_SHARD                 [true / false] - Clerics give Echo Shards? (Lv5 - 2 emeralds for 1, 3 uses)
CARTOGRAPHER_SNOUT_BANNER         [true / false] - Cartographers give Snout Banners? (Lv5 - 8 emeralds for 1, 12 uses)
PIGLIN_WEEPING_VINES              [true / false] - Piglins give Weeping Vines? (8-16, weight: 20)
PIGLIN_NYLIUM                     [true / false] - Piglins give Nylium? (4-8, weight: 20)
HOTV_CLERIC_BUDDING_AMETHYST      [true / false] - Clerics give Budding Amethyst with Hero of the Village buff?
HOTV_CLERIC_DIAMOND               [true / false] - Clerics give Diamonds with Hero of the Village buff?
```

## Spawning
```
STOP_BAT_SPAWNS           [true / false] - Stop bats from spawning?
SAPLINGS_DIE_ON_SAND      [true / false] - Saplings periodically die and turn into dead bushes on sand?
ENDERMITES_SPAWN_ENDSTONE [true / false] - Endermites behave like silverfish, but turn blocks into end stone?
SPAWN_PIGLIN_BRUTES       [true / false] - Piglin brutes spawn naturally within the bounds of a bastion?
```

## Crafting
```
CORAL_BLOCKS             [true / false] - Craft Coral Blocks with 4 Coral?
KELP                     [true / false] - Craft Kelp with 4 Sea Grass?
NETHERRACK               [true / false] - Craft Netherrack with 4 Weeping Vines?
SPORE_BLOSSOM            [true / false] - Craft Spore Blossom (moss block (M), flowering azalea (F) - [" M ","MFM", " M "])?
BUNDLE                   [true / false] - Craft Bundle (rabbit hide (R), string (S) - ["SRS","R R", "RRR"])?
HEART_OF_THE_SEA         [true / false] - Craft Heart of the Sea (sea lantern (L), dark prismarine (P), nether start (S) - ["LPL","PSP","LPL"])?
END_PORTAL_FRAME         [true / false] - Craft End Portal Frame (obsidian (O), nether star (N), end stone (E), sculk catalyst (S), ender eye (I) - ["ISI","ENE", "EOE"])?
RED_SAND                 [true / false] - Craft Red Sand (sand (S), red dye (R) - ["SSS","SRS", "SSS"])?
COBWEB                   [true / false] - Craft Cobweb (string (S), honeycomb block (H) - ["HSH","SHS", "HSH"])?
MYCELIUM                 [true / false] - Craft Mycelium (red mushroom (R), brown mushroom (B), dirt (D) - ["RBR","BDB", "RBR"])?
GRASS_BLOCK              [true / false] - Craft Grass Block (leaves (L), dirt (D) - ["LLL","LDL", "LLL"])?
ANCIENT_CITY_SWIFT_SNEAK [true / false] - Chance to enchant swift sneak in the ancient city?
CRAFTABLE_ORES           [true / false] - Are ore blocks craftable (ingot block surrounded by 8 stone/deepslate)?
```