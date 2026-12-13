# 04 · Issue Types

> **Status:** Exploration draft, updated with the 12-family recommendation · **Read time:** 12 min (skim the tables) · **Next:** [05 · Workflow](05-workflow.md)

## TL;DR

- **12 families, organized by game-dev discipline.** Each family is a native GitHub **issue type** (a colored chip).
- **93 spec types**: 89 owned by families plus 4 available everywhere (`epic`, `task`, `chore`, `docs`). That is the original 70 plus 23 additions (tech art, shaders, 3D, rigging, import pipelines, mod support, achievements, live events, marketing…).
- **One spec-type field per family** (e.g. *Gameplay type*), shown only on that family's issues. Each dropdown lists 4–12 relevant options instead of 93.
- **Triage in three questions:** broken or observed? → **QA** · don't know if we should build it? → **Concept** · otherwise → the discipline whose craft owns the work.
- `epic`, `task`, `chore` and `docs` are available in every family; sub-issues give the hierarchy.
- S-tier types (small bug, chore, typo) get a 4-section mini-spec.

## The 12 families

```mermaid
mindmap
  root((Game issue types))
    Concept
      vision · brainstorm
      spike · prototype · reference
    Gameplay
      mechanic · ability · enemy · boss
      economy · progression · balance
      game-feel · camera
    World
      blockout · level · encounter
      item · tutorial · procgen
    Narrative
      story · dialogue · lore
      quest · cutscene
    Art
      concept-art · art-2d · model-3d
      rigging · animation · vfx
      shader · lighting · asset-pipeline
    Audio
      sfx · music
      voice-over · audio-mix
    UI/UX
      ui-screen · hud · ui-flow · settings
      input · accessibility · localization · ui-theme
    Tech
      architecture · system · save
      networking · physics · rendering
      performance · mod-support
    Tools
      setup · conventions · ci · dependency
      engine-upgrade · tooling · agent-workflow
    QA
      bug · crash · regression · softlock
      exploit · perf-bug · test
      playtest · playtest-feedback
    Platform
      port · platform-service
      achievements · cert · export
    Release
      milestone · distribution · store-page
      marketing · community · legal
      patch · live-event
```

| Family | Chip color | Covers | # types |
|--------|:---:|--------|:---:|
| **Concept** | 🟣 purple | Pre-production: what to build, and whether it's fun or feasible | 5 |
| **Gameplay** | 🔵 blue | What the player does, and how it feels and tunes | 12 |
| **World** | 🟢 green | Places, and the things placed in them | 6 |
| **Narrative** | 🩷 pink | Words and story | 5 |
| **Art** | 🟠 orange | 2D/3D art, animation, VFX, tech art | 9 |
| **Audio** | 🟡 yellow | Everything heard | 4 |
| **UI/UX** | 🔵 blue | Screens, controls, reach | 8 |
| **Tech** | ⚪ gray | Runtime engineering | 11 |
| **Tools** | ⚪ gray | Dev infrastructure, including agent setup | 7 |
| **QA** | 🔴 red | Defects, tests, playtests | 9 |
| **Platform** | 🟢 green | Running on a target and meeting its rules | 5 |
| **Release** | 🟡 yellow | Getting the game to players and keeping it alive | 8 |

GitHub offers only 8 chip colors, so four pairs share one. The pairs are chosen to be hard to confuse: Gameplay/UI-UX, World/Platform, Audio/Release, Tech/Tools.

## Which family? (triage)

```mermaid
flowchart TD
    A{"Is something broken,<br/>or did someone observe<br/>a problem?"} -->|yes| QA["🔴 QA"]
    A -->|no| B{"Do we know whether<br/>to build it?"}
    B -->|"no: exploring"| CO["🟣 Concept"]
    B -->|yes| C{"Whose craft<br/>owns the work?"}
    C -->|"player verbs, enemies, tuning, feel"| GP["🔵 Gameplay"]
    C -->|"places and things in them"| WO["🟢 World"]
    C -->|"words and story"| NA["🩷 Narrative"]
    C -->|"pixels, meshes, motion, shaders"| AR["🟠 Art"]
    C -->|"sound"| AU["🟡 Audio"]
    C -->|"screens and controls"| UI["🔵 UI/UX"]
    C -->|"runtime code"| TE["⚪ Tech"]
    C -->|"how we build"| TO["⚪ Tools"]
    C -->|"a target platform"| PL["🟢 Platform"]
    C -->|"players, store, live game"| RE["🟡 Release"]
```

