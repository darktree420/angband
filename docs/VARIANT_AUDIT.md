# Angband variant architecture and feature audit

Date: 2026-11-29 | Status: preliminary source/documentation audit, not a build or playtest
Related: [GAME_DESIGN.md](../GAME_DESIGN.md), milestone M0

## Executive recommendation

Evaluate PWMAngband first as the shared engine candidate. It already separates server/client/common code, has actor-specific network command handling, wilderness coordinates, configurable towns and dungeon definitions. Keep the existing vanilla and Android forks unchanged while evaluating it. FAangband 2.x is the strongest fallback for a modern single-player wilderness engine with existing Angbandroid integration. Use FrogComposband, TomeNET, NPPAngband and Tangaria as targeted feature references rather than attempting a wholesale merge of incompatible forks.

This is a recommendation for a prototype, not a final engine selection. PWMAngband's real-time simulation, offline hosting, Android support, persistence semantics, licensing and refactor costs need validation. No code was compiled, executed, copied or ported in this audit.

## Source-backed findings

| Project | Evidence / useful feature | Remaining gap |
|---|---|---|
| Vanilla fork | Existing persistent-level option and serialized chunk list; mature parsers/effects; single-player energy loop | Multi-actor/session architecture, coordinate world, procedural cities |
| PWMAngband | Client/server/common split, player-specific commands, worldpos, wilderness/town/dungeon data, dragon breeds, innate attacks, level-gated traits | Fixed world layout, bespoke procedural generation, offline/turn pacing and Android verification |
| FAangband 2.x | Modern Angband 4.2 heritage; explicit world graph, wilderness maps, towns, day/night, dungeon guardians and recall points | Multiplayer and dynamic settlement generation |
| FrogComposband | Usage-based weapon, spell, riding, martial arts and dual-wield proficiency, race-dependent bodies, monster evolution, town quests and discovered-town travel | Older divergent core; generalized event-driven skills and multiplayer |
| TomeNET | Multiplayer, skill allocations, mimicry, challenge events, tailored reward items | Historical behavior-driven loot and local offline game not demonstrated |
| Tangaria | PWMAngband derivative, co-op, houses/trading, time bubbles, account progression, timed descent mode | Escape-based crumbling ruins, intended solo pacing and procedural world not demonstrated |
| NPPAngband | Guild quests, fame, reward choices; existing Android variant | Repeatable prestige, world-derived quest generation, adaptive recognition |
| MAngband | Existing networked desktop/Android clients and SDL build precedent | Modern content and actual Android compatibility with PWMAngband not established |
| Unangband / ToME 2 | Branching travel, terrain interactions, old skill-oriented game design | Legacy architecture; design reference only at this stage |

Unverified does not mean absent. The table identifies findings, not a comprehensive inventory.

## Direct source inspection

### Current engine: avoid discarding existing persistence

