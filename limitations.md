# Subnautica -- Limitations & Blocked Sources

Sources I found that look useful but couldn't fully fetch -- paywalls, Cloudflare, age gates, video-only content, etc. URLs preserved so the player (or another contributor) can open them in a real browser.

## How to read this file
- Each entry: topic, URL, block type, what I could glean, best alternative I did get to.
- Each per-topic file (in `puzzles/`, `optional_zones/`, `items/`, `sections/`) may also list its own blocked sources at the bottom.
- This file is the catch-all for sources that didn't fit a specific topic, plus the log of unresolved conflicts between sources.

## Block types
- **paywall** -- content gated behind a subscription or article limit
- **cloudflare** -- Cloudflare bot challenge / 403 / 503 from WebFetch
- **video-only** -- YouTube or other video where the answer is shown visually; no readable text equivalent
- **age-gate** -- content blocked behind age verification
- **cookie-wall** -- popup or consent flow that broke the fetch
- **search-snippet-only** -- search engine returned a snippet but the page itself wasn't reachable
- **dead-link** -- URL was in another source but no longer resolves
- **robots-restriction** -- the external research runtime reports a robots access restriction
- **terms-restriction** -- a stated retrieval restriction was reported; preserve the actual evidence
- **javascript-dependent** -- useful content requires page execution the available tool did not perform
- **login-required** -- a signed-in session is required
- **access-not-checked** -- no content/access check was performed; never call this robots-blocked

## Companion tools

### subnauticamap.io -- Subnautica (2018) map (candidate, opened 2026-10-19)
- Name/URL: https://subnauticamap.io/
- Apparent coverage: layers for wrecks, lifepods, abandoned bases, alien sites, the Aurora, geysers, creature spawns and points of interest; shows coordinates (x, z); a Subnautica / Below Zero switch. Custom markers are premium.
- Reason not read in full: JavaScript map; the browser fetch verdict was "thin" and returned only UI labels, no marker data. Access-check result: opened with a headless browser, thin. Check date: 2026-10-19. A 2019 Reddit FAQ also links the same address as the "interactive map".
- Discrepancy: a plain-fetch summarizer labelled it "Below Zero", but the default layers are original-Subnautica content. Use it with the game switch set to Subnautica.
- Use: open it in a browser as a location fallback; warning -- a map may reveal wider spoilers than the player's tiers allow.

### MapGenie Subnautica map (opened 2026-10-19)
- Name/URL: https://mapgenie.io/subnautica/maps/world
- Apparent coverage (counts only, not located items): Abandoned Base 5, Alien Structure 23, Cave Entrance 4, Lifepod 10, Point of Interest 6, Thermal Activity 42, Transition 26, Wreck 24, Data Box 49, Electronics 10, Fragment 77, Upgrade Module 3, Data Terminal 19, PDA 53, Egg 5, Creature 34. Progress tracker needs a login; presets are Pro; a separate Caves map tab exists.
- Reason not read in full: individual markers were not readable. Access-check result: opened, verdict ok for the category list only. Check date: 2026-10-19.
- Use: same as above; same spoiler warning.

