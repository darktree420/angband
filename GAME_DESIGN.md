# Game design — living specification

Version: 0.3 | 2026-11-29 | Status: pre-production
Working title: Draconis Immortalis (not final)

This is the canonical design record for the proposed Angband-based game. It captures the direction agreed in design conversations and separates requirements from suggested implementations. Numbers, names, reward tiers, probabilities and balance examples are provisional. Nothing here claims that a feature is already implemented.

## 1. Vision and scope

**You become what you play, in a world that remembers what you've done.**

Build a mechanically deep, replayable, open-world roguelike for desktop and Android, with a shared engine and highly customizable content. Use Angband's strengths as a foundation, the usage-based mastery of old-school MMOs, and progression breakthroughs, adaptive rewards and discoveries inspired by progression fantasy. Draw on tabletop 3.5e and original draconic campaign content when useful, but do not recreate the entire 3.5e ruleset or copy another game's setting.

Design pillars:
- Character identity emerges through actions, skills, equipment, class/racial abilities, discoveries and choices. Starting class should influence play without permanently confining it.
- Exploration is valuable, dangerous and persistent. Players choose their own challenges and can return to previously overwhelming encounters.
- Retain meaningful defensive complexity, resource management, resistances, status conditions and tactical turn-based play.
- Content is data-driven and editable by players; extending an existing mechanic should not normally require recompiling. Advanced gameplay systems should be configurable through validated world rules and presets, where safe and practical.
- Mobile and desktop are first-class targets. Preserve customizable touch buttons and keyboard controls.
- Design single-player with future cooperative multiplayer and desktop/mobile crossplay in mind. Multiplayer is a goal, not a launch commitment.

Non-goals for the first release: exact tabletop rules fidelity, MMO-scale infrastructure, competitive PvP, a fully simulated infinite world, or implementing every class and campaign location before the game is playable.

## 2. Repositories and technical baseline

- Engine / canonical design: https://github.com/darktree420/angband
- Android frontend: https://github.com/darktree420/angbandroid
- Android upstream: https://github.com/Cuboideb/angbandroid
- Preserve upstream references and licenses; review redistribution obligations for code, tiles, content, and other assets before release.
- Pin compatible engine/frontend revisions; do not maintain two independent rules implementations.
- Installed Android help identifies Angband for Android 4.2.3. Exact bundled native source revision is not yet established.
- Baseline engine audit found src/ui-map.c selecting r_info[0] for the player visual, independently of player->shape. src/effect-handler-general.c and src/player-calcs.c already implement mechanical shape changes. The existing Fox form also appears not to change the sprite in the installed Android build.
- No desktop or Android build, save compatibility test, multiplayer architecture audit, or performance benchmark has yet been completed for this project.

Retain the dungeon generation, monster AI, turn/energy economy, visibility, item generation, resistance and effect systems where practical. Expand or replace subsystems only when the design requires it. An architecture review will determine how much legacy code can be kept. Do not commit to a rewritten frontend or engine without a prototype.

## 3. Core gameplay loop

Prepare in a city (gear, supplies, rest, contracts) → explore wilderness → discover opportunities → choose challenge → adventure and escape/return → earn XP, mastery, loot, recognition → develop build and unlock travel → choose next goal.

No required fixed campaign path. A player may pursue exploration, dungeon delving, crafting, spell research, companions, guild advancement, legendary creatures or optional story arcs. Add meaningful repeatable late-game content without assuming infinite numerical scaling.

## 4. World generation and persistence

- Starting city and starter dungeon are dependable onboarding locations.
- Cardinal exits connect discrete wilderness maps rather than one gigantic continuous board. A provisional target is two to three wilderness regions between nearby settlements, with exceptions, branching paths and rare longer stretches.
- Generate regions on discovery using world seed, coordinates, biome, neighboring geography, distance and a bounded first-discovery progression influence. Save their established difficulty and identity; do not continuously rescale them to the character.
- Some encounters may greatly exceed the local range; provide clues, information and retreat routes. Avoid unavoidable lethal spawns on an entry tile.
- Generate biomes, terrain, rare NPCs, recruitable companions, quests, caravans, ruins, secret entrances, lairs and resource sites from weighted tables. Allow unique authored locations and events among procedural content.
- World atlas records visited regions, destinations, danger estimates, landmarks, portal states and player notes. Unknown regions remain hidden unless revealed by a legitimate map/discovery effect.
- Preserve terrain changes, major NPCs, unique defeats, quest state, claimed artifacts and dungeon collapse. Renewable monsters, resources, merchant stock and repeatable contracts may refresh.
- Day/night cycles and biome-dependent ecology are accepted expansion features: creature activity, rare encounters, visibility, environmental conditions and merchant availability may vary with simulation time. Avoid forcing long idle waits for essential services.
- Interactive terrain is an accepted expansion feature: data-defined reactions such as fire spreading through eligible vegetation, freezing water and destructible walls. Respect permanent terrain, quest-critical routes and escape paths; persist meaningful changes and bound processing cost.
- Only active regions need full simulation initially; inactive regions use frozen or coarse-grained updates. Multiplayer may require multiple active regions.
- Prefer explicit saved region snapshots for the initial persistence prototype; evaluate deterministic generation plus change journals later. Record seed, generator version and first-discovery parameters. Do not assume the existing Angband save system already supports a persistent overworld.