**Triage test:** each of these lands in exactly one place.

| Issue | Family / type |
|-------|---------------|
| Slime clips through floor | QA / `bug` (label `area:physics`) |
| Import Aseprite sheets automatically | Art / `asset-pipeline` |
| Add boss phase 2 | Gameplay / `boss` |
| Steam achievements | Platform / `achievements` |
| Frame drops in forest level | QA / `perf-bug`; the fix may spawn Tech / `performance` |
| Write intro dialogue | Narrative / `dialogue` |
| Set up gdUnit4 in CI | Tools / `ci` |
| Playtest: dash feels floaty | QA / `playtest-feedback`, which spawns Gameplay / `game-feel` |
| Water shader for the lake | Art / `shader` |
| Halloween event | Release / `live-event` |
| Get Steam Deck Verified | Platform / `cert` |
| Add Spanish translation | UI/UX / `localization` |

---

## The full catalog

Columns: **Tier** = default tier · **Must-have visuals** = what the checker requires. **New** marks the 23 additions; *renamed* marks types that changed name or family.

### 🟣 Concept: deciding what to build

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `vision` | Pillars, core loop, audience, one-pager; updates `design/vision.md` in the same PR | L | Core-loop `flowchart`, pillar table, reference board |
| `brainstorm` | Open-ended ideation; not buildable | — | Idea-card table; `quadrantChart` recommended |
| `spike` | Time-boxed *can it work?* question | S | Options table with evidence |
| `prototype` | Throwaway playable: *is it fun?* | M | Playtest result table, core-loop flow, gameplay clip |
| `reference` **new** | Feel/art/genre references to steer later specs | S | Reference board (images or clips) with "what to take from each" |

### 🔵 Gameplay: what the player does, and how it feels

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `mechanic` | A player verb: dash, wall-jump, parry | M | `stateDiagram`, `gamespec-tuning`, cue table; `gamespec-frames` if timed |
| `ability` | Unlockable power on existing mechanics | M | `gamespec-tuning`, cue table, unlock condition |
| `enemy` | Hostile behavior and stats | M | `stateDiagram`, AI `flowchart`, `gamespec-tuning`, `gamespec-shapes` |
| `boss` | Multi-phase encounter | L | Phase `stateDiagram`, attack `gamespec-frames`, arena `gamespec-map`, beat chart |
| `npc` | Friendly or neutral characters | M | `stateDiagram`, interaction `flowchart` |
| `interactable` | Doors, levers, hazards, platforms, checkpoints | S/M | `stateDiagram`, `gamespec-shapes` |
| `game-mode` | Rules of a mode or run | L | Mode-loop `flowchart`, win/lose `stateDiagram` |
| `progression` | Unlocks, XP, skill trees, meta-progression | M/L | Unlock graph, `xychart` curve, `gamespec-tuning` |
| `economy` | Currencies, shops, sources and sinks | M/L | `sankey`, `gamespec-tuning`, `pie` for weights |
| `balance` *renamed (from Quality)* | Numbers-only change | S | Tuning diff (old → new), evidence |
| `game-feel` *(from Presentation)* | Juice: hitstop, shake, squash, coyote time | S/M | Cue table, `gamespec-tuning`, before/after clip |
| `camera` *(from Presentation)* | Framing, follow, dead zones, shake | M | Camera-zone diagram, `gamespec-tuning` |

### 🟢 World: places and the things in them

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `blockout` | Grey-box geometry and flow | M | `gamespec-map` or top-down image, metrics table, critical path |
| `level` | Full content pass on a level | M/L | `gamespec-map`, beat chart, encounter list |
| `encounter` | A specific arrangement of challenges | S/M | `gamespec-map` with spawns, wave table |
| `item` | Data entries using existing systems | S | Stats (`gamespec-tuning`), icon asset row |
| `tutorial` | Teaching the player | M | Teaching beat chart, prompt mockup |
| `procgen` **new** | Generation rules for levels, loot, layouts | M/L | Rule `flowchart`, sample outputs (`gamespec-map` ×3), seed table |

### 🩷 Narrative: words and story

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `story` *renamed (was narrative)* | Story beats and arcs | M | Beat chart, character/arc table |
| `dialogue` **new (split from narrative)** | Conversations and barks | M | Dialogue `flowchart`, localization key table |
| `lore` **new** | Codex entries, item text, world facts | S | Entry table with keys |
| `quest` | Objectives with state | M | Quest `stateDiagram`, dependency graph |
| `cutscene` | Scripted or cinematic sequences | M | Shot list, `gantt` timeline, storyboard images |