### Other candidates (found, not opened)
- Wikily maps (https://wikily.gg/nl/subnautica/maps/ and /tr/) -- found in search only; Dutch and Turkish.
- 3DJuegos article reviewing the MapGenie map -- found in search only (Spanish, unverified).
- Reddit spoiler-free resource map https://www.reddit.com/r/subnautica/comments/8419j5/ -- linked from a FAQ, not opened.
- Old Fandom "Mapping Subnautica" page https://subnautica.wikia.com/wiki/Mapping_Subnautica -- linked, not opened.
- SteamDB (https://steamdb.info/app/264710/stats/) was opened by this ingestion session on 2026-10-19 through the browser fetch tool (plain fetch gave 403) and gave the achievement list.

Discovery limit: not an exhaustive survey. Wrong-game maps (Subnautica 2, Below Zero) were excluded.

## Entries (sources found but not read)

| Source | URL | Block type | What it would fill | Alternative used |
|---|---|---|---|---|
| Fandom Cuddlefish page | https://subnautica.fandom.com/wiki/Cuddlefish | cloudflare (403) | egg locations, hatching | steamah.com eggs guide |
| Fandom pages for two alien keys | URLs in `puzzles/alien_doors.md` Sources | fetch refused by the P1 run's permission system, not retried | key unlock chains | P2 read both pages (R9, R10) |
| speedrun.com Any% beginner guide | https://www.speedrun.com/subnautica/guide/ecb6l | 403 / timeout | routes (video/speedrun class) | one 2017 forum route |
| speedrun.com 100% routing | https://www.speedrun.com/subnautica/guides/mnmmc | access-not-checked (budget) | 100% route | none |
| PCGamesN speedrun article | https://www.pcgamesn.com/subnautica/subnautica-speedrun | cloudflare (403) | route, runner | none |
| Wikipedia Subnautica | https://en.wikipedia.org/wiki/Subnautica | search-snippet-only | console release dates | none (console dates unverified) |
| Gamepressure | https://www.gamepressure.com/games/movie.asp?ID=28182 | search-snippet-only | release dates incl. an unverified Switch 2 date (2026-02-17) | none |
| Steam fragment/Prawn thread | https://steamcommunity.com/app/264710/discussions/0/2860219962093351023 | search-snippet-only | whether Prawn fragments are fixed | see the Prawn Suit conflict below |
| Steam threads on a late story event | https://steamcommunity.com/app/264710/discussions/0/1760230157502898443 ; https://steamcommunity.com/app/264710/discussions/0/4206994473250694017 | search-snippet-only | settle that event's contradiction | none |
| SegmentNext eggs guide | https://segmentnext.com/2018/02/01/subnautica-eggs-guide | dead-link (404, 2026-12-15) | egg inventory | steamah.com |
| Reddit thread (same as ref 27) | https://www.reddit.com/r/subnautica/comments/1dxwfr9/is_always_the_same_map/ | read via RSS, 24 comments, coverage unknown | full thread | what was read |
| YouTube deep-zone walkthrough (16:07) | https://www.youtube.com/watch?v=kQWfLWNMauc | video-only (page loaded, no transcript) | entrance choice, localization views | none |
| YouTube deep-zone walkthrough (8:50) | https://www.youtube.com/watch?v=0993R4lT-Ic | video-only | vehicle setup | none |
| YouTube deep-zone walkthrough, part 16 | https://www.youtube.com/watch?v=FtPCpy3W1Gc | search-snippet-only | Cyclops with a docked Prawn through the Trench | none |
| YouTube full-game runs | https://www.youtube.com/watch?v=GVN0Mpq6eEA ; https://www.youtube.com/watch?v=Y8rLKJIV7KE ; https://www.youtube.com/watch?v=zUXbPe_6xBw ; https://www.youtube.com/watch?v=FhtYbs_S-2A | video-only | visual biome checks | none |
| Steam threads: stuck vehicles, depth modules, depth charts, exploring and beacons, late-game items (about 25 threads) | https://steamcommunity.com/app/264710/discussions/0/3105773861167415253 (depth modules) and others listed in the P2 result | search-snippet-only | soft-lock fixes; Prawn depth-module recipes; two non-English threads (Italian, Traditional Chinese) | none |
| Fandom pages not opened (several cave sub-zones, base modules and late-game pages) | https://subnautica.fandom.com/wiki/ | access-not-checked (time budget) | cave gate lists, per-wreck contents, resource totals | none |
| ConsolePulse biome ranges | https://consolepulse.com/multiplatform/guides/subnautica-all-biomes-explained | search-snippet-only | another biome-depth contradiction source | none |
| Reddit snapshot (depth) | https://reddit.sentinel-team.org/posts/1pu2egm/snapshots/2025-12-23T23%3A00%3A12.64379Z | search-snippet-only | upgraded Cyclops depth | none |
| Spam or auto-generated "map" pages (flexhr.com, washingtonian.com, thinkvermont.com, heartlight.org, iimu.ac.in, littlecocalico.com) | not recommended | judged unreliable from the snippet | nothing | none |
| Nexus randomizer mod | https://www.nexusmods.com/subnautica/mods/764?tab=logs | not vanilla | n/a | ignore for vanilla |

Fandom Version History (https://subnautica.fandom.com/wiki/Version_History) returned 404 on 2026-10-19. On the first reads WebFetch got HTTP 402 from Fandom and 403 from Wikily; the headless browser read both. The browser fetch of Cuddlefish hit a Cloudflare block.

## Conflicts between sources (unresolved)

| Topic | Values | Where used in the corpus |
|---|---|---|
| Biome depth ranges | Fandom biome table vs Fandom biome pages vs Wikily seabed floors vs Russian wiki, e.g. Dunes 65-530 / 190-435 / 160-400 m; Crash Zone 0-550 or 0-560 / 203-478 / 0-370; Grand Reef 90-570 / 90-620 / 231-486 / 175-500; deeper zones: see their own files. Practical meaning: use vehicle crush depths and the player's gauge. | every `nav/<zone>.md` depth row |
| Mountain Island height | 0-155 m above sea level (island page) vs 110 m (Mountains page) | `nav/mountain_island.md` |
| Aurora heading | bow north, stern south (Fandom) vs front north-east, back south-west (2017 forum post) | `nav/crash_zone.md` |
| Large Wreck total | 22 (tally of the biome table) / 23 (wiki text) / 24 (MapGenie) / `goto wreck(1-21)` (wiki infobox); a Sparse Reef wreck is on the biome page but not in the table | `optional_zones/wrecks_and_lifepods.md` |
| Destroyed Lifepods | 9 in the biome table vs 10 MapGenie markers (likely includes Lifepod 5) | `optional_zones/wrecks_and_lifepods.md` |
| Late-game cache counts | the source text and its table disagree | `puzzles/alien_doors.md` |
| Respawn rule | "back to the lifepod" (one Steam reply) vs the last Seabase visited (Fandom, two other replies) | `mechanics.md` |
| Console and achievements | English wiki: console use permanently disables achievements unless you quit without saving; Russian wiki: turning the console off allows achievements again. Creative-mode rule unverified. | `mechanics.md` |
| Three discovery achievements and PDAs | Russian wiki: pick up all PDAs; English wiki and SteamDB: just find the base | `achievements.md` |
| A late story event | sources disagree on a timing workaround | `sections/missables.md` |
| Prawn Suit fragments | P1 and Fandom: outside the Aurora there are not enough to finish; a P2 locks row suggests "or 3 outside wrecks" (3 is below the 4 needed) | `items/blueprint_sources.md` |
| Cyclops in the Blood Kelp Trench | Fandom: unsuitable for the Cyclops; a video title shows a Cyclops with a docked Prawn Suit entering there (not opened) | `nav/blood_kelp_zone.md` |
| Aurora radiation clearing time | about three in-game days (P1) vs three days and ten hours (P2) | `puzzles/aurora_keypads_and_drive_core.md` |
| Cuddlefish egg (NE Mushroom Forest) | Y coordinate -266 vs -226 | `optional_zones/cuddlefish_eggs_and_time_capsules.md` |
| Prawn Suit base crush depth | Fandom 900 m vs a search-snippet claim of 400 m (thread not opened) | `items/upgrades.md` |

Reliability note: the P2 result's self-check admits the source-diversity floor was not met for any fact and no video was transcribed; the P1 result says the same for any single topic. Neither result's citations could be re-checked against the pages in this session beyond SteamDB and the Steam stats page. P2 used `R<n>` reference labels, so the citation receipt tool counted its 214 facts as count-only; page references were resolved by hand from its list.

## Always-blocked categories

Blueprint-fragment placement is randomized per save for generic fragment slots; data boxes are fixed (player claims, not datamined). Researchers should record which locations are fixed versus randomized rather than assuming either. Video-only content (YouTube, speedruns) could not be transcribed in either research pass.
