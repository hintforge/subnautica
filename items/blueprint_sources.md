# Items -- Blueprint sources (unlock chains) and collectible totals

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 + P2 2026-10-19

Fixed vs random per player claims: data boxes are fixed; generic fragment slots are randomized from pools. Items known only at biome level carry [unlock-chain incomplete -- container/location unknown].

Design note (zipper, 2026-12-15): the "Collectible totals and located counts" tables roll up counts that the per-site files listed in `optional_zones/index.md` also carry. This file owns the cross-category totals and the blueprint chains; each per-site file owns the site detail (locations, contents). The overlap is intentional (a totals entry point beside a per-site entry point); do not merge.

## Container-level sources

| Item | Source container(s) | Conditions | Fixed / random | tier |
|---|---|---|---|---|
| Prawn Suit | Aurora Prawn Bay (5 fragments; 4 needed); 1 fragment each in the Underwater Islands, Mountains and Sea Treader's Path large wrecks; outside the Aurora there are not enough to finish | Radiation Suit, Repair Tool (bay door panel), Fire Extinguisher | Aurora fragments fixed (story placement) -- [Hypothesis -- unverified] | progression |
| Seamoth | Aurora Seamoth Bay (2 damaged pieces); a fragment next to Lifepod 17 (Grassy Plateaus, -510 -91 -45); Grassy Plateaus seabed; 3 needed | none for Lifepod 17 | Lifepod 17 placement fixed | progression |
| Cyclops Hull / Engine / Bridge (3 each) | Hull: Mushroom Forest, Sea Treader's Path, east side of Mountain Island. Engine: Aurora (cargo crates, rare), Crag Field, Crash Zone, Mountains, Underwater Islands wreck. Bridge: Crash Zone, Mushroom Forest, Sea Treader's Path | east Mountain Island sits below 200 m with a Reaper and Bonesharks | random pools; [unlock-chain incomplete -- container/location unknown] for the seabed spawns | progression |
| Repulsion Cannon | Aurora Lab terminal; data boxes in the Grand Reef wreck, Underwater Islands wreck and Lifepod 12 (Bulb Zone, 1112 -266 566) | Lab via the Prawn Bay tunnel or the bow route | fixed | progression |
| Neptune Escape Rocket | Aurora Captain's Quarters data terminal | code 2679 (radio) | fixed | story |
| Ion Battery / Ion Power Cell | Alien Thermal Plant generator-room terminal | Purple Tablet | fixed | story |
| Blue Tablet | Alien Thermal Plant, behind a Purple-Tablet door | about 1182 m | fixed | story |
| Hatching Enzymes | unlocked by activating the PCF Aquarium Arch | inside the PCF | fixed | story |
| Purple Tablet | whole tablets on Mountain Island (2 or 3; sources disagree) and at four other sites (see `puzzles/alien_doors.md`) | none | fixed | story |
| Compass | data box: Kelp Forest wreck; Lifepod 3 | none | fixed | none |
| Creature Decoy | data box: Underwater Islands wreck; Lifepod 4 (Crash Zone, 717 -7 161) | radiation near Lifepod 4 | fixed | progression |
| Cyclops Depth Module MK1 | data box: Dunes wreck, Grand Reef wreck, Lifepod 2 (Northern Blood Kelp, -489 -500 1328) | about 500 m for Lifepod 2 | fixed | progression |
| Cyclops Shield Generator | data box: Dunes wreck, Sea Treader's Path wreck, Deep Grand Reef Degasi base | none | fixed | story |
| Swim Charge Fins | data box: Underwater Islands wreck, Deep Grand Reef Degasi base | none | fixed | story |
| Ultra Glide Fins | data box: Grassy Plateaus wreck, Lifepod 6, Lifepod 13 (NW Mushroom Forest, -919 -177 508), Floating Island Degasi base | none | fixed | story |
| Ultra High Capacity Tank | data box: Dunes wreck, Lifepod 19, Jellyshroom Degasi base | none | fixed | story |
| Alien Containment | data box: Bulb Zone, Mountains, Underwater Islands wrecks | none | fixed | progression |
| Vehicle Upgrade Console | data box: Dunes, Grassy Plateaus, NW Mushroom Forest, Sparse Reef wrecks | none | fixed | progression |
| Blood Kelp Trench wreck (wreck8, -1201 -324 -396) | Cyclops Fire Suppression and Sonar data boxes; Moonpool, Nuclear Reactor, Prawn Grappling/Torpedo/Drill arm fragments | about 324 m | data boxes fixed | progression |
| Reinforced Dive Suit; Water Filtration Suit; Lightweight High Capacity Tank; Cyclops Decoy Tube; Cyclops Docking Bay Repair; Cyclops Thermal Reactor; Cyclops Sonar; Cyclops Fire Suppression | data boxes in named biome wrecks; which wreck is [unlock-chain incomplete -- container/location unknown] (Grassy Plateaus has 5 large wrecks, Dunes 3, Grand Reef 2, Bulb Zone 2, Mountains 2) | none | fixed | late-game |
| Battery Charger, Beacon, Bioreactor, Grav Trap, Laser Cutter, Light Stick, Mobile Vehicle Bay, Modification Station, Moonpool, Nuclear Reactor, Power Cell Charger, Power Transmitter, Prawn arms, Propulsion Cannon, Scanner Room, Seaglide, Stasis Rifle, Thermal Plant | fragments in biome wrecks (1-3 each); only the Safe Shallows scatters (Beacon, Grav Trap, Seaglide) and the Blood Kelp Trench wreck items are located | biome depth | random pools; [unlock-chain incomplete -- container/location unknown] | progression |