## 5. Cities, economy and dungeons

Cities are generated or discovered with stable names, level ranges, prosperity, specialties, local culture, services, merchants, inns, guilds, NPCs and local challenges. Equipment and spell availability should be appropriate to the settlement's range, with occasional exceptional stock and distinct specialties (mining, arcane, trade, frontier, etc.). Later discoveries can use player progression as one input without erasing geographical identity.

Inns vary in cost, recovery quality, safety, meal/rest bonuses and rare services. Let players adopt a new home base. Player housing is an accepted expansion feature: purchasable or earned property, persistent storage, workshops and companion accommodations. Strongholds and more elaborate construction can follow later. Define ownership, capacity and multiplayer access before implementation.

Established city dungeons/labyrinths offer renewable expeditions with Easy, Medium/Normal, Hard and Insane options; Mythic or additional modifiers are candidates. Each mode has a transparent risk and reward profile. Difficulty should change encounter composition, boss mechanics, hazards and resource pressure, not just enemy HP. Prefer level bands and reward budgets over fixed universal multipliers. Some cities offer different dungeon themes or difficulty options.

Rare wilderness ruins:
- May be persistent lairs, one-time discoveries or unstable/crumbling dungeons.
- A crumbling dungeon has a finite in-game time/stability budget; exact start trigger (discovery vs first entry) is configurable or decided per dungeon type.
- Stability warnings and progressive hazards make the risk readable; a boss kill does not necessarily stop collapse.
- A successful expedition requires escaping with the reward. Unique loot, guild commendations and optional speed/escape bonuses are possible.
- Menus and offline time do not advance the timer. Use the simulation clock/energy model, not device wall clock or raw touch count. Fast movement may be a legitimate advantage.
- Preserve the dungeon instance and escape route across floors; prevent reentry from resetting its timer. Define how inactive time, recall, teleportation and party evacuation work before implementation.
- Clearly advertise restrictions such as dimensional interference. Avoid indiscriminate teleport bans.
- Collapse permanently changes the world. Decide the consequences for characters caught inside according to the selected death/game mode.

## 6. Travel and the portal network

Early exploration occurs primarily on foot. Mounts and riding mastery are accepted expansion features: tame, recruit or acquire mounts, improve riding through meaningful travel and combat, and support mount-specific abilities, gear and progression. Mounts should trade mobility for costs and terrain/access constraints; flying mounts and personal flight are later extensions. Recall, city portals, learned teleportation and eventually planar travel are distinct options.
- Discover cities by exploration; fast travel cannot trivialize initial discovery.
- Ancient city portals begin damaged, dormant or disconnected. Quest, research, recovered components, crafting, NPC assistance or faction service can restore them. Provide noncaster routes to restoration.
- A portal endpoint has a stable ID, activation state, network eligibility and destination list. Travel between valid restored endpoints; show available destinations and any cost or restrictions.
- Personal teleportation is learned/unlocked via progression, and can reach valid familiar/discovered locations as appropriate to the ability. More advanced spells/abilities may expand range, reliability and destination options.
- Define travel time, resource cost, party travel, dungeon restrictions and destination safety explicitly. Atlas integration records discovered and restored portals.
- In cooperative play, restoration may be world-shared while personal discovery/teleport knowledge remains per character; final policy open.

## 7. Character progression and mastery

Independent progression tracks: character XP/level, attributes, skill practice, spell mastery, class/racial development, achievements, guild rank, equipment and optional patron/faction reputation.

