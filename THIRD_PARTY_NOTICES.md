# Third-Party Notices and Asset Provenance

`MarrowMC/tinkersconstruct` is an **unofficial Marrow port** of Tinkers' Construct.
It is not made by, endorsed by, or affiliated with SlimeKnights, Mojang, or Microsoft.
All Blood source code (`.blood`) in this repository is written clean-room for standalone Marrow on Minecraft `26.4.1`.

## Upstream Source

- **Project:** Tinkers' Construct
- **Repository:** https://github.com/SlimeKnights/TinkersConstruct
- **Pinned tag:** `v3.12.1.231` (Minecraft `1.20.1`, published `2026-09-22`)
- **Pinned commit SHA:** `a5a0324954f71b7620f766fadea0a0adf2984ae0`
- **License:** MIT License (verbatim copy in `LICENSE-UPSTREAM`, git blob `80ebd016f680011331b0a3f13d988e1961ce029f`)
- **Copyright:** `Copyright (c) 2022 SlimeKnights`
- **Upstream authors and contributors:** SlimeKnights (`mDiyo`, `boni`, `KnightMiner`, `Alexbegt`, and all Tinkers' Construct contributors and translators)
- **Additional upstream asset credits (from `assets/tconstruct/Credits.txt`):**
  - `baddaspig`: Blue and Green SlimeCrystal graphics
  - `Futureazoo`: Slime Sling and Slime Boots graphics (`SlimeKnights/TinkersConstruct#2156`)
- **Companion library note:** `SlimeKnights/Mantle` is licensed under MIT (blob `80ebd016f680011331b0a3f13d988e1961ce029f`). No Mantle code or binary assets are copied into this repository.

## Excluded Upstream Sounds (Replaced Clean-Room)

Upstream `src/main/resources/assets/tconstruct/sounds/_credits.txt` states:
"All sounds are licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/3.0/) or CC0."
Because `CC-BY-3.0` is outside the `MarrowMC` permissive import allowlist (`MIT`, `BSD-2-Clause`, `BSD-3-Clause`, `Apache-2.0`, `CC0-1.0`, `Unlicense`) and `_credits.txt` does not separate individual `CC0` files from `CC-BY-3.0` files (and leaves four files without per-file entries), **all 15 upstream `.ogg` files were excluded and never copied**.

Every excluded file was replaced with an original, procedurally synthesized Ogg Vorbis (`44.1 kHz`, mono) sound effect generated from scratch via mathematical DSP (no external samples, no upstream audio input), dedicated to `CC0-1.0` / `MIT`:

| Excluded upstream file | Upstream `_credits.txt` status | Clean-room replacement | Synthesis description |
|---|---|---|---|
| `assets/tconstruct/sounds/bonk.ogg` | Unlisted under CC-BY-3.0/CC0 blanket | `assets/tconstruct/sounds/bonk.ogg` | Dual-harmonic hollow resonant pitch-drop strike (280 Hz to 145 Hz) with short metallic click |
| `assets/tconstruct/sounds/charged.ogg` | Listed (FreqMan, Freesound 24726, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/charged.ogg` | Rising FM sine/triangle electric hum sweep (180 Hz to 880 Hz) with gentle shimmer |
| `assets/tconstruct/sounds/crossbow_reload.ogg` | Unlisted under CC-BY-3.0/CC0 blanket | `assets/tconstruct/sounds/crossbow_reload.ogg` | Three-step mechanical ratchet click burst (bandpass noise + damped woody transient) |
| `assets/tconstruct/sounds/discharge.ogg` | Listed (JoelAudio, Freesound 136542, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/discharge.ogg` | Falling FM zap sweep (1400 Hz to 140 Hz) mixed with crisp highpass crackle noise |
| `assets/tconstruct/sounds/little_saw.ogg` | Unlisted under CC-BY-3.0/CC0 blanket | `assets/tconstruct/sounds/little_saw.ogg` | Two-stroke rhythmic hand-saw scrape (amplitude-modulated bandpass noise + tooth buzz) |
| `assets/tconstruct/sounds/slime_sling.ogg` | Listed (DrMinky, Freesound 167073, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/slime_sling.ogg` | Elastic wet bounce (up-down-up resonant pitch sweep 170-520-260 Hz + filtered bubble pop) |
| `assets/tconstruct/sounds/stone_hit1.ogg` | Listed (ryanconway 240801 / p3n10 171294, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/stone_hit1.ogg` | Crisp stone/pick transient (bandpass noise 1900 Hz + damped 920/1480 Hz ring) |
| `assets/tconstruct/sounds/stone_hit2.ogg` | Listed (ryanconway 240801 / p3n10 171294, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/stone_hit2.ogg` | Crisp stone/pick transient variant 2 (bandpass noise 2200 Hz + damped 1040/1670 Hz ring) |
| `assets/tconstruct/sounds/stone_hit3.ogg` | Listed (ryanconway 240801 / p3n10 171294, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/stone_hit3.ogg` | Crisp stone/pick transient variant 3 (bandpass noise 1650 Hz + damped 830/1340 Hz ring) |
| `assets/tconstruct/sounds/toy_squeak.ogg` | Unlisted under CC-BY-3.0/CC0 blanket | `assets/tconstruct/sounds/toy_squeak.ogg` | Short playful dual-chirp sine/harmonic squeak (1150 Hz to 1950 Hz to 1400 Hz) |
| `assets/tconstruct/sounds/wood_hit1.ogg` | Listed (altfuture, Freesound 174633, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/wood_hit1.ogg` | Damped hollow wood knock (210/470 Hz modes + short low-mid noise transient) |
| `assets/tconstruct/sounds/wood_hit2.ogg` | Listed (altfuture, Freesound 174633, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/wood_hit2.ogg` | Damped hollow wood knock variant 2 (235/520 Hz modes + short transient) |
| `assets/tconstruct/sounds/wood_hit3.ogg` | Listed (altfuture, Freesound 174633, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/wood_hit3.ogg` | Damped hollow wood knock variant 3 (190/430 Hz modes + short transient) |
| `assets/tconstruct/sounds/wood_hit4.ogg` | Listed (altfuture, Freesound 174633, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/wood_hit4.ogg` | Damped hollow wood knock variant 4 (255/565 Hz modes + short transient) |
| `assets/tconstruct/sounds/wood_hit5.ogg` | Listed (altfuture, Freesound 174633, CC-BY-3.0/CC0) | `assets/tconstruct/sounds/wood_hit5.ogg` | Damped hollow wood knock variant 5 (220/495 Hz modes + short transient) |

All other sound events in `assets/tconstruct/sounds.json` reference vanilla Minecraft sound names at runtime without bundling any Mojang audio files.

## Other Excluded / Quarantined Upstream Files

- **Quarantined Java files (headers flagged; bodies never read or ported):**
  - `src/main/java/slimeknights/tconstruct/library/client/model/FluidContainerModel.java` (LGPL-2.1 header, Forge)
  - `src/main/java/slimeknights/tconstruct/common/data/StructureUpdater.java` (noted as based on ImmersiveEngineering)
  - `src/main/java/slimeknights/tconstruct/shared/block/KnightMetalBlock.java` (noted as based on Twilight Forest)
  - `src/main/java/slimeknights/tconstruct/library/client/item/ModifiableItemClientExtension.java` (noted as copied from vanilla `ItemInHandRenderer`)
  - `src/main/java/slimeknights/tconstruct/library/utils/TeleportHelper.java` (noted as copied from vanilla chorus fruit)
  - `src/main/java/slimeknights/tconstruct/library/utils/Util.java` (references `squeek502/TiC-Tooltips` `KeyHelper.java`)
- **Excluded GUI container sheets:** Upstream container background PNGs (`alloyer.png`, `blank.png`, `blank_extra_row.png`, `duct.png`, `generic.png`, `heater.png`, `heating_structure.png`, `melter.png`, `jei/*.png`, etc.) were excluded to avoid bundling any vanilla-derived container sheet pixels; all in-game screens are drawn natively using Marrow's pixel-art 9-slice bevels and recessed wells.
- **Excluded third-party compat data and debug assets:** `assets/trimmed/`, `assets/tconstruct/debug/`, and `data/{ceramics,create,forge,headlight,parry,twilightforest}/`.
- **Clean-room bucket fill overlays:** `assets/tconstruct/textures/item/bucket_fill/*.png` are clipped strictly from upstream MIT `tconstruct` fluid `still.png` textures using an original geometric bucket-interior mask and layered at runtime over vanilla `minecraft:item/bucket` (no Mojang or Forge bucket pixels are bundled).
- **Upstream `sounds/_credits.txt`:** Excluded because no upstream `.ogg` files are included.