- [generate.c](https://github.com/darktree420/angband/blob/master/src/generate.c#L1392) handles the birth_levels_persist option and stored chunks.
- [save.c](https://github.com/darktree420/angband/blob/master/src/save.c#L1009) serializes chunk_list entries, including terrain, objects, monsters, traps and extra persistent-level metadata.
- [game-world.c](https://github.com/darktree420/angband/blob/master/src/game-world.c#L1016) uses the global player for energy/monster sequencing.
- [ui-map.c](https://github.com/darktree420/angband/blob/master/src/ui-map.c#L282) selects the default player glyph rather than a shape-specific visual.
- [Upstream internals](https://angband.readthedocs.io/en/stable/hacking/how-it-works.html), [persistent birth option](https://angband.readthedocs.io/en/stable/option.html).

Implication: existing chunk serialization is a strong persistence reference. It is not yet coordinate-keyed world persistence, and its scalability and compatibility with our custom content are untested.

### PWMAngband

- [Source tree](https://github.com/draconisPW/PWMAngband/tree/master/src) contains client, server, common and android directories; Android directory existence is not proof of a working APK.
- [worldpos](https://github.com/draconisPW/PWMAngband/blob/master/src/common/z-type.h#L51): wilderness grid plus depth. Add instance/region IDs if needed for separate expeditions or multiple dungeons at one coordinate.
- [Receive_walk](https://github.com/draconisPW/PWMAngband/blob/master/src/server/netserver.c#L3849): resolves a connection to its player, calls do_cmd_walk(p, dir), and may queue the command. Strong existing actor-specific input foundation.
- [game-world.c](https://github.com/draconisPW/PWMAngband/blob/master/src/server/game-world.c#L1123): player-specific processing with time_factor and chunk lookup. Multiple-player real-time behavior is different from single-player wait-for-input; evaluate offline pause and input scheduling.
- [Game data](https://github.com/draconisPW/PWMAngband/tree/master/lib/gamedata): town.txt, wild_info.txt, wild_feat.txt, dungeon.txt, dragon_breed.txt, p_race.txt, class.txt, body.txt, store.txt, quest.txt, visuals.txt and familiar Angband files.
- [town.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/town.txt): fixed named towns with coordinates. [wild_info.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/wild_info.txt): fixed map using biome symbols, radius 43 in inspected version.
- [dungeon.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/dungeon.txt): coordinates, depth range, maximum entry level, terrain probabilities, monster rules and stair settings. [list-dungeon-flags.h](https://github.com/draconisPW/PWMAngband/blob/master/src/server/list-dungeon-flags.h): labyrinth, cavern, no doors, environmental streams, fast spawn and static dungeon town flags. A useful substrate for difficulty modifiers, not a finished difficulty selector.
- [dragon_breed.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/dragon_breed.txt): names, commonness, XP factor and immunity flag. [p_race.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/p_race.txt#L428): actual Dragon race with permanent shape flag and claw/bite/crush definitions. File documents level-gated racial shapes and traits. Inspect renderer and polymorph mechanics next; do not claim these guarantee the desired dynamic graphics.
- [list-stats.h](https://github.com/draconisPW/PWMAngband/blob/master/src/common/list-stats.h): five attributes, so six-stat expansion remains work.
- [quest.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/quest.txt): two fixed quests in inspected file, not evidence of a dynamic guild system.
- [Release history](https://github.com/draconisPW/PWMAngband/releases) and [wilderness introduction](https://angband.live/forums/forum/angband/variants/8504-pwmangband-1-1-12-released).

### Android

- [Our README](https://github.com/darktree420/angbandroid/blob/master/README.md) identifies 4.2.4 plus variants; installed help showed 4.2.3. Exact native source match remains unresolved.
- [app/build.gradle](https://github.com/darktree420/angbandroid/blob/master/app/build.gradle): compile/target SDK 34, min SDK 22, NDK 21.0.6113669, CMake 3.10.2, application ID org.rephial.xyangband, version 1.38.2 in inspected fork. A separate app ID is advisable for side-by-side testing.
- [CMakeLists.txt](https://github.com/darktree420/angbandroid/blob/master/app/src/main/cpp/CMakeLists.txt) builds loader plus Angband, FAangband, FrogComposband, three NPP revisions, Sil-Q, ZAngband, ToME 2.3x and Unangband subdirectories. Existing native plugin architecture is a valuable integration starting point. PWMAngband is not listed there.
- README documents profile-specific keymaps, floating buttons, adjustable opacity, movable minimap and special commands. Keep these features.
- [MAngband downloads](https://mangband.org/downloads) and [Android build notes mirror](https://github-wiki-see.page/m/mangband/mangband/wiki/Android) establish Android/SDL precedent, not drop-in compatibility with the PWM protocol.
- [PWMAngband Android directory](https://github.com/draconisPW/PWMAngband/tree/master/src/android) was listed but detailed contents/build instructions were not obtained; test feasibility.

### FAangband

[Developer description](https://nickmcconnell.github.io/FAangband/description.html) and [world.txt](https://github.com/NickMcConnell/FAangband/blob/master/lib/gamedata/world.txt) establish wilderness zones with explicit cardinal and vertical links, terrain types, authored world maps, day/night, alternate towns, recall points and guardian-unlocked specialties. Useful for graph-based world links in addition to coordinate adjacency. Actual visited-map persistence should be tested.

### FrogComposband

[Proficiency guide](https://yasd.fans/frogcomposbandhelpfile/prof), [skills.c](https://github.com/sulkasormi/frogcomposband/blob/master/src/skills.c#L366), [town guide](https://yasd.fans/frogcomposbandhelpfile/town), [birth guide](https://yasd.fans/frogcomposbandhelpfile/birth), [equipment guide](https://yasd.fans/frogcomposbandhelpfile/objects). Weapon training checks both opponent level relative to character level and a proficiency ceiling determined by opponent level. Skills have distinct class caps. Use as anti-grind reference but preserve our cross-class freedom. Monster races and different body slots suggest natural weapons, anatomy and racial evolution. Do not assume all races/classes are text-defined; inspect relevant implementation before porting.

### TomeNET

[Reward item creation](https://www.tomenet.eu/guide.php?chapter=9.5), [skill allocation](https://www.tomenet.eu/guide.php?chapter=3.10), [class guide](https://www.tomenet.eu/guide.php?chapter=7.5), [challenge events](https://www.tomenet.eu/guide.php?chapter=4.13), [source](https://github.com/TomenetGame/tomenet). Reward selection incorporates trained skills, equipment, weapon style and existing resistance coverage; it attempts to avoid reducing attacks per round for weapon rewards. This is not confirmed historical behavior tracking and does not apply to every normal drop. Combine these relevance checks with our practice-event profile, avoid redundant immunities, and retain random opportunities to switch builds.

### Tangaria and NPPAngband

[Tangaria modes](https://tangaria.com/guide/modes/) document Zeitnot timed descent, account points, optional second chances, hardcore and turbo variants. These are precedents for configurable challenge modes, time pressure and optional run-level meta-progression. Timer semantics differ from our escape challenge.

[NPP quest source](https://github.com/nppangband/NPPAngband/blob/master/src/quest.c) includes guild quest handling and candidate reward inventory management. [Release notes](https://angband.live/forums/forum/angband/variants/5470-announce-nppangband-6-0-0) describe fame and selectable quest rewards. Adopt the concept of reward choice, not necessarily the old code.

## Candidate backlog: opportunities discovered

All items are optional proposals; no scope expansion without user review.

- P0: preserve existing chunk persistence where viable; choose shared authoritative engine after prototypes.
- P1: data-defined level-gated racial abilities, innate attacks, anatomy and dragon breed evolution; shape/race visual references.
- P1: opponent-difficulty-limited training, with clear UI explaining why practice does or does not count.
- P1: reward relevance filter considers existing resistances, slot compatibility, attack speed, spell school and recent/historical playstyle; choice of three guild reward candidates.
- P1: region graph links for portals, caves and vertical access alongside X/Y coordinates; multiple recall anchors.
- P2: day/night and biome-dependent ecology, mount and riding progression, dungeon-guardian breakthrough rewards.
- P2: configurable modes (traditional permadeath, limited second chance, time challenge, relaxed solo exploration); account progression optional, not forced.
- P2: item inscriptions, auto-pickup/ignore rules, bounded auto-retaliation with safe stop conditions, player housing and storage, postgame zones.
- P3: reactive terrain, complementary artifact sets, race-specific starts, alternate challenge contracts; consider later after core loop.
- P3: optional shared trading, player shops and private-world communication. Avoid MMO operational scope by default.

## Engine evaluation gates (proposed)

1. Pin exact commits of the two user forks and PWM/FA candidates; record build tools, dependencies and license/asset provenance.
2. Build vanilla desktop and Angbandroid baseline APK; launch, start character, save/load; verify custom uploaded data with matching parser versions. Do not overwrite installed app or saves.
3. Build PWM server and desktop client. Run locally, create two characters, connect both, move/fight/transition between areas, save/restart, reconnect. Determine whether server can stop simulation when no local input and whether turn pacing can be configurable without breaking co-op.
4. Investigate PWM Android source and test existing client. If unusable, spike Angbandroid adapter vs SDL-based client. Verify actual touch/keymap needs and protocol compatibility. Do not assume existing MAngband client works against PWM.
5. Test wilderness persistence: return to region with terrain change, killed monster, dropped item, quest flag; test process restart, simultaneous regions and stale content. Record what persists and what respawns; define policy.
6. Compare parser compatibility: import one existing custom race, class, shape and artifact; determine changed directives and native effects. Test appearance change and fallback in ASCII and tiles.
7. Test stable identity and actor-targeted events; create two distinct actors and one mastery event each, ensure credit does not leak; test reward claims across restart.
8. Decision record: compare actual engineering cost, offline usability, mobile UX, world persistence, data compatibility, and networking. Choose PWM if it meets mandatory offline and mobile gates without disproportionate refactoring; otherwise choose FA/vanilla and explicitly budget multi-actor work, or reconsider engine selection.

## License and integration constraints

[Angband copying information](https://angband.readthedocs.io/en/latest/copying.html) describes GPL v2 and the alternative Angband license and notes asset-specific considerations. Check each upstream project and each copied file/asset separately, retain notices, assess compatibility and obligations before merging code or redistributing assets. Public source availability alone is not permission to combine licenses. No code from these variants was copied into our engine during this audit.

Do not fork or rebase the existing engine onto a new project until the decision gates are met. Keep one shared rules source; upstream projects are references or candidates, not independently evolving game cores.

## Status

Static inspection only. No comparative benchmark, offline multiplayer prototype, Android build, persistence runtime test, license clearance, or exhaustive variant census has been performed. Crawlcast's private implementation remains unavailable; behavior-based reward claims come from the user's observations, not inspected source. Engine choice is pending.