Attributes: STR, DEX, CON, INT, WIS, CHA are a proposed direction (existing Angband has five). Conventional numeric values rather than 18/xx, with thresholds such as 25/50/100/150/200/250/300 as candidates. 300 is a proposed natural cap, not an agreed absolute cap. Model permanent, equipment and temporary bonuses separately. Decide which thresholds unlock permanent abilities vs conditional abilities while a score is maintained. Audit stat tables, parsers, flags, UI and saves before changing the underlying representation; avoid assuming simply adding CHA or increasing a constant is sufficient.

Skill and spell mastery:
- Practice relevant actions in meaningful contexts, e.g. archery through effective shots, trap detection/disarming through discoveries, healing through meaningful healing, alchemy through crafting, exploration magic through new exploration.
- Reward meaningful success or appropriate attempts, with anti-grind safeguards against trivial repetition, self-farming and low-risk exploits. Investigate FrogComposband's opponent-level training thresholds and proficiency ceilings as a reference; adapt them for noncombat practice and avoid unnecessarily blocking cross-class development.
- Show base skill, equipment contribution, effective rank, current benefit, next benefit and practice progress.
- Classes can grant starting abilities, affinities, training modifiers, mastery paths and signatures; cross-specialization remains possible.
- Discover advanced abilities through skill combinations, stat thresholds, achievements, research, racial traits or equipment.
- Significant dungeon guardians can award permanent or conditional character breakthroughs (e.g. new abilities, mastery opportunities, racial progression or special techniques) in addition to ordinary loot and XP. Requirements and one-time reward eligibility must be data-defined; alternate routes should exist where a breakthrough is essential to a build.
- Use a shared gameplay event stream for practice, adaptive loot, achievements and guild recognition. Distinguish eligible actions from cosmetic or failed commands; define consistent credit rules.
- Preserve tactical defensive complexity (armor, resistances, immunity, saving throws, speed, status protection, resource economy). Explain actual effects in the UI rather than reducing everything to one power number.

Races and classes should have distinctive mechanics, not just stat bonuses. Candidate classes: Scaleshaper, Fighter, Wizard, Cleric, Druid, Ranger, Rogue, Bard, Warblade, Artificer, Bloodrage Mage, Dragonsoul Incarnate. Full multiclassing/prestige classes and racial evolution are candidates, not required for the first release. Support class-specific resources and cooldowns as reusable primitives. Permanent racial changes and temporary forms must be represented separately.

Scaleshaper: configurable draconic forms, devotions, breath weapons, natural attacks, racial evolution/rituals. Reuse existing shape effects where useful; separate lineage and age progression when advantageous. Initial visual test uses existing six experimental dragon forms. Existing shape blow verbs do not define independent natural attack dice; proper natural attack profiles are later work.

## 8. Loot, equipment, guild and rewards

Adaptive loot observes actual gameplay rather than relying only on class: melee, archery, spell school/element, healing, blocking, natural attacks, summoning, stealth, crafting, etc. Track long-term and recent activity; allow changing builds. Use weighting instead of guaranteed drops, and preserve randomness and creature/location-themed treasure. A provisional 60% established playstyle / 25% unrestricted / 15% complementary or emerging interests split is a tuning example, not a requirement. Rarity, item eligibility and enchantment budget are distinct from specialization. Test against feedback loops that make switching builds impossible. For intelligent rewards, also consider defensive coverage, slot and anatomy compatibility, attack speed, resource use and spell/skill affinity. Missing resistances or status protection may increase the chance of useful rewards, but must not automatically eliminate equipment tradeoffs, guarantee complete protection or remove themed/random loot.

Equipment supports varied bonuses, item provenance, named artifacts, random enchantments, and eventually evolving accomplishments-derived effects. Expand body slots as needed for different anatomy; preserve meaningful tradeoffs and constraints. Data-defined items and custom artifacts are essential.

Adventurers' Guild replaces audience ratings as the central recognition/reward track:
- Independent guild rank and character XP.
- Earn recognition through exploration, combat, rescue, protection, research, craftsmanship and difficult expeditions; not solely kill count.
- Rank unlocks contracts, services, recruitment, rare gear and expeditions. Include escalating reward caches and selectable guild rewards tailored to what earned them. A choice of three distinct relevant candidates is a proposed default; candidate generation, persistence, and claim processing must prevent rerolling or duplicate claims on reload/reconnect.
- Candidate tiers: Copper, Bronze, Iron, Silver, Gold, Platinum, Mithral, Adamantine, Mythic, Ascendant.
- No dead end after maximum rank: repeatable prestige milestones, special contracts, relic upgrades and accomplishment-derived artifacts rather than unlimited raw stat inflation.
- Optional patrons, gods and factions can reward distinct accomplishments. Original campaign factions and draconic lore may become optional quest lines. Avoid assuming all players must participate.
- Reward issuance must be idempotent (one eligible milestone/claim cannot duplicate a reward through reload or reconnect).

