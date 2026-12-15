# Subnautica -- Achievements

**status:** research-integrated
**last_reconciled:** 2026-12-15
**stub_source:** Steam (names via Gamesplanet Steam listing aggregator at Stage 0; confirmed on SteamDB 2026-10-19)
**stub_fetched:** 2026-10-19
**stub_count:** 17
**live_recount:** 2026-10-19 -- SteamDB lists 17 achievements, all hidden, all 17 names match; the Steam stats page itself shows "17 hidden achievements" (names not shown there). Receipt: `research_briefs/achievement_completeness_check.md`.
**coverage:** 17 stubs / 17 resolved / 0 deferred / 0 unreachable

## Why this file exists

The corpus's single source of truth for "what achievements does this game have, and what do I need to do for each one." All 17 achievements are hidden on Steam, so every heading is a spoiler: the reader gates the whole entry by the tiers below. Console commands permanently disable achievements for that save (a Russian wiki claims turning the console off allows them again; see `limitations.md`). Using the Creative mode rule is unverified.

Trigger text is paraphrased; names and API names are lookup keys. Detailed triggers live in the `vector-binding` files; each of those claims carries the `achievement:` overlay.

## Progression

### Getting Your Feet Wet
- **id:** DiveForTheVeryFirstTime
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Leave Lifepod 5 and enter the water for the first time.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none
- **vector-binding:** `nav/safe_shallows.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Achievements ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/safe_shallows.md`)
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **status:** research-integrated

### Settling in for the Long Haul
- **id:** BuildBase
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Build a habitat with the Habitat Builder; the Russian wiki says a corridor plus a hatch.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Habitat Builder blueprint (given at start)
- **vector-binding:** `items/support_items.md` Achievement triggers
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Seabases_(Subnautica) ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `items/support_items.md`)
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **status:** research-integrated

### Personal Propulsion
- **id:** BuildSeamoth
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Build a Seamoth at a Mobile Vehicle Bay.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** 3 Seamoth fragments; Mobile Vehicle Bay
- **vector-binding:** `items/support_items.md`, `items/blueprint_sources.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Seamoth ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `items/support_items.md`)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **status:** research-integrated

### Ancient Technologies
- **id:** FindPrecursorGun
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Find the Quarantine Enforcement Platform on Mountain Island.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (the moonpool entrance needs no tablet)
- **vector-binding:** `nav/mountain_island.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Quarantine_Enforcement_Platform ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/mountain_island.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **status:** research-integrated

### Thermal Activity
- **id:** FindPrecursorLavaCastleFacility
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Find an alien facility in the Lava Castle.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** about 1182 m depth (Prawn Suit MK1 or Cyclops MK2 or better)
- **vector-binding:** `nav/inactive_lava_zone.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Alien_Thermal_Plant ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/inactive_lava_zone.md`)
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game
- **status:** research-integrated

### Fourteen Thousand Leagues Under the Sea
- **id:** FindPrecursorPrisonFacility
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Find and enter the Primary Containment Facility.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** an alien facility in the Lava Castle (Blue Tablet); Prawn Suit MK2 or Cyclops MK3 depth
- **vector-binding:** `nav/lava_lakes.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Primary_Containment_Facility ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/lava_lakes.md`)
- **enemy-tier:** 2
- **puzzle-tier:** 3
- **spoiler:** story
- **status:** research-integrated

### Optimal Health
- **id:** CureInfection
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Cure the infection with the Hatching Enzymes at the Incubator and sit through the healing cutscene.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** the Primary Containment Facility site; second Blue Tablet; the five enzyme ingredients
- **vector-binding:** `puzzles/final_sequence.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Hatching_Enzymes ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `puzzles/final_sequence.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **status:** research-integrated

### Go Among the Stars
- **id:** LaunchRocket
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** Launch the Neptune Escape Rocket.
- **missable:** no
- **ponr-window:** n/a (play continues after the credits)
- **prereqs:** the cure; QEP disabled; Neptune built with 5 of 6 subsystems active
- **vector-binding:** `puzzles/final_sequence.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Neptune_Escape_Rocket ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `puzzles/final_sequence.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **status:** research-integrated

## Discovery

Boundary note: these are optional actions or sites the player may never reach, so they sit in the residual bucket rather than progression (maintainer classification, 2026-10-19).