### 🟠 Art: pixels, meshes, motion, shaders

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `concept-art` **new** | Style guide, palettes, character/environment concepts | M | Reference board, palette swatches |
| `art-2d` *renamed (was art-asset)* | Sprites, tilesets, icons | S/M | Asset table, reference board |
| `model-3d` **new** | Meshes, LODs, materials | M | Asset table (poly budget, LODs), turnaround images |
| `rigging` **new** | Skeletons, skinning, IK, bone naming | M | Bone hierarchy (`gamespec-scene`), deformation test clip |
| `animation` | Animation sets, AnimationTree, blend spaces | M | Animation `stateDiagram`, `gamespec-frames` |
| `vfx` | Particles and effects | S/M | Reference board, cue table, clip |
| `shader` **new (split from vfx)** | Shader code: water, outlines, dissolve | S/M | Before/after images, parameter table (`gamespec-tuning`) |
| `lighting` | 2D/3D lights, environment, fog | S/M | Reference board, before/after |
| `asset-pipeline` **new** | Import presets, Aseprite/Blender ingest, naming, compression | M | Pipeline `flowchart`, import-settings table |

### 🟡 Audio: everything heard

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `sfx` *renamed (was audio)* | Sound effects | S/M | Cue table |
| `music` | Score and adaptive music | M | Music `stateDiagram` |
| `voice-over` **new** | VO scripts, casting, recording, lip-sync | M | Line table (key, character, file, status) |
| `audio-mix` **new** | Buses, ducking, adaptive rules, loudness | M | Bus `flowchart`, loudness targets table |

### 🔵 UI/UX: screens, controls, reach

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `ui-screen` | One menu or screen | M | `gamespec-wire` or mockup PNG, element-state table, focus order |
| `hud` | In-game overlay | M | Mockup PNG over gameplay, state table |
| `ui-flow` | Navigation across screens | M | Navigation `flowchart` (each screen has a back edge) |
| `settings` | Options and persistence | M | `gamespec-wire`, settings table |
| `input` | Controls, devices, rebinding | M | Input table, device diagram |
| `accessibility` | Reach and comfort options | M | Option table, before/after mockups |
| `localization` | Languages, fonts, RTL, overflow | M | Key table, text-overflow mockup |
| `ui-theme` **new** | Godot `Theme`, fonts, UI tokens | M | Token table, component sheet mockup |

### ⚪ Tech: runtime engineering

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `architecture` *(from Foundation)* | Cross-cutting decision (ADR) | M | Decision table, `classDiagram` or `sequenceDiagram` |
| `system` | Core runtime system: inventory, damage, spawner, pooling | L | `classDiagram`, `sequenceDiagram`, data model |
| `save` | Persistence and migration | M/L | `erDiagram`, save/load `sequenceDiagram` |
| `networking` | Multiplayer | L | Authority table, `sequenceDiagram` |
| `ai-system` | Behavior trees, navigation, perception | L | `classDiagram`, decision `flowchart` |
| `physics` | Collision layers, custom physics | M | Layer matrix, `gamespec-shapes` |
| `rendering` **new** | Render pipeline, viewports, post-processing | M | Pipeline diagram, budget table |
| `performance` | Planned optimization | M | Budget table (before/after), profiler capture |
| `refactor` | No behavior change | M | Before/after `classDiagram` or `gamespec-scene` |
| `telemetry` | Analytics events | M | Event table |
| `mod-support` **new** | Mod loading, APIs, data packs | L | `classDiagram`, extension-point table |

### ⚪ Tools: how we build

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `setup` *(from Foundation)* | Bootstrapping a game: Godot version, .NET/C#, renderer, folders, autoloads, base classes | L | Folder tree, `classDiagram`, `gamespec-scene`, decision table |
| `conventions` *(from Foundation)* | Coding and content standards | S | Before/after code table |
| `ci` *renamed (was pipeline)* | Builds, tests, exports, lint in CI | M | Pipeline `flowchart` |
| `dependency` | Add/upgrade addon or library | S | Alternatives table, license row |
| `engine-upgrade` | New Godot version | M | Risk table, affected-scenes list |
| `tooling` | Editor plugins, debug/cheat tools | M | `gamespec-wire` for tool UI |
| `agent-workflow` **new** | Agent rules, skills, gamespec config | S/M | Before/after table of agent behavior |

