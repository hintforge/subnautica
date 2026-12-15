# Mechanics -- Subnautica

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 + P2 2026-10-19

System-level rules. Zone-by-zone creature mentions are in each `nav/<zone>.md` hazards table; routing, locks and keys are in `nav/architecture.md`.

## Game version and release

Developer and publisher Unknown Worlds Entertainment. Steam early access began 16 December 2014; full release 23 January 2018 (SteamDB shows 24 January 2018 02:50 UTC, the same moment in US time). Latest Steam build checked 2026-10-19: BuildID 20241558 "Subnautica Security Hotfix" (3 October 2025), preceded by BuildID 18810395 "Subnautica 2025 Patch" (12 August 2025; console-facing version 1.022.394). Console release dates were seen only in search summaries and are unverified. No paid DLC exists.

_source: P1 research result (https://store.steampowered.com/app/264710/Subnautica/ ; https://www.pcgamingwiki.com/wiki/Subnautica ; https://steamdb.info/app/264710/patchnotes/ ; https://unknownworlds.com/news/subnautica-2025-patch) 2026-10-19 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

## World and navigation rules

The map is fixed ("The map is the same. Your spawn point is different."); only the Lifepod 5 spawn varies, always inside the Safe Shallows. Progress is gated by depth, vehicle, equipment and story flags, not by instanced dungeons; the deep sites sit in the same continuous world.

_source: P1 research result (https://www.reddit.com/r/subnautica/comments/1dxwfr9/is_always_the_same_map/ ; https://steamcommunity.com/app/264710/discussions/0/1700541698690643632) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

There is no in-game world map. Players locate themselves with HUD signal markers from radio and PDA logs, placeable beacons (every vehicle carries one) and exact coordinates from the console. Fast travel does not exist as a menu or waypoint system; the only warps are the Alien Arches and the involuntary warp to Lifepod 5 past 8,192 m at the Crater Edge.

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Depth_Levels ; Alien_Arches ; https://www.reddit.com/r/subnautica/comments/1dxwfr9/is_always_the_same_map/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

## Oxygen, depth and radiation

Player oxygen drain is 1 per second at 0-99 m, 2 per second at 100-199 m and 3 per second below 200 m; the Rebreather keeps it at 1 per second. Use the vehicle crush depths and your own gauge rather than a biome's printed depth range, because sources disagree on biome ranges (see `limitations.md`).

_source: P2 research result (https://subnautica.fandom.com/wiki/Depth_Levels) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Aurora radiation: HUD warning and a Geiger sound inside the radiation zone; the full Radiation Suit (suit, helmet, gloves) negates damage; repairing the Drive Core ends it after about three days (see `puzzles/aurora_keypads_and_drive_core.md`).

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Radiation ; Aurora) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Respawn and saving

After death you return to the last Seabase you visited; Lifepod 5 and a Cyclops count as Seabases. Entering one secures the inventory, so items collected since then are lost on death. One Steam reply says you go back to your lifepod; two other replies and a second thread say the last safe spot, so "always the Lifepod" is treated as wrong.

_source: P2 research result (https://subnautica.fandom.com/wiki/Seabases_(Subnautica) ; https://steamcommunity.com/app/264710/discussions/0/1700541698701955838 ; https://steamcommunity.com/app/264710/discussions/0/3842178984953855021) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

Saving is manual via the pause menu; forum users report no autosave in the base game. Reloading an older save reverts everything; dying does not overwrite the save, so a save before a danger works as a retry point. Save files are local, in the Steam install under SNAppData\SavedGames\slot####, with no Steam Cloud (a 2019 post that may be dated; the 2025 patches may have changed this).

_source: P2 research result (https://steamcommunity.com/app/264710/discussions/0/1700541698701955838 ; https://steamcommunity.com/app/264710/discussions/0/3842178984953855021 ; https://www.reddit.com/r/subnautica/comments/amye78/faq_subnautica_frequently_asked_questions_and_tips/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

## Achievements and console

Using console commands permanently disables achievements for that save unless the player quits without saving. The Russian wiki instead says turning the console off and re-entering makes achievements possible again. Achievements are not unlocked in Creative mode (from the Stage 0 notes; not verified by any page read).

_source: P1 research result (https://subnautica.fandom.com/wiki/Achievements ; https://subnautica.fandom.com/ru/wiki/Достижения) 2026-10-19 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## Creatures (cross-zone rules)

Leviathan-class creatures matter to travel: the Aurora crash site has nine Reapers, the Mountains seven and the Dunes eight; a Sea Dragon guards the Lava Lakes. Saying these names or counts belongs at enemy tier 1 or higher.

_source: P2 research result (https://subnautica.fandom.com/wiki/Crash_Zone ; Mountains ; Dunes ; Lava_Lakes) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

Seabases and vehicles: see `items/support_items.md`. Depth modules: see `items/upgrades.md`.

> **Cross-system dependency** -- see `dependencies.md` DEP-001.

> **Cross-system dependency** -- see `dependencies.md` DEP-026.
