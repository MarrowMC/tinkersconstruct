# Tinkers' Construct Parity Manifest (`v3.12.1.231`)

- **Upstream:** `SlimeKnights/TinkersConstruct` tag `v3.12.1.231` (MC `1.20.1`, commit `a5a0324954f71b7620f766fadea0a0adf2984ae0`, MIT)
- **Target:** Standalone Marrow (`snap-0784086b` check/test/fuse, `snap-4eb2cc77` live E2E, `marrow 0.3.8`, Blood `0.0.22`) on unmodified vanilla Minecraft `26.4.1`
- **Mod ID / Repo / Namespace:** `tinkersconstruct` / `MarrowMC/tinkersconstruct` / `tconstruct`
- **Overall status:** `BLOCKED_ON_CORE` (untagged working slice; `v0.0.1` gated on 0 `blocked` rows)

## Upstream Counts vs Ported

| Surface | Upstream (`v3.12.1.231`) | Ported | Notes |
|---|---:|---:|---|
| Blocks (non-fluid) | 357 | 357 | Excludes 5 entity-only `*_frame` blockstates, 1 unregistered `nahuatl_fence_gate`, 2 removed 1.16 `blood_*` |
| Fluid `LiquidBlock`s | 70 | 70 | Paired `<id>_fluid` blocks via `MFLX.block_hash` (zero collision with `seared_stone`/`scorched_stone`/`sky_slime`/`ender_slime`) |
| Items | 668 | 668 | Excludes 9 removed 1.16 leftover models; 100% translated in `en_us.json` |
| Fluids | 72 | 72 | 70 placeable + 2 unplaceable (`powdered_snow`, `potion`); 71 buckets + `copper_can` |
| Creative tabs | 7 | 7 | `general`, `tools`, `tool_parts`, `smeltery`, `world`, `tables`, `fluids` |
| Materials | 104 (99 + 5 redirects) | 99 | Exact tier, color, stats, traits |
| Tool parts | 29 | 29 | Includes `repair_kit`, `fake_ingot`, 4 platings, `maille`, `shield_core`, `ribcage`, `shell`, `laces` |
| Modular tools & armor | 45 | 45 | Small, broad, ranged, ammo, staffs, ancient, travelers, plate, slimesuit, shields |
| Station layouts | 23 | 23 | Sorted by `sortIndex` |
| Modifiers & traits | 306 JSON + static (339) | 339 | Exact `mantle/colors.json`, `stat_boost`, `modifier_slot`, `set_stat` |
| Vanilla/crafting recipes | 367 | 363 | 4 skipped (third-party/unloaded); includes 11 `marrow:custom_crafting` |
| Tinkers' custom recipes | 2,694 raw | 2,099 compiled | Standalone-resolved (melting 524, mat_melt 33, alloy 21, fuel 3, entity_melt 35, cast_table 244, cast_basin 198, mat_cast 64, comp_cast 27, tool_cast 21, fill 14, molding 66, mat_item 300, mat_fluid 50, part_builder 24, item_part 104, mod 136, inc_mod 47, overslime 16, salvage 133, severing 39) |
| Block loot tables | 344 | 357 | Migrated to exact `26.4.1` `condition`/`modifier`/`match_block` schema |
| Display advancements | 41 | 41 | Migrated to `26.4.1`, zero orphan parents |
| Damage types | 32 | 32 | `data/tconstruct/damage_type/*.json` |
| Tags (item/block/fluid) | 476+ | 452 / 184 / 163 | `tconstruct:*`, `minecraft:*`, and `c:*` (remapped from `forge:*`) |
| Mob effects | 25 | 25 | 14 `TinkerEffects` + `carry` + 10 `TinkerModifiers` |
| Potions (`BuiltInRegistries.POTION`) | 11 | 0 | `blocked:GAP-TC-05` (`GAP-SW-04` landed `#758`) |
| Entities | 17 | 7 | 3 slimes (`ENT_MOB_RENDERER`) + 4 thrown (`ENT_BASE_THROWN_ITEM`); 10 blocked on `GAP-SW-01`, `GAP-MA-01`, `GAP-TC-06` |
| Particles | 7 | 7 | `sky_slime`, `ender_slime`, `terracube`, `fluid`, `hammer_attack`, `axe_attack`, `bonk` |
| Sound events / `.ogg` | 30 / 15 | 30 / 15 | All 15 upstream `.ogg` excluded; 15 original clean-room `CC0`/`MIT` `.ogg` |
| Keybinds | 2 | 2 | `helmet_interact` (`Z`), `leggings_interact` (`I`) |
| Locales | 20 | 20 | All 20 `lang/*.json`, BOM and `U+2014` cleaned |
| Guidebooks | 6 | 6 | 225 upstream `en_us` pages + live Materials/Alloys/Modifiers tabs |

