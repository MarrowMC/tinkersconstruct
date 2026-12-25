# Tinkers' Construct (Unofficial Marrow Port)

![Tinkers' Construct on standalone Marrow](docs/cover.webp)

An **unofficial, clean-room Marrow port** of [Tinkers' Construct](https://github.com/SlimeKnights/TinkersConstruct) (`v3.12.1.231`, commit `a5a0324954f71b7620f766fadea0a0adf2984ae0`, MIT) written in Blood for standalone Marrow on unmodified vanilla Minecraft `26.4.1`.

> **Disclaimer:** This project is not made by, endorsed by, or affiliated with SlimeKnights, Mojang, or Microsoft. It is an independent, unofficial port targeting standalone Marrow (`v0.0.2` pre-release). See `PARITY.md` for the full subsystem checklist and `26.4.1` host notes.

## Features

- **Full content registration (`tconstruct` namespace):** 427 blocks (357 non-fluid + 70 paired `*_fluid` `LiquidBlock`s), 668 items (100% translated across 20 locales), 72 fluids (70 placeable + 2 unplaceable) with 71 buckets and `copper_can`, 23 entities (3 naturally spawning slime mobs with spawn eggs, 4 thrown gadgets, 6 ranged/fluid projectiles, 4 custom armor stands, 6 fancy item frames), 25 mob effects, 11 `BuiltInRegistries.POTION` entries (normal, splash, lingering, tipped arrows), 30 sound events, 7 particles, 2 keybinds (`Z` helmet, `I` leggings), and 7 creative tabs populated with component-bearing tool, part-by-material, filled tank, and copper can variants.
- **Tables and stations (with connected top-tab switching):** `crafting_station` (persistent 3x3 grid, 3D items on top, adjacent chest side panel, full vanilla/modded `match_crafting`), `part_builder` (24 tool-part patterns, sand/red-sand cast cutting, exact leftovers, material stats panel), `tinker_station`, `tinkers_anvil`, `scorched_anvil` (23-layout selector, 2-5 part assembly, repair, part swapping with old-part return, modifiers, incremental modifiers, overslime, rename, contrast-lifted colored stats panel), `modifier_worktable` (extract to `modifier_crystal`, remove, toggle, sort with slot refund), `tinkers_chest` (64x16), `part_chest` (64x8), and `cast_chest` (64x4), plus `marrow:retextured` wood/metal variants.
- **All 3 smelting tiers and 3D molten fluids:** `seared_melter` + `seared_heater` (accepts arbitrary vanilla and modded `26.4.1` cooking fuels), dynamic rectangular multiblock `smeltery_controller` (up to `14x14` interior, `64` tall, stacked multi-fluid tank, click-to-move-fluid-to-bottom, `Blocks / Ingots / Nuggets / mB` tooltips, 21 alloy recipes, per-entity-type melting, configurable ore rates), `scorched_alloyer`, and `foundry_controller` (corners required, byproducts enabled, no alloying). Includes `seared_*` and `scorched_*` drains, filtered ducts, chutes, faucets (animated 3D pouring molten stream, redstone pulse, cross-mod `PortBus`), channels, casting tables and basins (3D cast/item/cooling fluid, sand-cast molding, material/composite/tool casting, bucket/can filling), `fluid_cannon`, 16 tanks/gauges/lanterns with live 3D `marrow:fluid_tank` item fill levels, upward-flowing inverted fluids (`ichor`, `molten_cinderslime`), and all gold/sand/red-sand casts.
- **Modular tools, armor, and modifiers:** 99 materials (+ 5 upstream redirects), 29 tool parts, 45 modular tools/weapons/armor/shields/staffs, and 339 modifiers/traits compiled from upstream data. Dynamic `marrow:layered_item` models (multi-material parts, modifier overlays, emissive luminosity, broken state, 16x16 GUI vs 32x32 large in-hand broad tools), multi-layer 3D worn `marrow:armor_layers` (independent plating, maille, dye, and elytra wings), broken-at-0-durability (never destroyed), dual stacked `MITD` v2 durability and overslime bars, custom ranged draw reticle, dynamic mining speed, trait scalars (`bouncy`, `jump_count`, `protection_cap`, `critical_damage`, `use_item_speed`, effect duration), effect immunities (including `mithridatism`), and 3x3/vein AoE mining with 3D outline.
- **World, connected glass, gadgets, and 6 guidebooks:** `cobalt_ore`, 13 metal sets, 4 slimewood sets (`greenheart`, `skyroot`, `bloodshroom`, `enderbark`) with signs, 47 seamless `marrow:connected` glass blocks and panes (`clear_glass`, 16 stained colors, `soul_glass`, `seared_glass`, `scorched_glass`, and light-blocking `clear_tinted_glass`), piston-sticky `sky_slime`/`ichor_slime`/`ender_slime`, 9 mob heads + 9 wall heads (`BLOCK_BASE_SKULL`), 10 potted slime plants (insertable into vanilla flower pots), slime geodes and slime islands worldgen, bonemealable slime saplings, 6 slime cakes, `glow_ball`, `efln_ball`, `piggy_backpack`, and a native 2-page parchment reader for all 6 Tinkers' books (225 pages plus live Materials, Alloys, and Modifiers tabs, placeable on vanilla lecterns).
- **Automation, recipes, and commands:** Dynamic `PortBus` item and fluid I/O (hoppers, comparators, cross-mod fluid drawers), 431 `26.4.1` datapack recipes (including 20 `marrow:custom_crafting` and 57 `minecraft:brewing`), 2,099 compiled Tinkers' recipes, 357 loot tables, 41 advancements, 32 damage types, 320 `c:*` tags, config screen (`OPEN_CONFIG`), and `/tconstruct` (alias `/tic`).

## Commands

- `/tconstruct help` - list subcommands
- `/tconstruct config` - open the in-game config screen
- `/tconstruct stats` - inspect held modular tool stats
- `/tconstruct smeltery` - report tracked nodes and formed multiblocks
- `/tconstruct spawns` - inspect active Tinkers' slime spawn entries in the current biome
- `/tconstruct give <tool|part|tank> [mat0,mat1,...|fluid,mB]` (op level 2)
- `/tconstruct modifiers <list|add|remove>` (add/remove op level 2)
- `/tconstruct materials <list|set <index> <material>>` (set op level 2)
- `/tconstruct slots <list|add <type> <count>>` (add op level 2)
- `/tconstruct durability <repair|damage <n>|set <n>>` (op level 2)
- `/tconstruct reload` (op level 2)

## License and Audio Provenance

Licensed under the MIT License (`LICENSE`, upstream `LICENSE-UPSTREAM`).
All 15 upstream `.ogg` sound files covered by the `CC-BY-3.0`/CC0 blanket notice in upstream `sounds/_credits.txt` were **excluded and never copied**; every one was replaced with an original, clean-room procedurally synthesized `CC0-1.0`/`MIT` Ogg Vorbis file. See `THIRD_PARTY_NOTICES.md` for the full audit, quarantined Java headers, and credits.
