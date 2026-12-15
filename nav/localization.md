# Localization toolkit -- Subnautica

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

The persona reads this file when CHECKPOINT.md's `player_position.confidence < high`. It tells the persona how to ask the player where they are, and how to map their answer to a `current_zone` in `architecture.md`.

The game has no in-game world map. Players locate themselves with the depth gauge, water colour, plants, wrecks, the Aurora (visible from nearly anywhere on the surface), Beacons they placed, and the PDA's radio markers. Classified `hybrid` (landmark-led) at P1.

## Landmark -> zone resolution

| Zone-id | Distinctive landmarks | Disambiguation | tier |
|---|---|---|---|
| Z-SS | Lifepod 5 (orange pod), Coral Tube formations and bright reefs, 0-80 m, sandstone and limestone outcrops, Lava Geysers north and south | Kelp (Creepvine) means the Kelp Forest, not the Shallows; a second Safe Shallows lies west by the Dunes | none |
| Z-KF | Tall Creepvines with glowing seed clusters at night, green-tinted water, Metal Salvage piles, 0-160 m | Dense Kelp Forest has darker green water; a small Kelp Forest sits inside the Safe Shallows | none |
| Z-GP | Red Blood Grass carpet over sand, tall pillar-like rock columns, 40-200 m | Sparse Reef is also flat but green-blue with no red grass | none |
| Z-CZ | The Aurora wreck (about 1,280 m long), Metal Salvage and debris, murky brown water, big sand dunes and deep trenches | Bulb Zone meets it near the Aurora's bow; Crash Zone is brown and sparse, Bulb Zone is blue with bushes | progression |
| Z-MF-NW / Z-MF-NE | Towering Tree Mushrooms, many flora types, 50-250 m | NE forest is next to the Aurora front; NW forest next to the Dunes | progression |
| Z-BZ | Bulb Bushes, blue-purple flora, deep blue haze, small crevices in sandy dunes, 140-540 m | Old name "Koosh Zone"; Chinese wiki says "Kooshes" [translated from: zh] | progression |
| Z-MT | Barren rock ranges, brown algae, black smokers with Magnetite, huge boulders, the fogged Mountain Island on the western edge | Mountain Island is part of a continental shelf; the Floating Island is not | progression |
| Z-MI | Fog-hidden island, a beach with a large door (QEP upper entrance), a tower-like pillar | The Floating Island is also fogged; the island with a tower is the Mountain Island | story |
| Z-FI | An island held up by Ancient Floaters, jungle with exclusive edible plants, a half-buried Degasi base, two peak observatories | Same fog trick as the Mountain Island; look for abandoned base pieces | story |
| Z-UI | About 18 rock islands floating above the seabed, Ancient Floaters, Lava Geysers on the seabed | Mountains have large rock too but it is grounded | progression |
| Z-DN | Wide sandy plains, stair-like terraces, a sinkhole with four Sea Crowns, a meteor crater, murky even by day | The Crash Zone is also murky and sandy but has Aurora debris | progression |
| Z-SR | Green mounds with Table Coral, bioluminescent fissures with Eye Stalks, spire clusters, blue-green fog, low biodiversity | Confused with Grassy Plateaus; this one has no red grass | progression |
| Z-STP | A big mound with a long tunnel, Membrain Trees and Deep Shrooms in the tunnel, Wreck 7 | The Grand Reef also has Sea Treaders and Membrain Trees | progression |
| Z-CF | Tall rock spikes, rippling hills, Lifepod 7 wreck | Resembles the older Grand Reef spikes; terrain texture equals Sea Treader's Path | progression |
| Z-GR | Luminous Anchor Pods, Membrain Trees, dark water, thermal-vent clusters, 90-620 m | The Floating Island can be used as a landmark; Deep Grand Reef below adds Crabsquids | progression |
| Z-BKT / Z-BKN | Pale giant Bloodvines with Blood Oil pustules, near-black water, Deep Shrooms | The Trench is a narrow deep gash; the Northern half is broader | progression |
| Z-JC | Huge translucent purple Jellyshrooms, stalactites and stalagmites, Degasi Base 2 | Blood Kelp Zone ambient sound is reused here; look for the purple caps | story |
| Z-LR | Green-tinted brine pools and streams, giant skeletons (Gargantuan Fossil in Bone Fields, Sea Dragon skeleton in Junction), ghost trees with glowing tips, near-freezing water | Tree Cove has blue harmless brine and a glowing Giant Cove Tree | late-game |
| Z-ILZ | Red fog, arching walls of hardened lava, steaming lava falls, reaper skeletons, Lava Castle, 49-51 C | Lava Lakes below are brighter orange with open lava pools | late-game |
| Z-LL / Z-PCF | A huge molten lake, obsidian pillars, bright orange fog, five Sonic Deterrent cubes, the PCF, up to 71 C | Inside the PCF aquarium looks like the Grand Reef | story |
| Z-CE | A cliff wall dropping with no resources or plants, depth readings far beyond 600 m | If resources vanish and the wall continues, you are at the world edge | none |

