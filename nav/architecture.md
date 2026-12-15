# Subnautica -- Architecture

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 2026-10-19 (zone graph, stages, optional content); P2 2026-10-19 (adjacency, support topology, locks and keys)

Cross-zone structural primitives. The persona reads this file for all cross-zone reasoning -- lookahead warnings (Rule 2), backtrack queries (Rule 3), reachability checks (Rule 4), locks-and-keys notifications (Rule 5). Per-zone gate lists live in `nav/<zone>.md` and reference this file's graph by edge. Drift between this file and per-zone files is a bug; run a consistency pass after each ingestion.

## Hintforge manifest

<!-- Read by the reader at session start (see docs/corpus-format.md §3). Bump corpus-core-version only when a change to docs/corpus-format.md would break an older reader; see the Versioning subsection in that doc. game-version-* fields describe the game build the corpus was authored against (player-supplied at setup; required as of v3); they are orthogonal to corpus-core-version (which is the schema axis). -->

```
corpus-core-version: 6
game-version: "BuildID 20241558 (Subnautica Security Hotfix, 2025-10-03)"
game-version-platform: "PC / Steam"
game-version-as-of: 2026-10-19
vector-extensions: puzzles, optional_zones
```

## Vector extensions

- `puzzles/` -- discrete puzzle files with hint ladders, indexed by `puzzles/index.md`
- `optional_zones/` -- side content keyed to parent zone IDs from the zone graph

## Zone Graph

**Game-type label:** open-world-explorative-only (confirmed at P1)
**Localization-mechanism class:** hybrid, landmark-led (P1 corrected the Stage 0 guess of "landmark"): no world map, but HUD signal markers from radio and PDA logs, placeable beacons and console coordinates act as waypoints
**Entry node:** Z-SS (Safe Shallows; Lifepod 5 spawns at a random point inside it)
**Hub nodes:** none fixed; Lifepod 5 and any player-built Seabase or Cyclops act as hubs
**Source-language set:** English (developer); Russian (confirmed: the Russian Fandom wiki has 1,461 pages vs 1,247 English, and two Russian fan voice-overs exist); Simplified Chinese and German are official Steam interface languages with no player-region evidence gathered (unverified)