## Subsystem Parity Rows

| ID | Subsystem | Status | Details / Blocking Gap |
|---|---|---|---|
| `TBL-01` | `crafting_station` + 3D items + adjacent chest + connected tabs | `done` | Persistent 3x3, `match_crafting_3x3`, adjacent Tinkers' chest side panel, BFS top tabs |
| `TBL-02` | `part_builder` (24 parts + sand/red-sand casts + leftovers) | `done` | Craftable-only check (metals must be cast), exact leftover, stats panel |
| `TBL-03` | `tinker_station`, `tinkers_anvil`, `scorched_anvil` | `done` | 23 layouts, 2-5 part build, repair, part swap (returns old part), modifiers, incremental, overslime, rename, stats panel |
| `TBL-04` | `modifier_worktable` | `done` | Extract (`modifier_crystal`), remove, toggle, sort with salvage slot refund |
| `TBL-05` | `tinkers_chest`, `part_chest`, `cast_chest` | `done` | 64 slots (limits 16/8/4), type filtering, scrollable GUI, `PortBus` |
| `TBL-06` | `marrow:retextured` tables/anvils + all 33+ custom crafting recipes | `blocked:GAP-MA-07` | 9 retextured + repair kit + overslime (11) wired; full 33+ (incl. `crafting_shaped_materials` + co-load) exceeds `MAX_CUSTOM_RECIPE_HASHES = 32` |
| `SML-01` | `seared_*` & `scorched_*` structural blocks, stairs, slabs, walls, fences, lamps, ladders | `done` | Exact `BlockBase`s, `#minecraft:climbable`, `grout`/`nether_grout` |
| `SML-02` | `seared_melter` + `seared_heater` | `blocked:GAP-MA-04` | Melter (3 slots, 2160 mB) & Heater (800 C) work with common vanilla/TC fuels; arbitrary modded `COOKING_FUEL` needs `item_fuel_info` |
| `SML-03` | `smeltery_controller` multiblock, alloying, ore rates, click-to-reorder | `done` | `1x1..14x14` x `64`, 1080 mB/block, 21 alloys, 12/9 metal & 8/4 gem, resize-safe |
| `SML-04` | `foundry_controller` multiblock, byproducts, no alloying | `done` | Corners required, `720*(dx+2)*(dy+1)*(dz+2)` mB, 9/9 + 3/9 byproduct |
| `SML-05` | `scorched_alloyer` | `done` | 4320 mB, draws from up to 4 adjacent tanks, fueled from below |
| `SML-06` | `seared_*`/`scorched_*` drain, duct, chute, tanks, gauges, lanterns, casting_tank, proxy_tank | `done` | Fluid-preserving break drops, filtered duct, `PortBus` item/fluid, comparators |
| `SML-07` | `seared_faucet`/`scorched_faucet` + `seared_channel`/`scorched_channel` | `done` | 10 mB/tick, animated 3D pouring stream, redstone pulse, channel splitter, cross-mod `PortBus` |
| `SML-08` | `seared_table`/`scorched_table` & `seared_basin`/`scorched_basin` + 87 casts + `copper_can` | `done` | 3D cast/item/cooling fluid, sand molding, material/composite/tool casting, bucket/can fill |
| `SML-09` | Entity melting (per-entity type lookup) & `fluid_cannon` projectile firing | `blocked:GAP-TC-06` | Entity melting deals `smeltery_heat` + produces fluid (per-type table ready; `EntityDetails` lacks `type_hash`, `GAP-TC-06`); `fluid_spit` projectile unblocked in `snap-0784086b` (`#758`) |
| `FLD-01` | 72 fluids (`TBL_FLUID` + `MFLX`) + 71 buckets + fog + contact burn/effects | `done` | Textured MIT `bucket_fill/*.png` over `minecraft:item/bucket`, dispenser & RMB placement |
| `FLD-02` | Upward-flowing `InvertedFluid` (`ichor`, `molten_cinderslime`) | `blocked:GAP-TC-04` | Registered with `density = -1600`, needs `MFLX_INVERTED_FLOW` + inverted `FluidRenderer` |
| `FLD-03` | `tconstruct:potion` NBT-bearing fluid & 11 `BuiltInRegistries.POTION` entries | `blocked:GAP-TC-05` | `marrow:custom_brewing` (`GAP-SW-04`) landed in `#758`; still needs `GAP-TC-05` `BuiltInRegistries.POTION` |
| `TOL-01` | Modular tool stats, `MCP1`, `26.4.1` `DataComponents`, broken-at-0-durability, `MITD` bar, tooltips | `done` | `damage_per_block: 0`, overslime shield, reinforced, unbreakable, colored tooltips |
| `TOL-02` | Dynamic layered tool/part/tank `ItemModel` (306+ modifiers, emissive, banner, fluid tank item, addon mats) | `blocked:GAP-TC-01` | Working slice renders all 29 parts + 45 tools via `minecraft:composite` + `minecraft:select` (8,528 `tpart` models, broken, 16 visual mods, 32x32 large); full unbounded modifiers/emissive/tank-item cuboid needs `marrow:layered_item` |
| `TOL-03` | Multi-layer 3D worn modular armor (`plate` plating x maille, `embellishment`, `slimeskull`) | `blocked:GAP-TC-02` | Working slice ships 31 `plate_<mat>.json` + `travelers` + `slime` + `piggy_backpack`; independent multi-layer textures + 3D skull need `EquipmentLayerRenderer` hook + `GAP-SW-10` |
| `TOL-04` | Ranged & throwing tools (`longbow`, `crossbow`, `war_pick`, `javelin`, `arrow`, `crystalshot`, `shuriken`, `throwing_axe`) | `blocked:GAP-SW-11` | `GAP-SW-01`/`02` landed in `snap-0784086b` (`#758`, queued for next pass); still needs `GAP-SW-11` (custom reticle) and `GAP-MA-01` (draw speed/velocity) |
| `TOL-05` | `fishing_rod` (`CombatFishingHook`) & `kama`/`scythe` shearing | `blocked:GAP-MA-01` | Needs `FishingRodItem` & `ShearsItem` bases |
| `TOL-06` | Dynamic per-block mining speed (`dwarven`, `momentum`, `hydraulic`, `stonebound`, `airborne`, AoE slowest) | `blocked:GAP-TC-07` | Needs `Player.getDestroySpeed` / `BlockBehaviour.getDestroyProgress` modifier |
| `TOL-07` | Combat/trait/attribute modifiers (`dagger` i-frames, sweep, `enderference`, `TinkerAttributes`, effect duration, `exchanging`) | `blocked:GAP-SW-08` | `autosmelt` uses `loot_stacks` + `loot_replace` (no dupe); `#724`/`#734`/`#744`/`#758` landed `roll_block_loot`, `item_set_default_components_snbt`, `.LivingDamaged`, `explode`, `MITX_FLAG_CAN_SWEEP`, `entity_set_invulnerable_time`, and base `TRAIT_*`. Still blocked on `GAP-SW-06` (`.ItemPickup`), `GAP-SW-08` (`.EntityTeleport`), `GAP-RFTB-03`, `GAP-RFTB-04`, `GAP-TC-08`, and remaining `TRAIT_STAT_*` (`BOUNCY`, `JUMP_COUNT`, `PROTECTION_CAP`, `CRITICAL_DAMAGE`, `USE_ITEM_SPEED`) |
| `TOL-08` | Component-bearing `CreativeModeTab` variants (parts x mats, showcase tools, `creative_slot`, `copper_can`, filled tanks, anvils) | `todo` | Unblocked in `snap-4eb2cc77` (`#753` `Ui.creative_tab_set_stacks`, `MAX_CREATIVE_TAB_STACKS = 1024`); queued for follow-up pass once `GAP-TC-01` lands (note `29` parts x ~`40` mats may exceed `1024` per tab) |
| `WLD-01` | `cobalt_ore`, 13 metal sets, 4 slimewood sets + signs, slime geodes, slime islands, sapling growth | `done` | Deterministic `on_chunk_gen` + `grow_slime_tree` |
| `WLD-02` | `sky_slime`, `ender_slime`, `terracube` + 3 spawn eggs | `blocked:GAP-TC-06` | Registered with `ENT_MOB_RENDERER` + `MSEG` spawn eggs; dynamic `Slime` size/splitting, biome spawn injection, and `EntityDetails.type_hash` needed |
| `WLD-03` | 9 mob heads + 9 wall heads (`TinkerHeadType`) | `blocked:GAP-SW-10` | Registered with 4-facing 8x8x8 models; needs `BLOCK_BASE_SKULL` / `SkullBlockRenderer` |
| `WLD-04` | `clear_glass`, 16 stained, `soul_glass`, `seared_glass`, `scorched_glass`, tinted glass | `blocked:GAP-TC-03` | Also `GAP-RFTB-02` (`skipRendering`, `getLightDampening = 15`); 16 colors pre-tinted cleanly |
| `WLD-05` | `sky_slime` / `ichor_slime` / `ender_slime` piston stickiness + `SlimeColorizer` positional tint + `FlowerPotBlock` | `blocked:GAP-TC-08` | Bounce works via `MBLX`; piston stickiness needs `PistonStructureResolver`; biome tint needs `GAP-MA-02`; 10 potted blocks need `FlowerPotBlock` |
| `GDG-01` | 6 slime cakes, foods, `punji`, `glow`, `gold_bars`, `obsidian_pane`, 11 platforms, 4 slime staffs, 4 thrown gadgets | `todo` | Cakes/foods/punji/glow/staffs/thrown work; `WorldWrite.explode` (`#744`) and `.ProjectileEvent` (`#758`) just landed in `snap-0784086b` (queued for `efln_ball`/`glow_ball` follow-up pass) |
| `GDG-02` | `piggy_backpack` (self-passenger sync), 6 `*_item_frame`, 4 `*_armor_stand` | `blocked:GAP-TC-06` | `piggy_backpack` mounts via `entity_mount`; needs `ClientboundSetPassengersPacket` to self + `ItemFrame`/`ArmorStand` entity bases |
| `BOK-01` | 6 guidebooks (native 2-page reader) + vanilla lectern support | `blocked:GAP-EXP-07` | In-hand reader done (225 pages + live Mats/Alloys/Mods); lectern placement needs `MITX_FLAG_LECTERN_BOOK` |
| `AUD-01` | 30 sound events, 15 clean-room synthesized `.ogg` replacements | `done` | Zero upstream `CC-BY-3.0` `.ogg` files copied |
| `CMD-01` | `/tconstruct` (`/tic`) Brigadier command, 2 keybinds, `OPEN_CONFIG` screen | `done` | Strict `perm_level` checks |
| `NET-01` | `TCS1` save/load + `MCP1` re-intern + server-authoritative `NetC2s` + `PortBus` | `done` | Fail-closed, rate-limited, reach-checked, zero ghost screens |