_source: P2 research result (Fandom biome pages under https://subnautica.fandom.com/wiki/ : Safe_Shallows, Kelp_Forest, Grassy_Plateaus, Crash_Zone, Mushroom_Forest, Bulb_Zone, Mountains, Mountain_Island, Floating_Island, Underwater_Islands, Dunes, Sparse_Reef, Sea_Treader's_Path, Crag_Field, Grand_Reef, Blood_Kelp_Zone, Jellyshroom_Cave, Lost_River, Inactive_Lava_Zone, Lava_Lakes ; https://zh.moegirl.org.cn/%E6%B7%B1%E6%B5%B7%E8%BF%B7%E8%88%AA) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

Landmark pairs that look alike: Floating Island vs Mountain Island (both fogged; the PDA "spyglass" lights the real clouds in daytime from the surface); Lifepod 5 vs Destroyed Lifepods (only Lifepod 5 has a Fabricator and power, and it always sits in the Safe Shallows); Aurora vs Sunbeam (the Aurora is an enterable wreck, the Sunbeam leaves no wreck); the four alien bases (the QEP is a tower on Mountain Island, the Thermal Plant is inside the Lava Castle, the Disease Research Facility hangs on cables in a flooded cave, the PCF sits in the Lava Lakes); the three Degasi bases (Floating Island above sea level, Jellyshroom Cave, Deep Grand Reef).

_source: P2 research result (https://subnautica.fandom.com/wiki/Mountain_Island ; Lifepod_5 ; Sunbeam ; Degasi_Seabases) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

Direction hints from P2: the Aurora lies east, the Floating Island south-west and the Mountain Island north-east of it. Sources disagree on the Aurora's heading, so do not rely on compass directions.

_source: P2 research result (https://subnautica.fandom.com/wiki/Aurora ; Floating_Island ; Mountain_Island ; https://forums.unknownworlds.com/discussion/comment/2357724) 2026-10-19 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]

## Ask-the-player prompts

When `confidence < high` and the player asks a nav-class question, ask one of these before answering. Pick the prompt that fits what the player has volunteered.

1. What number does your depth gauge show? (0-80 Shallows; 80-160 Kelp/Grassy; about 200 deepens; 500+ Dunes/Blood Kelp/Grand Reef.)
2. What colour is the water: bright blue-green, green with kelp, murky brown, deep blue or near-black?
3. What is on the seafloor: red grass, bare sand, towering mushrooms, bulb bushes, purple jellyshrooms or pale bloodvines?
4. Can you see the Aurora on the horizon from the surface? Do you see the torn front or the thruster end?
5. Which Beacon did you last place, and in which direction was it? Do any Beacons on your PDA list sound familiar?
6. Is there rock overhead (cave) or open water above you?
7. Can you hear a Geiger counter? Is the HUD radiation warning on?
8. What are you riding: nothing, Seamoth (which depth module), Prawn Suit, or Cyclops? What is the crush-depth warning?
9. Which base or vehicle did you last enter (that is where you respawn)? When did you last save?
10. Which radio or PDA marker were you following (a Lifepod signal or another marker)?
11. Can you see a fogged island or a floating rock formation?
12. Fallback: roughly which stage are you in? If you are not sure, what was the last message or radio call you heard?

Match the response against the table above to resolve `current_zone`. If more than one landmark could match, ask one disambiguating follow-up -- don't guess.

## Map-element prompts (hybrid)

Players can read exact coordinates from the console and use an online map; the community does this. Treat a player-supplied coordinate as high-confidence position and match it to the nearest zone in `nav/<zone>.md` coordinates. Companion map tools are listed in `limitations.md` (they may show wider spoilers than the player's tiers allow).

_source: P1 research result (https://www.reddit.com/r/subnautica/comments/1dxwfr9/is_always_the_same_map/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

## Late-game prompts (ask only at puzzle tier 2 or higher)

Extra questions for the deepest zones:

1. Does your depth gauge read 900 or more? That means the Lost River or a lava zone.
2. Is the water a green glow or red fog?
3. Is there bone or lava on the seafloor?
4. Is there a brine pool underfoot or a glowing river? Do you see a giant skeleton?
5. Does it feel hot (damage over time)?
6. Do you see a purple or green alien symbol, a forcefield, or an arch with a pedestal? What colour is the tablet if you hold one?

_source: P2 research result (localization toolkit prompts; Fandom pages Lost_River, Inactive_Lava_Zone, Lava_Lakes, Alien_Arches under https://subnautica.fandom.com/wiki/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

## Story-tier prompts (ask only at puzzle tier 3)

1. Which radio marker were you following: the Sunbeam coordinates?
2. Which Degasi base have you found so far (floating island, jellyshroom cave, deep reef)?

_source: P2 research result (localization toolkit prompts; Fandom pages Sunbeam, Degasi_Seabases under https://subnautica.fandom.com/wiki/) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

> **Cross-system dependency** -- see `dependencies.md` DEP-026.