_source: P1 research result (https://subnautica.fandom.com/wiki/Biomes_(Subnautica) ; https://subnautica.fandom.com/ru/wiki/%D0%91%D0%B8%D0%BE%D0%BC%D1%8B ; https://store.steampowered.com/app/264710/Subnautica/ ; https://www.pcgamingwiki.com/wiki/Subnautica) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

**Nodes** (zone-ids are this guide's own; per-zone files in `nav/` list the biome depth ranges, which differ between sources):

| zone-id | Canonical name | Depth (m, Fandom) | File |
|---|---|---|---|
| Z-SS | Safe Shallows | 0-80 | `safe_shallows.md` |
| Z-KF | Kelp Forest | 0-160 | `kelp_forest.md` |
| Z-GP | Grassy Plateaus | 40-200 | `grassy_plateaus.md` |
| Z-CZ | Crash Zone | 0-550 | `crash_zone.md` |
| Z-CZM | Crash Zone Mesas | 150-330 | `crash_zone.md` |
| Z-AUR | Aurora (own biome) | surface wreck | `crash_zone.md` |
| Z-SR | Sparse Reef | 20-310 | `sparse_reef.md` |
| Z-DSR | Deep Sparse Reef | 210-290 | `sparse_reef.md` |
| Z-MF-NW | Mushroom Forest (north-west) | 50-230 | `mushroom_forest.md` |
| Z-MF-NE | Mushroom Forest (north-east) | 100-250 | `mushroom_forest.md` |
| Z-JC | Jellyshroom Cave | 135-305 | `jellyshroom_cave.md` |
| Z-CF | Crag Field | 45-560 | `crag_field.md` |
| Z-BZ | Bulb Zone | 140-540 | `bulb_zone.md` |
| Z-MT | Mountains | 0-560 | `mountains.md` |
| Z-MI | Mountain Island | up to 155 above sea level | `mountain_island.md` |
| Z-QEP | Quarantine Enforcement Platform | +20 to -130 | `mountain_island.md` |
| Z-FI | Floating Island | up to 85 above sea level | `floating_island.md` |
| Z-UI | Underwater Islands | 25-540 | `underwater_islands.md` |
| Z-GR | Grand Reef | 90-570 | `grand_reef.md` |
| Z-DGR | Deep Grand Reef | 390-640 | `grand_reef.md` |
| Z-STP | Sea Treader's Path | 170-425 | `sea_treaders_path.md` |
| Z-DN | Dunes | 65-530 | `dunes.md` |
| Z-BKT | Blood Kelp Zone (Trench) | 100-675 | `blood_kelp_zone.md` |
| Z-BKN | Blood Kelp Zone (Northern) | 170-620 | `blood_kelp_zone.md` |
| Z-BKC | Blood Kelp Caves | 285-675 | `blood_kelp_zone.md` |
| Z-LR | Lost River | 525-1065 | `lost_river.md` |
| Z-BFC | Bone Fields Caves | 610-710 | `lost_river.md` |
| Z-DRF | Disease Research Facility | about 814 | `lost_river.md` |
| Z-LRL | Lost River Laboratory | about 686 | `lost_river.md` |
| Z-ILZC | Inactive Lava Zone Corridor | 800-1200 | `inactive_lava_zone.md` |
| Z-ILZ | Inactive Lava Zone | 960-1390 | `inactive_lava_zone.md` |
| Z-LC | Lava Castle | 1100-1300 | `inactive_lava_zone.md` |
| Z-ATP | Alien Thermal Plant | about 1182 | `inactive_lava_zone.md` |
| Z-LL | Lava Lakes | 1280-1470 | `lava_lakes.md` |
| Z-PCF | Primary Containment Facility | about 1440 | `lava_lakes.md` |
| Z-CE | Crater Edge (the void) | 0-8192 | `crater_edge.md` |

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Biomes_(Subnautica) ; https://subnautica.fandom.com/wiki/Alien_Thermal_Plant ; Primary_Containment_Facility ; Disease_Research_Facility ; Quarantine_Enforcement_Platform) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]

Disambiguation: Mountains (aquatic) and Mountain Island (above water) are different zones. Blood Kelp Zone and Mushroom Forest are each two separate areas. Cave sub-zones not graphed separately: Bulb Zone, Dunes, Grand Reef, Grassy Plateaus, Kelp Forest, Mountains, Mushroom Forest, Safe Shallows, Sea Treader's Tunnel and Underwater Islands Caves, and the Lava Geyser mini-biome.

"Lava Zones / Lava Lakes" is not one biome (Inactive Lava Zone, its Corridor, the Lava Castle and the Lava Lakes are separate; "active lava zone" and "Lava Lakes" name the same area). Mountain Island (above water) holds the QEP.

_source: P1 and P2 research results (this file's Sources) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

**Edges** -- surface and cave adjacency (all type `optional`, direction bidirectional, point of no return none unless stated; from the "borders" notes of each biome page):

| From | To | Type | Direction | Condition | Point of no return | Notes |
|---|---|---|---|---|---|---|
| Z-SS | Z-KF | optional | bidirectional | swim; O2 tank | none | |
| Z-SS | Z-GP | optional | bidirectional | swim | none | |
| Z-SS | Z-CZ | conditional | bidirectional | Radiation Suit after detonation; a large predator patrols | none | entering at detonation can kill |
| Z-SS | Z-DN | optional | bidirectional | swim | none | |
| Z-SS | Z-JC | optional | bidirectional | cave entrance on the floor | none | |
| Z-KF | Z-GP | optional | bidirectional | swim | none | |
| Z-KF | Z-MF-NE | optional | bidirectional | swim | none | |
| Z-KF | Z-MF-NW | optional | bidirectional | swim | none | |
| Z-KF | Z-UI | optional | bidirectional | swim | none | |
| Z-KF | Z-MT | optional | bidirectional | swim | none | |
| Z-KF | Z-CF | optional | bidirectional | swim | none | |
| Z-KF | Z-CZ | optional | bidirectional | swim | none | |
| Z-KF | Z-GR | optional | bidirectional | swim | none | |
| Z-KF | Z-SR | optional | bidirectional | swim | none | |
| Z-KF | Z-DN | optional | bidirectional | swim | none | |
| Z-KF | Z-JC | optional | bidirectional | cave entrance | none | |
| Z-GP | Z-MF-NE | optional | bidirectional | swim | none | |
| Z-GP | Z-MF-NW | optional | bidirectional | swim | none | |
| Z-GP | Z-SR | optional | bidirectional | swim | none | |
| Z-GP | Z-BKT | optional | bidirectional | swim | none | |
| Z-GP | Z-CF | optional | bidirectional | swim | none | |
| Z-GP | Z-CZ | optional | bidirectional | swim | none | |
| Z-GP | Z-UI | optional | bidirectional | swim | none | |
| Z-GP | Z-DN | optional | bidirectional | swim | none | |
| Z-GP | Z-JC | optional | bidirectional | four floor entrances | none | Jellyshroom entrance coordinates in `grassy_plateaus.md` |
| Z-CZ | Z-BZ | optional | bidirectional | swim | none | |
| Z-CZ | Z-MF-NE | optional | bidirectional | swim | none | |
| Z-CZ | Z-CF | optional | bidirectional | swim | none | |
| Z-CZ | Z-CE | one-way | one-way | swimming into the void | permanent (death) | |
| Z-MF-NE | Z-BZ | optional | bidirectional | swim | none | |
| Z-MF-NE | Z-MT | optional | bidirectional | swim | none | |
| Z-MF-NW | Z-DN | optional | bidirectional | swim | none | |
| Z-MF-NW | Z-UI | optional | bidirectional | swim | none | |
| Z-BZ | Z-MT | optional | bidirectional | swim | none | |
| Z-BZ | Z-CE | one-way | one-way | swimming into the void | permanent (death) | |
| Z-MT | Z-UI | optional | bidirectional | swim | none | |
| Z-MT | Z-BKN | optional | bidirectional | swim | none | |
| Z-MT | Z-CE | one-way | one-way | swimming into the void | permanent (death) | |
| Z-UI | Z-BKN | optional | bidirectional | swim | none | |
| Z-DN | Z-STP | optional | bidirectional | swim | none | |
| Z-DN | Z-BKT | optional | bidirectional | swim | none | |
| Z-DN | Z-BKN | optional | bidirectional | swim | none | |
| Z-DN | Z-CE | one-way | one-way | swimming into the void | permanent (death) | |
| Z-SR | Z-BKT | optional | bidirectional | swim | none | |
| Z-SR | Z-STP | optional | bidirectional | steep drop | none | |
| Z-SR | Z-GR | optional | bidirectional | swim | none | |
| Z-SR | Z-DSR | optional | bidirectional | cave link | none | |
| Z-STP | Z-GR | optional | bidirectional | swim | none | |
| Z-STP | Z-BKT | optional | bidirectional | swim | none | |
| Z-GR | Z-CF | optional | bidirectional | swim | none | |
| Z-GR | Z-DGR | conditional | bidirectional | about 390-640 m depth; cracks and holes in the reef | none | Degasi base 3 |
| Z-GR | Z-CE | one-way | one-way | swimming into the void | permanent (death) | |
| Z-CF | Z-CE | one-way | one-way | swimming into the void | permanent (death) | |
| Z-MT | Z-MI | optional | bidirectional | surface travel or the Mountains Caves | none | island hidden by fog |
| Z-MI | Z-QEP | story-gate | bidirectional | beach door: Purple Tablet; moonpool: none | none | |
| Z-GP | Z-FI | optional | bidirectional | surface travel | none | |
| Z-MT | Z-FI | optional | bidirectional | surface travel | none | |
| Z-FI | Z-GR | optional | bidirectional | landmark relationship only | none | |
| Z-CZ | Z-AUR | story-gate | bidirectional | detonation; Fire Extinguisher; keypad 1454; Repair Tool; Laser Cutter | none | outer wreck to the Aurora interior (both inside the Aurora biome) |
| Z-BKN | Z-LR | conditional | bidirectional | at least 525 m (Ghost Forest entrance) | none | |
| Z-DGR | Z-LR | conditional | bidirectional | deepest Deep Grand Reef (Ghost Canyon) | none | |
| Z-BZ | Z-LR | conditional | bidirectional | tunnel at the Mountains/Bulb Zone border (Mountains Corridor) | none | |
| Z-MT | Z-LR | conditional | bidirectional | tunnel at the Mountains/Bulb Zone border (Mountains Corridor) | none | |
| Z-BKT | Z-LR | conditional | bidirectional | Corridor to Bone Fields | none | |
| Z-LR | Z-ILZ | conditional | bidirectional | 800-1390 m (Prawn MK1 or Cyclops MK2 or better); Tree Cove spiral or Mountains Corridor pit | none | |
| Z-ILZ | Z-LC / Z-ATP | conditional | bidirectional | about 1182 m; Purple Tablet for inner doors | none | |
| Z-ILZ | Z-LL | conditional | bidirectional | 1280-1470 m; Prawn MK2 or Cyclops MK3 | none | entrances at -300 -1270 -150 and 90 -1240 360 |
| Z-LL | Z-PCF | story-gate | bidirectional | Blue Tablet (entrance); second Blue Tablet (moonpool) | none | |
| Z-ATP | Z-QEP | fast-travel | bidirectional after activation | principal alien arch activated with an Ion Cube | none | |
| Z-PCF | Z-QEP / Z-PCF | fast-travel | bidirectional | Aquarium Arch | none | from the aquarium; arrives outside the QEP or at the PCF moonpool (same zone-id Z-PCF) |
| Z-MI | Z-FI | fast-travel | bidirectional after activation | Mountain Island principal arch (Ion Cube) | none | |
| Z-PCF | Z-BZ / Z-CF / Z-MF-NE / Z-LR (Ghost Forest) | fast-travel | bidirectional after reactivation | four PCF antechamber arches | none | used to gather Hatching Enzymes ingredients |
| Z-PCF | Z-MT | fast-travel | bidirectional | Aquarium arch | none | from the aquarium |
| Z-QEP | (state change, not a zone) | story-gate | one-way state change | cured of the infection | point-of-divergence (Sunbeam outcome) | terminal in Z-QEP; "QEP disabled" is a game state, not a zone-id |
| (Launch Platform site, no zone-id) | (Ending, not a zone) | story-gate | one-way | QEP disabled; 5 of 6 subsystems active | none; play continues from the last save | non-zone endpoints: the platform is built on a surface spot (see S8 below) |

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Biomes_(Subnautica) ; Alien_Arches ; Quarantine_Enforcement_Platform ; Sunbeam ; Neptune_Escape_Rocket ; Lost_River) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

**Edge types:** `story-gate` (advances the story), `one-way`, `optional`, `fast-travel` (warps; see Fast-travel network), `conditional` (access depends on depth, equipment or radiation). **Point-of-no-return subtypes:** `permanent`, `chapter-bound`, `missable-trigger`, `point-of-divergence`.

## Chapter <-> Zone Mapping

Subnautica has no chapters; stages S0-S8 (see `sections/story_stages.md`) stand in. Gating is by depth and equipment, so any zone can be entered earlier if the player survives the depth.

| Stage | Zones | Notes | tier |
|---|---|---|---|
| S0 Planetfall | Z-SS | Lifepod 5 | none |
| S1 Early survival and radio | Z-KF, Z-GP, Z-CZ (outer edges), Z-SR, Z-MF-NW, Z-JC | | progression |
| S2-S3 Aurora detonation and salvage | Z-AUR, Z-CZ | | progression |
| S4 Sunbeam and Mountain Island | Z-MI, Z-QEP, Z-MT | | story |
| S4b Degasi trail (optional) | Z-FI, Z-JC, Z-DGR | | story |
| S5 Lost River | Z-BKT, Z-BKN, Z-LR, Z-BFC, Z-DRF, Z-LRL | | story |
| S6 Inactive Lava Zone | Z-ILZC, Z-ILZ, Z-LC, Z-ATP | | story |
| S7 Lava Lakes / PCF | Z-LL, Z-PCF | | story |
| S8 Escape | Z-QEP, plus the surface spot that hosts the Neptune Launch Platform | | story |

_source: P1 research result (https://subnautica.fandom.com/wiki/Biomes_(Subnautica) ; Aurora ; Degasi_Seabases ; Neptune_Escape_Rocket) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Optional Content

| Name | Unlock condition | Access window | Parent zone | Recommended stage | Failure mode |
|---|---|---|---|---|---|
| Degasi bases 1, 2, 3 | surface travel; Jellyshroom depth; about 509 m | permanent | Z-FI, Z-JC, Z-DGR | S4b | always-available (a stuck hatch in base 3 is fixed by save and reload) |
| Destroyed Lifepods (9) | radio signal triggers | permanent | many (see `optional_zones/wrecks_and_lifepods.md`) | S1-S5 | always-available |
| Large Wrecks (23 per the wiki; contradicted) | depth; Laser Cutter, Repair Tool or Propulsion Cannon for some rooms | permanent | 12 biomes | S1-S5 | always-available |
| Small Wrecks | none | permanent | Z-SS, Z-GP, Z-CZ | S0-S1 | always-available |
| Alien Arch Caches (6) and Sanctuary Caches (3) | Ion Cube / Purple Tablet | permanent | see `optional_zones/alien_caches.md` | S4-S6 | [unlock-chain incomplete -- container/location unknown] |
| Cuddlefish eggs (5) | Lost River Lab egg needs an Orange Tablet | permanent | see `optional_zones/cuddlefish_eggs_and_time_capsules.md` | S4b-S5 | always-available |
| Other players' Time Capsules (up to 40) | none | permanent | 10 biomes | any | server-served content |
| Aurora Captain's Quarters | code 2679 arrives by radio later in the game | permanent | Z-AUR | S4-S8 | always-available |
| Sunbeam rescue variant | disable the QEP before the countdown ends | until the Sunbeam countdown ends | Z-QEP | S7 | missable-trigger |

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Degasi_Seabases ; Wrecks ; Destroyed_Lifepods ; Sunbeam ; Sanctuary_Caches ; Time_Capsule) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Support Topology

### Save stations

Saving is manual via the pause menu; there are no save stations. Forum users report no autosave in the base game. Dying does not overwrite the save. After death you respawn at the last Seabase you visited (Lifepod 5 and the Cyclops count as Seabases); entering one secures the inventory.

_source: P2 research result (https://subnautica.fandom.com/wiki/Seabases_(Subnautica) ; https://steamcommunity.com/app/264710/discussions/0/1700541698701955838 ; https://steamcommunity.com/app/264710/discussions/0/3842178984953855021) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

### Recovery points by zone

| Zone | Recovery point and what it restores | tier |
|---|---|---|
| Z-SS | Lifepod 5: air pocket, Fabricator (food, water, tools), Medical Kit Fabricator (a First Aid Kit every 10 minutes), radio, three Solar Power Cells | none |
| any | A Habitat Builder Seabase: oxygen only while powered (solar, bioreactor, thermal, nuclear); entering it saves the inventory and sets the respawn | none |
| any | A Cyclops: walk inside, build a Fabricator and Modification Station; counts as a Seabase for respawn; docking bay holds and recharges a Seamoth or Prawn Suit | progression |
| any | The Seamoth generates its own oxygen | progression |
| Z-FI | Edible plants (Lantern Tree, Marblemelon, Chinese Potato, Bulbo Tree): a surface food source | progression |
| Z-LR (Tree Cove) | The best base spot: thermal vents for power, harmless blue brine, all ores nearby; the staging base for Inactive Lava Zone trips | late-game |
| Z-ILZ | Thermal or biofuel bases are possible; a Reddit commenter advises leaving the Cyclops at the edge of the lava zone | late-game |
| Z-QEP | The moonpool is big enough for two Cyclops | story |

_source: P2 research result (https://subnautica.fandom.com/wiki/Lifepod_5 ; Seabases_(Subnautica) ; Cyclops ; Seamoth ; Floating_Island ; Lost_River ; https://www.reddit.com/r/subnautica/comments/k3wyxg/no_spoilers_how_to_best_prepare_for_an_inactive/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

### Fast-travel network

None as a menu or waypoint system. The only warps are the Alien Arches (Ion Cube powered) and the involuntary warp to Lifepod 5 when the player or a vehicle passes 8,192 m at the Crater Edge.

_source: P2 research result (https://subnautica.fandom.com/wiki/Depth_Levels ; Alien_Arches) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

### Hub access

No town or fixed hub; return from deep zones by swimming or driving up. The Seamoth and Prawn Suit can be carried in a Cyclops, which also carries a Fabricator so crafting does not need a trip home. Placing beacons at entrances and zone transitions is the standard way to find the way back; placed beacons can be switched off and on from the PDA.

_source: P2 research result (https://forums.unknownworlds.com/discussion/comment/2357724 ; https://www.reddit.com/r/subnautica/comments/amye78/faq_subnautica_frequently_asked_questions_and_tips/ ; https://subnautica.fandom.com/wiki/Alien_Thermal_Plant) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:forum]

The Alien Thermal Plant principal arch warps toward the QEP once activated with an Ion Cube.

_source: P2 research result (https://forums.unknownworlds.com/discussion/comment/2357724 ; https://www.reddit.com/r/subnautica/comments/amye78/faq_subnautica_frequently_asked_questions_and_tips/ ; https://subnautica.fandom.com/wiki/Alien_Thermal_Plant) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:forum]

## Locks and Keys

"Visible before key?" says whether the lock can be seen before the key is available. Where no page says, it reads "unknown".

| Lock location | Key required | Key source | Visible before key? | Notes |
|---|---|---|---|---|
| Aurora interior (Z-CZ) | detonation event (Day 4); Radiation Suit (suit, helmet, gloves) | event in Z-CZ; Radiation Suit source: key: unknown | yes | radiation range 675 m then 950 m |
| Aurora Drive Room | Repair Tool | key: unknown source (used at game start for the Lifepod) | yes | fixing the breaches ends radiation after about 3 days |
| Aurora sealed doors (Prawn Bay, Black Box Terminal) | Laser Cutter | key: unknown (source not stated) | yes | |
| Aurora doors marked "Damaged Wiring" | Repair Tool | key: unknown source | yes | |
| Aurora Captain's Quarters door | code 2679 | the number is on the wiki; how the player learns it: sent later by radio | yes | terminal unlocks the Neptune Launch Platform blueprint |
| Aurora fires blocking the Laboratory door and bow ramp | Fire Extinguisher | Lifepod 5 and the Aurora floor | yes | |
| Anywhere deeper than 200 m by Seamoth | Seamoth Depth Module MK1 (300 m), MK2 (500 m), MK3 (900 m) | MK1 module free in the Aurora Seamoth Bay (forum); MK2/MK3 recipes: key: unknown | yes | unmodded crush depth 200 m |
| Anywhere deeper than 500 m by Cyclops | Cyclops Depth Module MK1 (900 m), MK2 (1300 m), MK3 (1700 m) | MK1 data boxes in Grand Reef and Dunes wrecks; MK1 plasteel + 3 ruby; MK2 + 3 nickel; MK3 + 3 kyanite (forum) | yes | MK3 needs a zone the Cyclops needs MK2 for |
| Anywhere deeper than 900 m by Prawn Suit | Prawn Suit Depth Module MK1 (1300 m), MK2 (1700 m) | exact recipes: key: unknown | yes | |
| Lost River brine pools | Prawn Suit (acid damages the player and the Seamoth otherwise) | Prawn Suit: 4 fragments from the Aurora Prawn Bay (5 present); outside wrecks hold 3 and cannot finish it | yes | Tree Cove blue brine is harmless |
| Inactive Lava Zone / Lava Lakes heat | Reinforced Dive Suit (heat); Prawn Suit is immune to heat but not lava contact | data boxes in Bulb Zone, Dunes and Sparse Reef wrecks | yes | |
| Lost River Laboratory Cache (Ghost Canyon) | Orange Tablet | Deep Grand Reef, Degasi Base 3 desk | unknown | only terminal that needs it |
| Sanctuary Caches (Dunes crater, Deep Sparse Reef, Northern Blood Kelp) | 1 Purple Tablet each | see Purple Tablet sources below | yes (forcefield door) | craftable after one scan |
| QEP upper entrance and control room | Purple Tablet (P1: one for the upper entrance; P2: two) | as above | yes | the moonpool skips two forcefields |
| Disease Research Facility forcefield room | 1 Purple Tablet | as above | yes | optional |
| Alien Thermal Plant (2 locked doors) | 2 Purple Tablets | as above | yes | one door hides the Blue Tablet, the other the generator room |
| QEP deactivation terminal | the player must be cured of the infection | the cure: Hatching Enzymes at the Incubator (P1; P2 listed this key as unknown) | yes | a failed attempt reveals the Disease Research Facility |
| Primary Containment Facility entrance | Blue Tablet | Alien Thermal Plant, behind the first Purple door | unknown | a past bug could make the Blue Tablet uncraftable; patched |
| PCF Moonpool room | second Blue Tablet | craft at a Fabricator after scanning the first | yes | forum threads agree there is one Blue Tablet in the world |
| Principal Alien Arches (Mountain Island, Alien Thermal Plant, PCF Aquarium) | Ion Cube on the pedestal | QEP (3), DRF, Sanctuary Caches, Lab Cache, Thermal Plant, PCF antechamber fabricator | yes (pedestal) | auxiliary arches stay inert until their principal activates |
| Hatching Enzymes blueprint | activate the Aquarium Arch | PCF Aquarium | unknown | ingredients come through the four antechamber arches |
| Neptune launch | QEP disabled; 5 of 6 subsystems active; player cured | Mountain Island | yes | a forum author adds the build needs a Cyclops Shield Module |
| Neptune Launch Platform build | Mobile Vehicle Bay and the Captain's Quarters blueprint | Aurora | yes | |
| Seamoth build | 3 fragments, Mobile Vehicle Bay | Aurora Seamoth Bay (2), Grassy Plateaus wrecks | unknown | cannot be built at the Lifepod fabricator |
| Cyclops build | 9 fragments (3 Hull, 3 Engine, 3 Bridge) | see `items/blueprint_sources.md` | unknown | |
| Jellyshroom Cave | physical: a Cyclops is too large | n/a | yes | Seamoth needs Depth MK1+; Prawn Suit needs Grappling Arm or Jump Jet |
| Mountain Island location | the Sunbeam HUD marker, or the PDA "spyglass" view toward the island in daytime | radio (Sunbeam) | no (fog hides the island) | fake clouds vs real clouds |
| Sunbeam rescue window | time limit: disable the QEP before the arrival countdown ends | n/a | no | skipping radio messages to dodge the timer also delays story clues |

_source: P2 research result with P1 corrections (Fandom pages Aurora, Radiation, Depth_Levels, Purple_Tablet, Orange_Tablet, Blue_Tablet, Alien_Arches, Hatching_Enzymes, Quarantine_Enforcement_Platform, Neptune_Escape_Rocket, Seamoth, Cyclops, Prawn_Suit_(Subnautica), Jellyshroom_Cave under https://subnautica.fandom.com/wiki/ ; forum https://www.reddit.com/r/subnautica/comments/1ofuelp/cyclops_guide_and_faq/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]

Purple Tablet sources: Mountain Island (3 per the tablet page, 2 per the island page, conflicting), Mountains Caves (2), the Alien Arch Platform floor (1), the Floating Island Degasi main base (1), inside the QEP (1).

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Purple_Tablet ; Mountain_Island) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]

Rows with "key: unknown" (Radiation Suit, Repair Tool, Laser Cutter sources; Seamoth MK2/MK3 and Prawn Suit depth module recipes) remain gaps in both research phases.

> **Cross-system dependency** -- see `dependencies.md` DEP-001.

> **Cross-system dependency** -- see `dependencies.md` DEP-002.

> **Cross-system dependency** -- see `dependencies.md` DEP-003.

> **Cross-system dependency** -- see `dependencies.md` DEP-004.

> **Cross-system dependency** -- see `dependencies.md` DEP-005.

> **Cross-system dependency** -- see `dependencies.md` DEP-006.

> **Cross-system dependency** -- see `dependencies.md` DEP-007.

> **Cross-system dependency** -- see `dependencies.md` DEP-008.

> **Cross-system dependency** -- see `dependencies.md` DEP-009.

> **Cross-system dependency** -- see `dependencies.md` DEP-010.

> **Cross-system dependency** -- see `dependencies.md` DEP-012.

> **Cross-system dependency** -- see `dependencies.md` DEP-013.

> **Cross-system dependency** -- see `dependencies.md` DEP-014.

> **Cross-system dependency** -- see `dependencies.md` DEP-015.

> **Cross-system dependency** -- see `dependencies.md` DEP-016.

> **Cross-system dependency** -- see `dependencies.md` DEP-017.

> **Cross-system dependency** -- see `dependencies.md` DEP-019.

> **Cross-system dependency** -- see `dependencies.md` DEP-020.

> **Cross-system dependency** -- see `dependencies.md` DEP-021.

> **Cross-system dependency** -- see `dependencies.md` DEP-022.

> **Cross-system dependency** -- see `dependencies.md` DEP-023.

> **Cross-system dependency** -- see `dependencies.md` DEP-024.

> **Cross-system dependency** -- see `dependencies.md` DEP-025.

> **Cross-system dependency** -- see `dependencies.md` DEP-026.

> **Cross-system dependency** -- see `dependencies.md` PON-001.

> **Cross-system dependency** -- see `dependencies.md` SEQ-001.

> **Cross-system dependency** -- see `dependencies.md` SEQ-002.

> **Cross-system dependency** -- see `dependencies.md` SEQ-003.

> **Cross-system dependency** -- see `dependencies.md` SEQ-004.