## 9. NPCs, companions and quests

Generate wilderness NPCs and city adventurers with stable identities, class/race, level, abilities, gear, personality, recruitment conditions and quest hooks. Include authored rare NPCs. Companions may use shared actor/progression systems, gain XP/mastery and equipment, and follow configurable AI orders. Consider charisma, leadership, guild reputation and class features for capacity; do not finalize limits yet.

World conditions can generate quests: a local threat produces a guild contract; resolution changes the world, prices, services, NPC availability or reputation. Support combat, exploration, delivery, repair, escort, rescue and research objectives. Prevent generated quests from pointing at already-destroyed or inaccessible targets. Party ownership, death, recruitment and reward credit need explicit rules.

## 9a. Game modes and optional account progression

- Configurable death mechanics are an accepted feature: offer traditional permadeath/hardcore and a recoverable mode (such as limited resurrection, second chances or other explicit recovery rules). Exact modes, penalties and difficulty interactions remain open. Select rules at world creation; make consequences clear before entering dangerous or collapsing areas. Co-op death and revival follow shared world rules.
- Optional account/profile-level progression across runs is an accepted expansion feature: achievements can unlock starting races/classes, alternative starts, cosmetic rewards or challenge modes. Keep unlocks optional and separate from character/world progression; do not require repeated deaths or prior runs to access essential content, and avoid mandatory raw power bonuses. Offline profiles and co-op content compatibility need explicit handling.
- Track durable unlock and achievement IDs separately from individual saves. Do not let account progression undermine permadeath or duplicate world rewards.

## 10. User interface and modding

Mobile landscape gameplay, configurable floating buttons, opacity, movable controls, hotbar/ribbon, keyboard support and keymaps should remain first-class. Add semantic ability bindings, not only brittle sequences of keystrokes. Context-aware buttons can show cooldowns, costs, target mode, availability, form-specific layouts and tooltips. Keep menus free of unintended simulation turns.

Character sheet: attributes and sources of bonuses, combat and defense breakdown, skills/spell practice, class/racial abilities, buffs/debuffs and durations, equipment and inventory, companions, guild/quests and atlas. Search/filter equipment and abilities; support tooltips and hotbar assignment. Keep desktop keyboard equivalents. Audit native/Android boundaries before choosing modern UI technology.

Data-driven content:
- Preserve familiar editable text files (class.txt, p_race.txt, shape.txt, realm.txt, monster.txt, artifact.txt, object.txt, object_base.txt, history.txt, and related files).
- Extend parsers for appearance references, skill definitions, attributes/breakthroughs, abilities, cooldowns, progression, loot tags, biomes, cities, portal and quest definitions as needed.
- Use stable namespaced IDs rather than positional list indices for new content and persistent references. Resolve dependencies after loading; validate unknown flags, duplicates, missing references, incompatible types and invalid values with file/line diagnostics.
- Keep current compatible text syntax where feasible. Proposed new directives are not implemented.
- Consider ordered content packs, explicit overrides, schema versioning, content manifests/hashes, and a later content editor/exporter.
- New effects and primitives may require engine code; composing existing effects should not.
- Preserve asset provenance and licensing. Do not redistribute third-party book text, distinctive settings, or assets without appropriate rights.

## 10a. Configurable gameplay systems and profiles

Accepted direction: make advanced gameplay systems configurable rather than mandatory. Preserve existing Angband data files and options; choose final filenames and syntax after engine selection. The proposed configuration model separates:
- World rules (gameplay.cfg): enabled systems, death mode, world generation, persistence, travel, guild, companions, mastery, loot and other gameplay options.
- Balance settings (balance.cfg): skill/XP rates, attribute thresholds and caps, encounter bands, loot adaptation strengths, ruin time budgets, guild thresholds, companion limits and other supported tunables. Existing constants.txt remains a reference; avoid duplicating authoritative values.
- Personal client settings (client.cfg): graphics, input, hotbars, accessibility, layout, audio, UI preferences and local notifications; no authority over world outcomes.
- Internal development feature flags: experimental or unfinished implementation switches, distinct from supported player-facing options. Missing implementations must not be presented as functional settings.

