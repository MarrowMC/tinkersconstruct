# Tinkers' Construct Parity Manifest (`v3.12.1.231`)

- **Upstream:** `SlimeKnights/TinkersConstruct` tag `v3.12.1.231` (MC `1.20.1`, commit `a5a0324954f71b7620f766fadea0a0adf2984ae0`, MIT)
- **Target:** Standalone Marrow (`marrow 0.3.9`, `snap-30d8d08f`, `SDK_SCHEMA_HASH = 0xACCAB7379BCAAB85`, Blood `0.0.22`) on unmodified vanilla Minecraft `26.4.1`
- **Mod ID / Repo / Namespace:** `tinkersconstruct` / `MarrowMC/tinkersconstruct` / `tconstruct`
- **Overall status:** `SHIPPED` (`v0.0.1` pre-release; `37/37` subsystem rows `done`, `0` `blocked`, `0` `todo`)

## Upstream Counts vs Ported

| Surface | Upstream (`v3.12.1.231`) | Ported | Notes |
|---|---:|---:|---|
| Blocks (non-fluid) | 357 | 357 | Excludes 5 entity-only `*_frame` blockstates, 1 unregistered `nahuatl_fence_gate`, 2 removed 1.16 `blood_*` |
| Fluid `LiquidBlock`s | 70 | 70 | Paired `<id>_fluid` blocks via `MFLX.block_hash` (zero collision with `seared_stone`/`scorched_stone`/`sky_slime`/`ender_slime`); `ichor` and `molten_cinderslime` use `MFLX_INVERTED_FLOW` |
| Items | 668 | 668 | Excludes 9 removed 1.16 leftover models; 100% translated in `en_us.json` |
| Fluids | 72 | 72 | 70 placeable + 2 unplaceable (`powdered_snow`, `potion`); 71 buckets + `copper_can` |
| Creative tabs | 7 | 7 | `general`, `tools`, `tool_parts`, `smeltery`, `world`, `tables`, `fluids` (with tick-sliced component-bearing variants) |
| Materials | 104 (99 + 5 redirects) | 99 | Exact tier, color, stats, traits, and luminosity |
| Tool parts | 29 | 29 | All 29 rendered dynamically via `marrow:layered_item` (incl. `repair_kit`, `fake_ingot`, 4 platings, `maille`, `shield_core`, `ribcage`, `shell`, `laces`) |
| Modular tools & armor | 45 | 45 | All 45 rendered via `marrow:layered_item` (16x16 GUI + 32x32 large in-hand) and `marrow:armor_layers` (3D worn) |
| Station layouts | 23 | 23 | Sorted by `sortIndex` |
| Modifiers & traits | 306 JSON + static (339) | 339 | Exact `mantle/colors.json` (contrast-lifted on dark UI panels), `stat_boost`, `modifier_slot`, `set_stat`, dynamic overlays |
| Vanilla/crafting/brewing recipes | 367 + brewing | 431 | 354 vanilla crafting/smelting/stonecutting + 20 `marrow:custom_crafting` + 57 `26.4.1` `minecraft:brewing` (4 third-party/unloaded skipped) |
| Tinkers' custom recipes | 2,694 raw | 2,099 compiled | Standalone-resolved (melting 524, mat_melt 33, alloy 21, fuel 3, entity_melt 35, cast_table 244, cast_basin 198, mat_cast 64, comp_cast 27, tool_cast 21, fill 14, molding 66, mat_item 300, mat_fluid 50, part_builder 24, item_part 104, mod 136, inc_mod 47, overslime 16, salvage 133, severing 39) |
| Block loot tables | 344 | 357 | Migrated to exact `26.4.1` `condition`/`modifier`/`match_block` schema |
| Display advancements | 41 | 41 | Migrated to `26.4.1`, zero orphan parents |
| Damage types | 32 | 32 | `data/tconstruct/damage_type/*.json` |
| Tags (item/block/fluid) | 476+ | 1,271 fused | `tconstruct:*`, `minecraft:*`, and `320` `c:*` tags (remapped from `forge:*`, `include_c_tags: true`) |
| Mob effects | 25 | 25 | 14 `TinkerEffects` + `carry` + 10 `TinkerModifiers` (incl. `EFF_FLAG_PREVENT_TELEPORT` on `enderference`) |
| Potions (`BuiltInRegistries.POTION`) | 11 | 11 | Registered via `MPOT` (`tconstruct.{experienced,ricochet,levitation,enderference}` variants) + 57 `minecraft:brewing` recipes |
| Entities | 17 (variant-split to 23) | 23 | 3 `ENT_BASE_SLIME` + 4 thrown gadgets + 6 ranged/fluid projectiles + 4 `ENT_BASE_ARMOR_STAND` + 6 `ENT_BASE_ITEM_FRAME` |
| Particles | 7 | 7 | `sky_slime`, `ender_slime`, `terracube`, `fluid`, `hammer_attack`, `axe_attack`, `bonk` |
| Sound events / `.ogg` | 30 / 15 | 30 / 15 | All 15 upstream `.ogg` excluded; 15 original clean-room `CC0`/`MIT` `.ogg` (`0/15` SHA-256 matches) |
| Keybinds | 2 | 2 | `helmet_interact` (`Z`), `leggings_interact` (`I`) |
| Locales | 20 | 20 | All 20 `lang/*.json`, BOM and `U+2014` cleaned |
| Guidebooks | 6 | 6 | 225 upstream `en_us` pages (clean title-cased headings) + live Materials/Alloys/Modifiers tabs + vanilla lectern support |