`test` moved to QA. `conventions` stays here because it's about how we build.

### 🔴 QA: defects, tests, playtests

| Type | Covers | Tier | Must-have content |
|------|--------|:----:|-------------------|
| `bug` | Differs from spec or expectation | S | Repro, expected vs. actual, environment, REQ link |
| `crash` | Crash, freeze, hang | S | Repro, log/stack trace, frequency |
| `regression` | Worked before a known change | S | Last good build, suspected change, missing test |
| `softlock` | Player can't progress | S | Repro, `gamespec-map` location, state |
| `exploit` | Sequence break, cheese, dupe | S | Intended vs. actual path, decision (fix/keep/embrace) |
| `perf-bug` *renamed (was perf-regression)* | Frame time or memory got worse | S | Budget before/after, capture, commit range |
| `test` *(from Systems)* | Test coverage or harness | S/M | Coverage table (REQ → test) |
| `playtest` **new** | Planning a playtest session | S/M | Script, tester profile, pass criteria table |
| `playtest-feedback` *renamed (was playtest-finding)* | Observation from a playtest | S | Observation, severity, clip; triaged into another type |

Bug sub-categories (collision, visual, audio, localization) are `area:` labels, not more types.

### 🟢 Platform: running on a target

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `port` *renamed (was platform)* | New target: Steam Deck, Android, console | L | Constraint table, budget table |
| `platform-service` *renamed (was integration)* | Cloud saves, leaderboards, rich presence | M | `sequenceDiagram`, failure-mode table |
| `achievements` **new** | Achievement design and platform hookup | S/M | Achievement table (id, trigger, icon) |
| `cert` **new (from compliance)** | TRC/Lotcheck, Deck Verified checklists | M | Checklist table |
| `export` **new** | Export presets, signing, feature tags | S | Preset table |

### 🟡 Release: shipping and keeping it alive

| Type | Covers | Tier | Must-have visuals |
|------|--------|:----:|-------------------|
| `milestone` *renamed (was release)* | Vertical slice, demo, EA, gold | M | Release checklist, scope table (in/cut) |
| `distribution` *renamed (was build-ops)* | Versioning, changelogs, Steam depots, itch butler | S/M | Pipeline `flowchart` |
| `store-page` *renamed (was store-assets)* | Capsules, screenshots, trailer, description | S/M | Shot list, asset table with sizes |
| `marketing` **new** | Trailers, press kit, social posts, festivals | S/M | Calendar `gantt`, asset table |
| `community` **new** | Discord, devlogs, feedback channels | S | Channel table |
| `legal` **new (from compliance)** | Licenses, age ratings, privacy, EULA | M | Checklist table |
| `patch` **new** | Post-launch fixes bundle | S/M | Included-issues table, changelog |
| `live-event` **new** | Seasonal events, limited-time content | M | Event `gantt`, reward table |

### Available in every family

| Type | Use |
|------|-----|
| `epic` | Container for related specs (children via sub-issues) |
| `task` | A slice created by `gamespec slice`; never authored directly |
| `chore` | Trivial maintenance: title + why + done-when |
| `docs` | Documentation only |

---

## Required sections matrix