_source: P1 research result (Fandom pages Fragments_(Subnautica), Data_Boxes, Destroyed_Lifepods, Aurora, Cyclops, Prawn_Suit_(Subnautica), Seamoth under https://subnautica.fandom.com/wiki/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

The Prawn Suit row conflicts with a P2 locks-table line that suggests 3 outside wrecks might suffice; 3 fragments is below the 4 needed, so the P1/Fandom reading is used (see `limitations.md` Conflicts).

## Collectible totals and located counts

| Category | Expected total | Located | Gaps | Source |
|---|---|---|---|---|
| Destroyed Lifepods | 9 (plus Lifepod 5) | 9/9 with coordinates | MapGenie shows 10 markers | Destroyed_Lifepods |
| Large Wrecks | contradicted: 22 tally / 23 wiki text / 24 MapGenie markers | 1 with coordinates | [location inventory incomplete] | Wrecks, Biomes_(Subnautica) |
| Data boxes | MapGenie 49 markers; wiki table 18 blueprints | 18/18 blueprints mapped to containers, not coordinates | coordinates missing | Data_Boxes |
| Fragments | MapGenie 77 markers | biome level only | [location inventory incomplete] | Fragments_(Subnautica) |
| Cuddlefish eggs | 5 | 5/5 with coordinates | NE Mushroom Forest Y disputed | https://steamah.com/subnautica-all-cuddlefish-eggs-guide/ |
| Time Capsules | up to 40 | pre-set slots in 10 biomes | content served by a server | Time_Capsule |

_source: P1 and P2 research results (Ref column pages under https://subnautica.fandom.com/wiki/ ; https://mapgenie.io/subnautica/maps/world for marker counts, counts only, no coordinates) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Late-game totals:

| Category | Expected total | Located | Gaps | Source |
|---|---|---|---|---|
| Sanctuary Caches | 3 | 3 named | Dunes and Deep Sparse Reef coordinates not read | Sanctuary_Caches |

_source: P1 and P2 research results (https://subnautica.fandom.com/wiki/Sanctuary_Caches) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

Story-tier totals:

| Category | Expected total | Located | Gaps | Source |
|---|---|---|---|---|
| Degasi bases | 3 sites (5 structures) | 3/3 with coordinates | none | Degasi_Seabases |
| PDAs / Data terminals | MapGenie 53 / 19 | Aurora 16 and Degasi 16 with coordinates | the rest unlocated | Aurora, Degasi_Seabases |
| Purple Tablets | 8 named | 8 locations named | Mountain Island count conflict (3 vs 2) | Purple_Tablet, Mountain_Island |
| Blue / Orange Tablets | 1 each | 1 each | second Blue Tablet is crafted | Blue_Tablet, Orange_Tablet |
| Ion Cubes | not enumerated | QEP 3, DRF 2, PCF aquarium 2 plus a renewable deposit, ATP pyramid | [location inventory incomplete] | Quarantine_Enforcement_Platform |

_source: P1 and P2 research results (Ref column pages under https://subnautica.fandom.com/wiki/ ; https://mapgenie.io/subnautica/maps/world for marker counts, counts only, no coordinates) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

> **Cross-system dependency** -- see `dependencies.md` DEP-002.

> **Cross-system dependency** -- see `dependencies.md` DEP-010.

> **Cross-system dependency** -- see `dependencies.md` DEP-012.

> **Cross-system dependency** -- see `dependencies.md` DEP-013.

> **Cross-system dependency** -- see `dependencies.md` DEP-015.

> **Cross-system dependency** -- see `dependencies.md` DEP-017.

> **Cross-system dependency** -- see `dependencies.md` DEP-018.

> **Cross-system dependency** -- see `dependencies.md` DEP-019.

> **Cross-system dependency** -- see `dependencies.md` DEP-020.

> **Cross-system dependency** -- see `dependencies.md` DEP-022.

> **Cross-system dependency** -- see `dependencies.md` DEP-023.

> **Cross-system dependency** -- see `dependencies.md` DEP-025.
