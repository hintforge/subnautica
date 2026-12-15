# Nav -- Index

**status:** research-integrated
**last_reconciled:** 2026-12-15

Sequential gate lists per zone. The persona consults files in this folder first for nav-class questions ("where do I go?", "how do I get to X?", "I'm stuck at Y", "I just entered <zone>").

For the cross-zone structural backbone -- zone graph, edges, support topology, locks-and-keys -- see [`architecture.md`](architecture.md). For puzzle mechanics see `puzzles/`; for per-region missables see `sections/`. **This folder is routing only.**

## Files in this folder

| File | Type | Linear? | Status | tier |
|---|---|---|---|---|
| [`architecture.md`](architecture.md) | zone graph + cascade outputs | n/a | research-integrated |  |
| [`localization.md`](localization.md) | landmark toolkit | n/a | research-integrated |  |
| [`safe_shallows.md`](safe_shallows.md) | Z-SS | no | research-integrated |  |
| [`kelp_forest.md`](kelp_forest.md) | Z-KF | no | research-integrated |  |
| [`grassy_plateaus.md`](grassy_plateaus.md) | Z-GP | no | research-integrated |  |
| [`crash_zone.md`](crash_zone.md) | Z-CZ, Z-CZM, Z-AUR | no | research-integrated |  |
| [`mushroom_forest.md`](mushroom_forest.md) | Z-MF-NW, Z-MF-NE | no | research-integrated |  |
| [`bulb_zone.md`](bulb_zone.md) | Z-BZ | no | research-integrated |  |
| [`mountains.md`](mountains.md) | Z-MT | no | research-integrated |  |
| [`mountain_island.md`](mountain_island.md) | Z-MI | no | research-integrated |  |
| [`floating_island.md`](floating_island.md) | Z-FI | no | research-integrated |  |
| [`underwater_islands.md`](underwater_islands.md) | Z-UI | no | research-integrated |  |
| [`dunes.md`](dunes.md) | Z-DN | no | research-integrated |  |
| [`sparse_reef.md`](sparse_reef.md) | Z-SR, Z-DSR | no | research-integrated |  |
| [`sea_treaders_path.md`](sea_treaders_path.md) | Z-STP | no | research-integrated |  |
| [`crag_field.md`](crag_field.md) | Z-CF | no | research-integrated |  |
| [`grand_reef.md`](grand_reef.md) | Z-GR, Z-DGR | no | research-integrated |  |
| [`blood_kelp_zone.md`](blood_kelp_zone.md) | Z-BKT, Z-BKN, Z-BKC | no | research-integrated |  |
| [`jellyshroom_cave.md`](jellyshroom_cave.md) | Z-JC | no | research-integrated |  |
| [`lost_river.md`](lost_river.md) | Z-LR, Z-BFC | no | research-integrated | late-game |
| [`inactive_lava_zone.md`](inactive_lava_zone.md) | Z-ILZ, Z-ILZC, Z-LC | no | research-integrated | late-game |
| [`lava_lakes.md`](lava_lakes.md) | Z-LL | no | research-integrated | late-game |
| [`crater_edge.md`](crater_edge.md) | Z-CE | no | research-integrated |  |

> **Cross-system dependency** -- see `dependencies.md` DEP-026.

## Routing rules (apply to ALL nav files in this folder)

### NEVER use left/right -- anchor to features

Left and right are perspective-dependent -- they depend on which way the player is currently facing, which the persona cannot see and the player may not be holding consistently.

**The rule:**
- The **zone entrance** (loading point, first save point, first chamber) is the canonical reference. State it explicitly when giving directions.
- Describe forks by what they *contain* or *lead to*, not by left/right. Examples:
  - ✅ "From the entrance chamber, the path with the **dead-end loot stash** is worth sweeping first; then take the path toward the **first puzzle room**."
  - ✅ "The corridor with the **<distinctive feature>** is the main path; the other is a side stash."
  - ✅ "From the entrance: the **lower path** / **upper path** / **path through the broken wall**." Vertical and feature-based language is fine.
  - ❌ "Go right." (whose right?)
  - ❌ "Take the left fork." (relative to what?)
- If a fork has no distinctive feature to name, ask the player to describe what they see and route from their description -- don't guess.
- Cardinal directions (N/S/E/W) are acceptable when the in-game map shows them; otherwise prefer feature anchors.

### Flag the game's save / checkpoint mechanism on zone entry

Subnautica has no save stations: saving is manual from the pause menu and death returns you to the last Seabase you entered. On zone entry, the routing reply names the nearest recovery point (Lifepod 5, a player-built Seabase or the Cyclops) and reminds the player to save before a deep or dangerous trip. If a zone's recovery placement isn't in the source guides, say so -- don't invent.

### Hint format on zone entry

When the player arrives at a zone and asks for help, **before any puzzle solutions**, give them **2-3 short navigation/anti-backtrack tips** (the Entry tips in each zone file). Keep it to **3 numbered tips max**. Route hints, not solutions; hint-ladder solutions live in `puzzles/`.

## Scaffold-file fallback

When the player asks about a zone whose nav file is still a scaffold, **web-search before asking a clarifying question**. Nav-class questions default search-first.

## Localization toolkit (hybrid, landmark-led)

A short reference at [`localization.md`](localization.md): which landmarks resolve to which zones, what to ask the player when CHECKPOINT's `player_position` confidence is below `high`.
