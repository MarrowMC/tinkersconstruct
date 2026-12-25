# Tinkers' Construct (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Tinkers' Construct](https://github.com/SlimeKnights/TinkersConstruct) (`v3.12.1.231`, commit `a5a0324954f71b7620f766fadea0a0adf2984ae0`, MIT) written in Blood for standalone Marrow on unmodified vanilla Minecraft `26.4.1`.

> **Disclaimer:** This project is not made by, endorsed by, or affiliated with SlimeKnights, Mojang, or Microsoft. It is currently an **untagged in-progress port (`BLOCKED_ON_CORE`)** pending a small set of additive Marrow core primitives documented in `PARITY.md`.

## What Works Now

- **Full content registration (`tconstruct` namespace):** 427 blocks (357 non-fluid + 70 paired `*_fluid` `LiquidBlock`s), 668 items (100% translated across 20 locales), 72 fluids (70 placeable + 2 unplaceable) with 71 buckets and `copper_can`, 7 entities (3 slime mobs with spawn eggs + 4 thrown gadgets), 25 mob effects, 30 sound events, 7 particles, 2 keybinds (`Z` helmet, `I` leggings), and 7 creative tabs.
- **Tables and stations (with connected top-tab switching):** `crafting_station` (persistent 3x3 grid, 3D items on top, adjacent chest side panel, full vanilla/modded `match_crafting`), `part_builder` (24 tool-part patterns, sand/red-sand cast cutting, exact leftovers, material stats panel), `tinker_station`, `tinkers_anvil`, `scorched_anvil` (23-layout selector, 2-5 part assembly, repair, part swapping with old-part return, modifiers, incremental modifiers, overslime, rename, colored stats panel), `modifier_worktable` (extract to `modifier_crystal`, remove, toggle, sort with slot refund), `tinkers_chest` (64x16), `part_chest` (64x8), and `cast_chest` (64x4), plus `marrow:retextured` wood/metal variants.
- **All 3 smelting tiers and 3D molten fluids:** `seared_melter` + `seared_heater`, dynamic rectangular multiblock `smeltery_controller` (up to `14x14` interior, `64` tall, stacked multi-fluid tank, click-to-move-fluid-to-bottom, `Blocks / Ingots / Nuggets / mB` tooltips, 21 alloy recipes, entity melting, configurable ore rates), `scorched_alloyer`, and `foundry_controller` (corners required, byproducts enabled, no alloying), plus `seared_*` and `scorched_*` drains, filtered ducts, chutes, faucets (animated 3D pouring molten stream + redstone pulse + cross-mod `PortBus`), channels, casting tables and basins (3D cast/item/cooling fluid, sand-cast molding, material/composite/tool casting, bucket/can filling), tanks, gauges, lanterns, casting tank, proxy tank, and all gold/sand/red-sand casts.
- **Modular tools, armor, and modifiers:** 99 materials (+ 5 upstream redirects), 29 tool parts, 45 modular tools/weapons/armor/shields/staffs, and 339 modifiers/traits compiled from upstream data. Multi-part layered `26.4.1` `minecraft:composite` + `minecraft:select` item models (including broken state, 16 visual modifier overlays, and 16x16 GUI vs 32x32 large in-hand broad tools), per-material `plate_<mat>` 3D worn equipment, broken-at-0-durability (never destroyed, `MITD` durability/overslime bar), and 3x3/vein AoE mining with 3D outline.
- **World, slime, gadgets, and 6 guidebooks:** `cobalt_ore`, 13 metal sets, 4 slimewood sets (`greenheart`, `skyroot`, `bloodshroom`, `enderbark`) with full `BlockBase` blocks and signs, pre-tinted slime grass/leaves/ferns/vines and 16 clear stained glass colors, slime geodes and slime islands worldgen, bonemealable slime saplings, 6 slime cakes, `piggy_backpack`, and a native 2-page parchment reader for all 6 Tinkers' books (225 upstream `en_us` pages plus live Materials, Alloys, and Modifiers tabs).
- **Automation and commands:** Dynamic `PortBus` item and fluid I/O (hoppers, comparators, cross-mod fluid drawers), 363 migrated `26.4.1` vanilla recipes, 2,099 compiled Tinkers' recipes, 357 loot tables, 41 advancements, 32 damage types, config screen (`OPEN_CONFIG`), and `/tconstruct` (alias `/tic`).

## Commands

- `/tconstruct help` - list subcommands
- `/tconstruct config` - open the in-game config screen
- `/tconstruct stats` - inspect held modular tool stats
- `/tconstruct smeltery` - report tracked nodes and formed multiblocks
- `/tconstruct give <tool|part> [mat0,mat1,...]` (op level 2)
- `/tconstruct modifiers <list|add|remove>` (add/remove op level 2)
- `/tconstruct materials <list|set <index> <material>>` (set op level 2)
- `/tconstruct slots <list|add <type> <count>>` (add op level 2)
- `/tconstruct durability <repair|damage <n>|set <n>>` (op level 2)
- `/tconstruct reload` (op level 2)

## License and Audio Provenance

Licensed under the MIT License (`LICENSE`, upstream `LICENSE-UPSTREAM`).
All 15 upstream `.ogg` sound files covered by the `CC-BY-3.0`/CC0 blanket notice in upstream `sounds/_credits.txt` were **excluded and never copied**; every one was replaced with an original, clean-room procedurally synthesized `CC0-1.0`/`MIT` Ogg Vorbis file. See `THIRD_PARTY_NOTICES.md` for the full audit, quarantined Java headers, and credits.