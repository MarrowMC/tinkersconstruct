# Changelog

All notable changes to `MarrowMC/tinkersconstruct` are documented here.

## 2026-12-26 v0.0.2

### Highlights

- **Natural biome spawning for all three Tinkers' slimes:** Skyslime, Enderslime, and Terracube now join vanilla and modded biome spawn tables additively via `data/tconstruct/marrow_worldgen/biome_modifiers.json` (`marrow:add_spawns`), without overriding vanilla biome files (closing the `MarrowMC/marrow#914` follow-up after `MarrowMC/marrow#924`).

### World and Spawning

#### Improvements

- Added upstream `v3.12.1.231` `add_spawns` entries: Skyslime in `#minecraft:is_overworld` (weight `100`, group `2..4`), Enderslime in `#minecraft:is_end` (weight `10`, group `2..4`), and Terracube in `#minecraft:is_overworld` excluding `minecraft:mushroom_fields` and `minecraft:deep_dark` (weight `10`, group `2..4`).
- Matched upstream spawn placement rules: Skyslime and Enderslime use `SPAWN_PRED_ANY_LIGHT_MONSTER` plus `on_entity_spawn` surface filtering to `#tconstruct:slime_spawn/sky` and `#tconstruct:slime_spawn/ender` (so they spawn on slime grass and slime crystals instead of flooding plain grass, while spawners, spawn eggs, and commands still work anywhere), and Terracube uses `SPAWN_PRED_MONSTER` (darkness and non-Peaceful checks).
- Added `/tconstruct spawns` to report active Tinkers' slime spawn weights and group counts at the caller's position.

## 2026-12-26 v0.0.1

### Highlights

- **Full Tinkers' Construct 3.12.1.231 port for Minecraft 26.4.1:** Forge modular tools, weapons, and armor on standalone Marrow with 427 blocks, 668 items across 20 locales, 72 fluids, 99 materials, 29 parts, 45 modular tools and armor pieces, 339 modifiers, 23 entities, 25 mob effects, 11 potions, 431 datapack recipes, 2,099 compiled Tinkers' recipes, 357 loot tables, 41 advancements, and 30 sound events (with 15 original clean-room synthesized Ogg Vorbis files).
- **Dynamic layered tools, 3D worn armor, and dual durability bars:** Every part and tool composites its exact materials, modifier overlays, broken state, emissive glow, and 32x32 in-hand broad-tool sprites at runtime. Worn Plate, Travelers, and Slimesuit armor render independent plating, maille, dye, and elytra wing layers in 3D, and damaged tools with overslime show stacked durability and overslime bars.
- **All three smelting tiers, 3D fluid tanks, and upward-flowing fluids:** Build the Seared Melter and Heater, Smeltery, Scorched Alloyer, and Foundry with animated 3D faucet pouring, stacked multi-fluid tanks, click-to-reorder, alloying, byproducts, per-entity melting, and cross-mod `PortBus` I/O. Carried tanks and gauges display live 3D fluid levels, and Ichor and Molten Cinderslime flow upward and spread across ceilings.
- **Connected glass, slime mobs, gadgets, and lectern guidebooks:** Place 47 seamless connected-texture glass blocks and panes (including light-blocking Clear Tinted Glass), 9 mob heads, 10 potted slime plants, piston-sticky slime blocks, 3 slime mobs, 4 custom armor stands, 6 fancy item frames, and all 6 Tinkers' guidebooks (225 pages plus live Materials, Alloys, and Modifiers tabs) directly on vanilla lecterns.

### Tools, Armor, and Combat

#### Improvements

- Added 29 tool parts and 45 modular tools, weapons, ranged weapons, staffs, shields, and armor pieces with broken-at-0-durability protection, 3x3 and vein AoE mining, and custom ranged draw reticles.
- Added dynamic mining speed modifiers, sweep attacks, dagger invulnerability-frame scaling, teleport blocking on Enderference, 7 status-effect immunities (including Mithridatism), and trait scalars for bounce, extra jumps, protection cap, critical damage, knockback, use-item speed, and effect duration.
- Added component-bearing creative tab variants for showcase tools, creative slot items, part-by-material combinations, filled tanks, and copper cans, interned across ticks to keep world join smooth.
- Lifted dark material, modifier, and harvest-tier text colors for clear readability on dark tooltip and Tinker Station stats panels.

### Smeltery, Fluids, and Crafting

#### Improvements

- Added connected top-tab switching across Crafting Station, Part Builder, Tinker Station, Tinkers' Anvil, Scorched Anvil, Modifier Worktable, and Tinkers'/Part/Cast Chests, plus retextured wood and metal variants.
- Added 20 custom crafting recipes (retextured tables and anvils, repair kits, overslime, armor dyeing, and material variants) and 57 Minecraft 26.4.1 brewing recipes for all 11 Tinkers' potions (normal, splash, lingering, and tipped arrows).
- Added support for arbitrary vanilla and modded cooking fuels in the Seared Heater, per-entity-type Smeltery melting, and Fluid Cannon projectile firing.
- Added 320 common `c:*` tags and `PortBus` item and fluid interoperability.

### World, Gadgets, and Guidebooks

#### Improvements

- Added deterministic world generation for Nether Cobalt Ore, 4 slime geode types, and Overworld/Nether/End slime islands, plus bonemealable slime saplings.
- Added Skyslime, Enderslime, and Terracube mobs with spawn eggs and spawn placements, 4 custom armor stands (Bamboo, Bone, Necrotic Bone, Clear), 6 fancy item frames, Glow Balls, EFLN Balls, shurikens, and Piggy Backpack mounting.
- Added 9 floor and wall mob heads, 10 potted slime plants insertable into vanilla flower pots, and distinct piston stickiness for Skyslime, Ichor Slime, and Enderslime blocks.
- Cleaned up 116 guidebook headings to remove raw namespace prefixes and enabled placing and reading all 6 guidebooks on vanilla lecterns.

### Persistence and Safety

#### Bug fixes

- Hardened inventory, station, and block-break mutations with slot-write rollback, persisted retryable pending drops, and lossless component-patch caching and re-interning across world save and reload (verified with `marrow fuzz` at 0.05 and 0.25 fault rates, 0 violations and 0 traps).
- Ordered armor stand and item frame placement after stateful Tinkers' block interaction so right-clicking a station or controller while holding a frame opens its screen instead of consuming the frame.
- Included Minecraft 26.4.1 `Pos` and `block_pos` tags when placing fancy item frames so block-attached entity loading stays error-free.