**R** = required · **o** = optional · **—** = omitted · Section numbers follow [03 · Spec format](03-spec-format.md#section-anatomy).

| Family (default tier) | 1 TL;DR | 2 Intent | 3 Scope | 4 Player Exp | 5 Behavior | 6 Space | 7 Present. | 8 Tuning | 9 Tech | 10 Constr. | 11 Verify | 12 Risks | 13 Tasks | 14 Agent |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Concept | R | R | R | o | o | o | o | o | o | — | R (findings) | R | — | o |
| Gameplay (M) | R | R | R | R | **R** | o | **R** | **R** | R | o | R | o | R | R |
| Gameplay: boss/game-mode (L) | R | R | R | R | **R** | **R** | R | R | R | R | R | R | R | R |
| World (M) | R | R | R | o | o | **R** | R | o | o | o | R | o | R | R |
| Narrative (M) | R | R | R | R | **R** (graphs) | o | o | — | o | o | R | o | R | o |
| Art (S/M) | R | o | R | o | o | o | **R** | o | o | R (budgets) | R | — | R | o |
| Audio (S/M) | R | o | R | o | o | o | **R** | o | o | o | R | — | R | o |
| UI/UX (M) | R | R | R | R | R | — | **R** | o | R | R (a11y) | R | o | R | R |
| Tech (L) | R | R | R | — | R | — | — | o | **R** | **R** | R | R | R | R |
| Tools (M) | R | R | R | — | o | — | — | — | **R** | R | R | R | R | R |
| QA (S) | R | — | R (fix scope) | — | **R** (repro) | o | o | o | o | o | R | — | o | o |
| Platform (M/L) | R | R | R | — | o | — | o | — | R | **R** | R | R | R | o |
| Release (S/M) | R | R | R | — | — | — | o | — | o | R | R | R | R | o |
| `chore` / `docs` (S, any family) | R | — | R | — | — | — | — | — | — | — | R | — | — | — |

Section 15 (Changelog) appears automatically once a spec is approved.

## Fields and labels

### GitHub limits (verified in GitHub's docs)

| Limit | Value | Our use |
|-------|-------|---------|
| Issue types per account | 25 | 12 families. **Disable** the default Task/Bug/Feature so agents can't pick them |
| Issue fields per account | 25 | 18 ours + GitHub's 4 defaults (Priority, Effort, Start date, Target date) = 22 |
| Pinned fields per issue type | 10 | 6 per family: its spec-type field + Tier, Spec status, Pillars, Systems, Approval |

### Fields

| Field | Type | Pinned to | Values |
|-------|------|-----------|--------|
| *Concept type*, *Gameplay type*, … *Release type* (12 fields) | single select | its own issue type only | That family's spec types + `epic`, `task`, `chore`, `docs` |
| *Tier* | single select | all | `S`, `M`, `L` |
| *Spec status* | single select | all | `draft`, `clarifying`, `ready`, `approved`, `in-progress`, `verifying`, `done`, `archived`, `rejected` |
| *Pillars* | multi select | all | From the pillars table in `design/vision.md` |
| *Systems* | multi select | all | From the files in `design/systems/` |
| *Approval* | text | all | `@user · 2026-12-13 · b3:9f2c…` (who, when, content hash), written by `gamespec approve` |
| *Spec format* | number | none (hidden) | `1` |
| *Priority* (GitHub default) | single select | all | GitHub's default options |

Merging approver, date and hash into one *Approval* text field saves two field slots.

### Labels (cross-cutting only)

| Label | Values (examples) | Purpose |
|-------|-------------------|---------|
| `area:` | `player`, `combat`, `world-1`, `physics`, `visual`, `audio`, `loc`… | Ownership and bug sub-category; from `gamespec.toml` |
| `platform:` | `desktop`, `web`, `mobile`, `deck`, `console` | Platform-specific work |
| `agent:` | `claude`, `cursor`, `codex`, `human` | Who is executing |
| `needs:` | `human-review`, `playtest`, `art`, `audio` | Blocking human input |
| milestone | GitHub milestone (`vertical-slice`, `demo`) | Release grouping |

## Sources behind the families

| Change from the earlier 10 families | Evidence |
|-------------------------------------|----------|
| Presentation split into Art, Audio and Gameplay (feel, camera) | Godot's own CODEOWNERS has separate animation, audio, shaders, rendering and asset-pipeline teams ([godotengine/godot `.github/CODEOWNERS`](https://github.com/godotengine/godot/blob/master/.github/CODEOWNERS)) |
| Content split into World and Narrative | Cataclysm DDA labels keep Lore/Missions apart from Map/Mapgen ([CleverRaven/Cataclysm-DDA `.github/labeler.yml`](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/.github/labeler.yml)); writing is its own discipline in game trackers like HacknPlan *(not directly verified)* |
| Foundation + tooling → Tools; architecture → Tech | Godot's buildsystem/editor/tests teams vs. core; CDDA's `Code: Build` / `Code: Tooling` / `Code: Infrastructure` |
| Platform & Release split | Godot has one team per target platform; production stage models run concept → pre-production → production → alpha/beta → gold → live ops |
| balance → Gameplay; test → QA; crash/softlock kept as bug types | CDDA files `Game: Balance` as a game label; game QA taxonomies separate crash, progression blockers, performance and compliance |
| Mod support, achievements added | CDDA `Mods` and `Game: Achievements` labels |
| Meta removed | Not a discipline; GitHub sub-issues give the hierarchy |