Proposed built-in world presets: Classic (minimal expansion mechanics with classic-style dungeon play), Adventure (default intended open-world experience), Sandbox (more generous progression/recovery with broad exploration), Hardcore (explicit high-risk rules), Co-op (shared world defaults). Custom preset editing and import/export should be possible. Presets are combinations of supported options, not separate rules engines. Preset names, defaults, exact settings, values and availability are provisional.

Each setting needs a stable ID, type, default, valid range/enum, description, dependencies/conflicts, required content or capabilities, change policy and migration behavior. Use a shared schema to generate validation, documented examples and the in-game world creation settings UI. Report invalid options with clear diagnostics rather than silently changing gameplay.

Distinguish:
- World-creation-only rules (e.g. generator mode, foundational progression or persistence choices) locked once a world exists unless explicitly migrated.
- Safely mutable world rules (only where existing state has defined semantics); apply at a safe simulation boundary and persist changes.
- Personal settings that can change at any time.
- Debug/test switches excluded from normal multiplayer clients and ordinary progression credit where appropriate.

Dependencies matter: portal travel requires valid destinations and portal state; riding requires mount-capable movement/actors, not necessarily the general companion recruitment feature; guild reward choice requires the guild reward system; crumbling ruins require a simulation clock and appropriate persistent instance state. Disabled systems should not leave inaccessible required objectives, unusable generated rewards or orphaned actors. For example, disabling adaptive loot returns to ordinary loot generation; disabling account progression does not remove essential content. Define fallback behavior and test representative combinations; not every arbitrary combination must be supported.

World saves record effective world rules, balance values, schema version and content manifest; changing a default file must not silently alter an existing world. On multiplayer join, the authoritative host supplies effective rules and validates protocol/content compatibility; personal UI settings remain local. Server-side enforcement is required, not just hiding UI. Define supported per-world overrides and migrations before exposing changes to existing saves.

Architecture: central typed configuration accessed through session/world context; avoid unrelated hardcoded booleans or independent copies in desktop and Android clients. Validate before generation/load, isolate feature-specific content eligibility and event subscriptions, and use feature-combination smoke tests. Do not introduce flags that imply an unfinished feature is operational.