## Subsystem Parity Rows

| ID | Subsystem | Status | Details |
|---|---|---|---|
| `TBL-01` | `crafting_station` + 3D items + adjacent chest + connected tabs | `done` | Persistent 3x3, `match_crafting_3x3`, adjacent Tinkers' chest side panel, BFS top tabs |
| `TBL-02` | `part_builder` (24 parts + sand/red-sand casts + leftovers) | `done` | Craftable-only check (metals must be cast), exact leftover, stats panel |
| `TBL-03` | `tinker_station`, `tinkers_anvil`, `scorched_anvil` | `done` | 23 layouts, 2-5 part build, repair, part swap (returns old part), modifiers, incremental, overslime, rename, contrast-lifted stats panel |
| `TBL-04` | `modifier_worktable` | `done` | Extract (`modifier_crystal`), remove, toggle, sort with salvage slot refund |
| `TBL-05` | `tinkers_chest`, `part_chest`, `cast_chest` | `done` | 64 slots (limits 16/8/4), type filtering, scrollable GUI, `PortBus` |
| `TBL-06` | `marrow:retextured` tables/anvils + custom crafting recipes | `done` | 20 `marrow:custom_crafting` recipes (9 retextured tables/anvils, repair kit, overslime, armor dyeing, tasty, clear/modifier/material variants; well under `MAX_CUSTOM_RECIPE_HASHES = 255`) |
| `SML-01` | `seared_*` & `scorched_*` structural blocks, stairs, slabs, walls, fences, lamps, ladders | `done` | Exact `BlockBase`s, `#minecraft:climbable`, `grout`/`nether_grout` |
| `SML-02` | `seared_melter` + `seared_heater` | `done` | Melter (3 slots, 2160 mB) & Heater (800 C) powered by arbitrary vanilla and modded `26.4.1` `COOKING_FUEL` via `item_fuel_info` |
| `SML-03` | `smeltery_controller` multiblock, alloying, ore rates, click-to-reorder | `done` | `1x1..14x14` x `64`, 1080 mB/block, 21 alloys, 12/9 metal & 8/4 gem, resize-safe |
| `SML-04` | `foundry_controller` multiblock, byproducts, no alloying | `done` | Corners required, `720*(dx+2)*(dy+1)*(dz+2)` mB, 9/9 + 3/9 byproduct |
| `SML-05` | `scorched_alloyer` | `done` | 4320 mB, draws from up to 4 adjacent tanks, fueled from below |
| `SML-06` | `seared_*`/`scorched_*` drain, duct, chute, tanks, gauges, lanterns, casting_tank, proxy_tank | `done` | Fluid-preserving break drops, 16 `marrow:fluid_tank` 3D fluid-level item models, filtered duct, `PortBus` item/fluid, comparators |
| `SML-07` | `seared_faucet`/`scorched_faucet` + `seared_channel`/`scorched_channel` | `done` | 10 mB/tick, animated 3D pouring stream, redstone pulse, scoped `tconstruct:channel/{north,south,east,west}` splitter, cross-mod `PortBus` |
| `SML-08` | `seared_table`/`scorched_table` & `seared_basin`/`scorched_basin` + 87 casts + `copper_can` | `done` | 3D cast/item/cooling fluid, sand molding, material/composite/tool casting, bucket/can fill |
| `SML-09` | Entity melting (per-entity type lookup) & `fluid_cannon` projectile firing | `done` | Per-entity `EntityDetails.type_hash` lookup across 35 entity-melting recipes (`smeltery_heat` damage); `fluid_cannon` fires `tconstruct:fluid_spit` |
| `FLD-01` | 72 fluids (`TBL_FLUID` + `MFLX`) + 71 buckets + fog + contact burn/effects | `done` | Textured MIT `bucket_fill/*.png` over `minecraft:item/bucket`, dispenser & RMB placement |
| `FLD-02` | Upward-flowing `InvertedFluid` (`ichor`, `molten_cinderslime`) | `done` | `density = -1600` with `MFLX_INVERTED_FLOW` and inverted flowing textures; rises to and spreads along ceilings |
| `FLD-03` | `tconstruct:potion` fluid & 11 `BuiltInRegistries.POTION` entries | `done` | 11 `MPOT` potions (normal, splash, lingering, tipped arrows; localized across 20 locales) + 57 `26.4.1` `minecraft:brewing` recipes |
| `TOL-01` | Modular tool stats, `MCP1`, `26.4.1` `DataComponents`, broken-at-0-durability, `MITD` v2 dual bars, tooltips | `done` | `damage_per_block: 0`, stacked primary durability + secondary overslime bar (`BAR_FLAG_SECONDARY_ROW`), reinforced, unbreakable, contrast-lifted tooltips |
| `TOL-02` | Dynamic layered tool/part/tank `ItemModel` (modifiers, emissive, 32x32 large, fluid tank item) | `done` | `marrow:layered_item` (`marrow:item_layers` + `marrow:item_layers_large`) backed by `data_models.blood` with full modifier overlays, broken state, and emissive luminosity; 16 `marrow:fluid_tank` items |
| `TOL-03` | Multi-layer 3D worn modular armor (`plate` plating x maille, `travelers`, `slime`, `wings`, `slimeskull`) | `done` | `marrow:armor_layers` with independent per-material plating, maille, dye, emissive, and elytra wing layers (incl. `plate_maille_wings_*`, `travelers_cuirass_wings_*`, `slime_wings_*`) |
| `TOL-04` | Ranged & throwing tools (`longbow`, `crossbow`, `war_pick`, `javelin`, `arrow`, `crystalshot`, `shuriken`, `throwing_axe`) | `done` | `MIT2` v2 ranged bases, `arrow`/`crystalshot`/`thrown_shuriken`/`thrown_tool` projectiles, `.ProjectileEvent`, and custom draw reticle (`render_tc_draw_reticle`) |
| `TOL-05` | `fishing_rod` & `kama`/`scythe` shearing | `done` | Wired via `MIT2` v2 `FishingRodItem` / `ShearsItem` bases and harvest/interaction hooks |
| `TOL-06` | Dynamic per-block mining speed (`dwarven`, `momentum`, `hydraulic`, `stonebound`, `airborne`, AoE slowest) | `done` | Dynamic `TRAIT_STAT_BREAK_SPEED_MULT`, `TRAIT_NO_AIR_MINE_PENALTY`, and `MITX_FLAG_NO_BREAK_RESET` |
| `TOL-07` | Combat/trait/attribute modifiers (`dagger` i-frames, sweep, `enderference`, `TinkerAttributes`, effect immunities) | `done` | `MITX_FLAG_CAN_SWEEP`, `entity_set_invulnerable_time`, `EFF_FLAG_PREVENT_TELEPORT`, `.LivingDamaged`, `.EffectApply` (all 7 immunities incl. `mithridatism`), `TRAIT_STAT_*` (`USE_ITEM_SPEED_MULT`, `BOUNCY`, `JUMP_COUNT`, `PROTECTION_CAP`, `CRITICAL_DAMAGE_MULT`, `KNOCKBACK_MULT`, `GOOD/BAD_EFFECT_DURATION_MULT`), dupe-free `autosmelt` |
| `TOL-08` | Component-bearing `CreativeModeTab` variants (parts x mats, showcase tools, `creative_slot`, `copper_can`, filled tanks) | `done` | Tick-sliced `Ui.creative_tab_set_stacks` (stays within the 256 KiB `MCD1` delta ring; `MAX_CREATIVE_TAB_STACKS = 2048`) |
| `WLD-01` | `cobalt_ore`, 13 metal sets, 4 slimewood sets + signs, slime geodes, slime islands, sapling growth | `done` | Deterministic `on_chunk_gen` + `grow_slime_tree` |
| `WLD-02` | `sky_slime`, `ender_slime`, `terracube` + 3 spawn eggs | `done` | `ENT_BASE_SLIME` (`MENX`) with dynamic size/splitting, custom particles, `MSEG` spawn eggs, and `MSPN` spawn placements (note: `26.4.1` removed `Biome.getMobSettings()`; vanilla-biome ambient spawn-list injection is tracked in `MarrowMC/marrow#914`) |
| `WLD-03` | 9 mob heads + 9 wall heads (`TinkerHeadType`) | `done` | `BLOCK_BASE_SKULL` (`MSKL`) with 16-rotation floor heads, wall heads, and `minecraft:special` `minecraft:head` item models |
| `WLD-04` | `clear_glass`, 16 stained, `soul_glass`, `seared_glass`, `scorched_glass`, `clear_tinted_glass` | `done` | 47 `marrow:connected` CTM descriptors (25 glass blocks + 22 panes), 240 pre-tinted stained CTM PNGs, `MBLX_SKIP_SAME_NEIGHBOR`, and `MBX2_LIGHT_DAMPEN_FULL` on `clear_tinted_glass` |
| `WLD-05` | `sky_slime` / `ichor_slime` / `ender_slime` piston stickiness + slime foliage tint + `FlowerPotBlock` | `done` | `MBX2` `STICKY_ALL` (`sky_slime`), `STICKY_NOT_SELF` (`ichor_slime`), `STICKY_SELF_ONLY` (`ender_slime`); 70 pre-tinted slime foliage PNGs; 10 `BLOCK_BASE_FLOWER_POT` blocks with live vanilla pot insertion |
| `GDG-01` | 6 slime cakes, foods, `punji`, `glow`, `gold_bars`, `obsidian_pane`, 11 platforms, 4 slime staffs, 4 thrown gadgets | `done` | `.ProjectileEvent` wired for `glow_ball` (places `tconstruct:glow`), `efln_ball` (`WorldWrite.explode`), `flint_shuriken`, `quartz_shuriken` |
| `GDG-02` | `piggy_backpack` (self-passenger sync), 6 `*_item_frame`, 4 `*_armor_stand` | `done` | `entity_mount` with self-passenger sync; 4 `ENT_BASE_ARMOR_STAND` and 6 `ENT_BASE_ITEM_FRAME` (`MENX` flags + `26.4.1` `block_pos` placement NBT) |
| `BOK-01` | 6 guidebooks (native 2-page reader) + vanilla lectern support | `done` | `MITX_FLAG_LECTERN_BOOK` placement and right-click reading on vanilla `minecraft:lectern`; 225 pages + live Mats/Alloys/Mods tabs |
| `AUD-01` | 30 sound events, 15 clean-room synthesized `.ogg` replacements | `done` | Zero upstream `CC-BY-3.0` `.ogg` files copied; verified via silent OpenAL Soft `wave` capture |
| `CMD-01` | `/tconstruct` (`/tic`) Brigadier command, 2 keybinds, `OPEN_CONFIG` screen | `done` | Strict `perm_level` checks; `/tconstruct give` also supports filled tanks/gauges |
| `NET-01` | `TCS1` save/load + `MCP1` re-intern + server-authoritative `NetC2s` + `PortBus` | `done` | Fail-closed, rate-limited, reach-checked, atomic drop/slot rollback with persisted `pending_drops`, lossless `MCP1` cache + `component_intern` fallback, verified by `marrow fuzz` |

## Known 26.4.1 Host Notes

- **Vanilla-biome ambient slime spawns:** Minecraft `26.4.1` removed `Biome.getMobSettings()`. `sky_slime`, `ender_slime`, and `terracube` register `MSPN` `SpawnPlacements`, `MSEG` spawn eggs, and full `ENT_BASE_SLIME` behavior; injecting entries directly into vanilla biome ambient spawn tables is tracked in `MarrowMC/marrow#914`.
- **Terracube cube model:** `terracube` uses `ENT_BASE_SLIME`'s 8x8x8 outer clay shell (with upstream's `LavaSlimeModel` eye pixels mapped onto the front face) over its water core rather than a segmented `LavaSlimeModel` accordion jump.
- **Fancy item frame borders:** All 6 `*_item_frame` entities enforce their `MENX` behavior flags (`HIDE_WHEN_OCCUPIED`, `FULL_BRIGHT`, `ROTATIONS_16`, `REVERSE_ROTATION`, `EXPLOSION_IMMUNE`, `SHOW_NAME_ALWAYS`) on top of the vanilla item-frame border renderer.