### Extinction Event Avoided
- **id:** RepairAuroraReactor
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Repair all 11 Drive Core breaches in the Aurora with the Repair Tool.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** detonation (about Day 4); Radiation Suit; Fire Extinguisher; code 1454 or the alternate route
- **vector-binding:** `puzzles/aurora_keypads_and_drive_core.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Aurora ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `puzzles/aurora_keypads_and_drive_core.md`)
- **enemy-tier:** 0
- **puzzle-tier:** 1
- **spoiler:** progression
- **status:** research-integrated

### Seaside Living with an Ocean View
- **id:** FindDegasiFloatingIslandsBase
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Find the Degasi base on the Floating Island.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none
- **vector-binding:** `nav/floating_island.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Degasi_Seabases ; https://steamdb.info/app/264710/stats/ ; https://subnautica.fandom.com/ru/wiki/Достижения) 2026-10-19 (the achievement's own claim in `nav/floating_island.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **notes:** The Russian wiki adds that all PDAs must be picked up; the English wiki and SteamDB say only to find the base. Contested.
- **status:** research-integrated

### Follow the Degasi
- **id:** FindDegasiJellyshroomCavesBase
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Find the Degasi base in the Jellyshroom Cave.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** about 276 m depth; a way into the cave (a Cyclops cannot fit)
- **vector-binding:** `nav/jellyshroom_cave.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Degasi_Seabases ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/jellyshroom_cave.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **notes:** Same PDA caveat as above.
- **status:** research-integrated

### Seamonsters
- **id:** FindDegasiDeepGrandReefBase
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Find the Degasi base in the Deep Grand Reef.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** about 509 m depth
- **vector-binding:** `nav/grand_reef.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Degasi_Seabases ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/grand_reef.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **notes:** A hatch on the second level can stick; save and reload fixes it.
- **status:** research-integrated

### Follow the Lost River
- **id:** FindPrecursorLostRiverFacility
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Find the alien facility in the Lost River.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** about 814 m depth
- **vector-binding:** `nav/lost_river.md` Achievement trigger
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Disease_Research_Facility ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `nav/lost_river.md`)
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game
- **status:** research-integrated

### 40-foot Sub For One
- **id:** BuildCyclops
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Build a Cyclops.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** 9 fragments (3 Hull, 3 Engine, 3 Bridge)
- **vector-binding:** `items/support_items.md`, `items/blueprint_sources.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Cyclops ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `items/support_items.md`)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **status:** research-integrated

### Ordered the Prawn
- **id:** BuildExosuit
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Build a Prawn Suit.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** 4 fragments (Aurora Prawn Bay); Radiation Suit; Repair Tool; available after the detonation
- **vector-binding:** `items/support_items.md`, `items/blueprint_sources.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Prawn_Suit_(Subnautica) ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `items/support_items.md`)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **status:** research-integrated

### Leave Only Time Capsules
- **id:** DeployTimeCapsule
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Create and deploy a time capsule from the Neptune cockpit console.
- **missable:** no
- **ponr-window:** n/a (repeatable after the credits)
- **prereqs:** the full endgame (cure, QEP disabled, Neptune built); at least one message, screenshot or item
- **vector-binding:** `puzzles/final_sequence.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Time_Capsule ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `puzzles/final_sequence.md`)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **notes:** P1 left the trigger moment unverified; SteamDB's description says deploy, which supports firing on deployment.
- **status:** research-integrated

### "Man's Best Friend"
- **id:** HatchCutefish
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Hatch a Cuddlefish egg in an Alien Containment and release the Cuddlefish.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Alien Containment blueprint (data box); one of 5 eggs
- **vector-binding:** `optional_zones/cuddlefish_eggs_and_time_capsules.md`
- **source:** P1 research result with SteamDB list (https://subnautica.fandom.com/wiki/Data_Boxes ; https://steamdb.info/app/264710/stats/) 2026-10-19 (the achievement's own claim in `optional_zones/cuddlefish_eggs_and_time_capsules.md`)
- **enemy-tier:** 0
- **puzzle-tier:** 1
- **spoiler:** progression
- **status:** research-integrated

## Genre vocabulary

No corpus-specific genre values.

## Sources

- https://steamcommunity.com/stats/264710/achievements (canonical stats page; shows count 17 and all hidden; fetched 2026-10-19)
- https://steamdb.info/app/264710/stats/ (names, API names, descriptions, unlock rates; fetched 2026-10-19 via browser fetch)
- https://us.gamesplanet.com/community/subnautica-steam-key--5416-1/achievements (Stage 0 names)
- https://subnautica.fandom.com/wiki/Achievements
- Platform note: a PlayStation list of 18 trophies including a Platinum was reported at Stage 0 and is not verified.