References: [current Angband constants.txt](https://github.com/darktree420/angband/blob/master/lib/gamedata/constants.txt) contains tunables for generation, world, inventory, stores and other systems; [PWMAngband modes.txt](https://github.com/draconisPW/PWMAngband/blob/master/lib/gamedata/modes.txt) defines birth modes with options, titles and account character limits. These are precedents, not implementations of the proposed general-purpose feature system.

## 11. Multiplayer readiness and crossplay

Single-player remains the first playable target; architecture should make later cooperative play feasible, not promise effortless conversion.

Proposed architectural direction:
- One authoritative simulation; single-player can run it locally, later co-op can run it in a host or dedicated server. Clients send semantic intents (move, attack, cast, use item, travel) and receive permitted state/events. UI does not directly mutate world state.
- Introduce an explicit session/world context, stable actor and entity IDs, and actor-targeted commands. Audit and gradually isolate global player, cave, RNG, UI prompts and other singletons; do not presume a wholesale refactor is unnecessary.
- Separate simulation rules, world persistence, presentation and platform adapters. Keep simulation clock independent of device time. Seed and store RNG state where required for reproducible tests and generation. Server remains authoritative; deterministic lockstep across devices is not a prerequisite.
- Version save and protocol formats; serialize stable content identifiers and world state, not raw C pointers or platform-dependent structs. Validate client content manifest and protocol compatibility.
- Never trust client-reported loot, skill practice, cooldowns or achievement progress. Plan command sequencing, reconnect and recovery, state snapshots, fog-of-war filtering and reward claim deduplication.
- Test two controllable actors in one local map before networking. Then test a headless/local-host command loop, two clients and eventually Android/desktop interoperability. Keep standalone offline play viable.
- Multiplayer decisions still open: host vs dedicated server, party size, synchronized rounds vs energy-based scheduling with input windows, menu pauses, split-party travel and regions, shared world progression vs individual character saves, loot assignment, XP/mastery credit, collapse timers, death/revive/permadeath, mod compatibility and anti-cheat scope.
- Research existing multiplayer Angband variants as prior art; do not adopt their architecture or code without review.

## 12. Roadmap and exit criteria

These are milestone gates, not dates or promises. Architecture spikes may reorder implementation.

| Milestone | Playable deliverable / acceptance gate |
|---|---|
| M0 — Baseline | Pin upstream revisions, document build commands; desktop and Android build/run the same core content; establish test saves and licensing inventory. |
| M1 — Appearance | Configurable racial/form graphics, safe default fallback, transformation/reversion redraw; test existing dragon and ordinary forms on ASCII/tiles and save/load. |
| M2 — World slice | Starter city, dungeon, connected wilderness, atlas, persistent revisits; terrain, unique defeats and generated difficulty survive save/load. Establish a simulation clock and biome/time hooks for later ecology. |
| M3 — Mastery slice | One usage-based skill, one spell progression and one attribute breakthrough; event-driven tests, transparent UI and no trivial farming. |
| M4 — Civilization and travel | Procedural second city with stores/inn and a restorable portal; quest/research unlock and reliable travel to known endpoints. Add initial day/night ecology and service schedules after the world slice works. |
| M5 — Guild and loot | Meaningful contracts, rank rewards and adaptive equipment, defensive relevance checks and selectable guild rewards; statistically test weighting and prove claims cannot duplicate. |
| M6 — Challenge | City dungeon modes, configurable death/recovery policy, guardian breakthrough and one timed crumbling ruin; test escape, collapse persistence, reward eligibility and time rules. |
| M7 — Fellowship | Recruitable companion, actor-specific progression and local multi-actor prototype; mount/riding mastery prototype once actor movement and anatomy are stable. |
| M8 — Co-op spike | If architecture supports it, host-authoritative two-client test, desktop/Android compatibility, disconnect/rejoin and saves. Not a release commitment. |
| M9 — Expansion | More biomes, classes, racial evolutions, original campaign arcs, crafting, patronage, legendary/endgame progression, housing/workshops, richer interactive terrain and optional account progression. |

Cross-cutting from M0: isolate simulation commands from UI, version data and saves, keep build compatibility, add regression tests and audit assumptions about single-player. Establish configuration schema, ownership, save compatibility and feature dependency conventions early; add functional options only as their systems are implemented. M0 investigates existing option/configuration infrastructure, M2–M9 expose implemented features progressively, and M8 verifies authoritative host rule enforcement. A minimal multiplayer feasibility spike should occur early, even before the full companion milestone.

Accepted expansion features above are in scope for the overall game, not mandatory for the first playable build. Milestone placements are provisional; introduce limited vertical slices and verify persistence, mobile usability and co-op implications before expanding.

See [VARIANT_AUDIT.md](docs/VARIANT_AUDIT.md) for implementation references and engine evaluation gates. PWMAngband remains the leading evaluation candidate; FAangband is a fallback and wilderness reference; FrogComposband is a mastery, racial evolution, anatomy and riding reference. Engine selection is still pending runtime tests.

## 13. Open decisions and first audit

- Current native engine version and Android integration/build pipeline; whether to pin current core or port from the bundled engine.
- Existing turn loop, command queue, global state, rendering, region/dungeon persistence, RNG, saves, content parser, equipment anatomy, stats, skills and item generation.
- Attribute scale/caps, class advancement and whether/how multiclassing is supported; resource and skill scaling; permadeath vs optional recovery modes.
- World size, exploration cadence, progression bands, how procedural settlements relate to authored locations, and portal costs.
- Co-op pacing and authority, persistence and synchronization, mobile UX; acceptable refactor cost and fallback if engine architecture proves too limiting.
- Final name, public release scope, licensing, upstream synchronization strategy and distribution.

## 14. Documentation workflow

This file is the high-level source of truth. Keep it concise enough to review. Record accepted decisions and rationale in versioned architecture decision records (proposed docs/adr/); expand individual systems into docs/design/ only when implementation begins. Use GitHub issues for actionable tasks and bugs, reference milestone IDs and acceptance tests, and link changes to relevant design sections. Do not silently promote proposals into accepted requirements.

Changelog:
- 0.3: accepted configurable gameplay features and world profiles; added typed schema, separate world/balance/client/development settings, dependency validation, per-save effective rules, safe mutation policy and multiplayer authority requirements. File names, presets and default values remain proposals.
- 0.2: accepted the eight overlooked-feature proposals (day/night ecology, mounts/riding, selectable guild rewards, housing, guardian breakthroughs, configurable death, interactive terrain, optional account progression); added defensive relevance and proficiency anti-grind references and placed features in provisional milestones. Engine selection remains open.
- 0.1: captured open-world exploration, cities/dungeons, timed ruins, portal restoration, mastery, attribute thresholds, adaptive loot, guild rewards, companions, data-driven mods, customizable mobile controls, desktop/Android shared engine and multiplayer readiness.
