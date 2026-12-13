# 04 · Issue Types

> **Status:** Exploration draft · **Read time:** 12 min (skim the tables) · **Next:** [05 · Workflow](05-workflow.md)

## TL;DR

- **70 issue types** in **10 families**. Each family shares a template; each type adds its own required visuals and tables.
- On GitHub, the **family** is the native issue type (10 types: Foundation … Meta) and the **fine type** is the custom field *Spec type* (`enemy`). Both are native data, not labels (R3).
- Tier and status are custom fields too. Labels are kept only for things that cut across types (area, platform, agent, needs).
- Not every type needs a full spec: **S-tier** types (chore, small bug, typo) get a 4-section mini-spec.

## Families at a glance

```mermaid
mindmap
  root((Issue types))
    🏗️ Foundation
      setup
      architecture
      conventions
      pipeline
      dependency
      engine-upgrade
    🧭 Discovery
      vision
      brainstorm
      spike
      prototype
    🎮 Gameplay
      mechanic
      ability
      enemy
      boss
      npc
      interactable
      game-mode
      progression
      economy
    🗺️ Content
      blockout
      level
      encounter
      item
      narrative
      quest
      tutorial
      cutscene
    🖥️ Interface
      ui-screen
      hud
      ui-flow
      settings
      input
      accessibility
      localization
    ✨ Presentation
      art-asset
      animation
      vfx
      audio
      music
      game-feel
      camera
      lighting
    ⚙️ Systems & Tech
      system
      save
      networking
      ai-system
      physics
      performance
      refactor
      tooling
      test
      telemetry
    🚀 Platform & Release
      platform
      integration
      release
      store-assets
      compliance
      build-ops
    🐛 Quality
      bug
      crash
      regression
      softlock
      exploit
      balance
      playtest-finding
      perf-regression
    📦 Meta
      epic
      task
      chore
      docs
```

## Which type is this? (decision tree)

```mermaid
flowchart TD
    A{"Is something broken<br/>that used to work or<br/>was specced?"} -->|yes| Q{"Crash / hang?"}
    Q -->|yes| crash
    Q -->|no| Q2{"Worked before<br/>a recent change?"}
    Q2 -->|yes| regression
    Q2 -->|no| Q3{"Player stuck /<br/>can't progress?"}
    Q3 -->|yes| softlock
    Q3 -->|no| Q4{"Player gains an<br/>unintended advantage?"}
    Q4 -->|yes| exploit
    Q4 -->|no| bug
    A -->|no| B{"Do we know<br/>what to build?"}
    B -->|"no, exploring"| C{"Need code<br/>to find out?"}
    C -->|"no"| brainstorm
    C -->|"yes, is it fun?"| prototype
    C -->|"yes, can it work?"| spike
    B -->|yes| D{"Is it a numbers<br/>change only?"}
    D -->|yes| balance
    D -->|no| E{"Who notices it?"}
    E -->|"player, via a verb"| mechanic
    E -->|"player, via a thing<br/>in the world"| F["enemy · item · level ·<br/>encounter · interactable"]
    E -->|"player, via screens"| G["ui-screen · hud · settings"]
    E -->|"player, via senses"| H["vfx · audio · animation ·<br/>game-feel · camera"]
    E -->|"only developers"| I["system · refactor · tooling ·<br/>pipeline · architecture"]
    E -->|"the platform / store"| J["platform · release ·<br/>store-assets · compliance"]
```

---

## The full catalog

Columns: **Tier** = default tier · **GH** = native GitHub issue type it maps to · **Must-have visuals** = blocks the checker requires.

### 🏗️ Foundation: the project's skeleton

| Type | What it covers | Godot examples | Tier | GH | Must-have visuals |
|------|----------------|----------------|:----:|:--:|-------------------|
| `setup` | Bootstrapping a new game project | Godot version, .NET/C# project setup, renderer (Forward+/Mobile/Compatibility), folder layout, autoloads, base classes, physics layers, InputMap skeleton, `gamespec` init | L | Feature | Folder tree, `classDiagram` of base classes, `gamespec-scene` for main scene, decision table |
| `architecture` | A cross-cutting technical decision (ADR) | State machine pattern, event bus autoload, scene manager, Resource-based data, composition vs. inheritance | M | Feature | Decision table, `classDiagram` or `sequenceDiagram` |
| `conventions` | Coding and content standards | Naming, C# style (nullable, analyzers), signal naming, folder rules, scene ownership | S | Task | Before/after code table |
| `pipeline` | CI, build and test automation | GitHub Actions export, gdUnit4/GUT setup, `dotnet format` + analyzers, `gamespec check` in CI, export presets | M | Task | `flowchart` of the pipeline |
| `dependency` | Adding or upgrading an addon or library | Asset Library addon, GDExtension, Dialogic, Phantom Camera, LimboAI | S | Task | Decision table (alternatives), license row |
| `engine-upgrade` | Moving to a new Godot version | 4.4 → 4.5 deprecations, `.tscn` format changes, C# SDK bumps | M | Task | Risk table, affected-scenes list |

### 🧭 Discovery: deciding what to build

| Type | What it covers | Output | Tier | GH | Must-have visuals |
|------|----------------|--------|:----:|:--:|-------------------|
| `vision` | Pillars, core loop, target audience, one-pager | Updates `constitution.md` | L | Feature | Core loop `flowchart`, pillar table, reference board |
| `brainstorm` | Open-ended ideation (not buildable) | Idea cards → promoted to specs | — | — | Idea card table; `quadrantChart` recommended |
| `spike` | Time-boxed technical question: *can it work?* | Findings + recommendation (+ ADR) | S | Task | Options table with evidence |
| `prototype` | Throwaway playable: *is it fun?* | Playtest notes, go/no-go | M | Feature | Playtest result table; core-loop flow |

### 🎮 Gameplay: what the player does

| Type | What it covers | Examples | Tier | GH | Must-have visuals |
|------|----------------|----------|:----:|:--:|-------------------|
| `mechanic` | A player verb | Dash, wall-jump, parry, grapple, crouch | M | Feature | `stateDiagram`, `gamespec-tuning`, cue table; `gamespec-frames` if timed |
| `ability` | Unlockable power or skill on existing mechanics | Double-jump upgrade, fireball spell, passive buff | M | Feature | `gamespec-tuning`, cue table, unlock condition |
| `enemy` | Hostile character behavior and stats | Slime, archer, turret | M | Feature | `stateDiagram`, AI decision `flowchart`, `gamespec-tuning`, `gamespec-shapes` |
| `boss` | Multi-phase scripted encounter | Phase transitions, arena, telegraphs | L | Feature | Phase `stateDiagram`, attack `gamespec-frames`, arena `gamespec-map`, beat chart |
| `npc` | Friendly or neutral characters | Shopkeeper, companion, villager schedules | M | Feature | `stateDiagram`, interaction `flowchart` |
| `interactable` | World objects with behavior | Doors, levers, chests, hazards, moving platforms, checkpoints | S/M | Feature | `stateDiagram`, `gamespec-shapes` |
| `game-mode` | Rules of a mode or a run | Roguelike run structure, time trial, survival waves, permadeath | L | Feature | Mode loop `flowchart`, win/lose `stateDiagram` |
| `progression` | Unlocks, XP, skill trees, meta-progression | Level-up curve, skill tree, NG+ | M/L | Feature | Unlock graph, `xychart` curve, `gamespec-tuning` |
| `economy` | Currencies, shops, sources and sinks | Coins, crafting materials, shop prices | M/L | Feature | `sankey` of sources/sinks, `gamespec-tuning`, `pie` for drop weights |

### 🗺️ Content: places, things and stories

| Type | What it covers | Examples | Tier | GH | Must-have visuals |
|------|----------------|----------|:----:|:--:|-------------------|
| `blockout` | Grey-box geometry and flow, no art | Level 1-1 grey-box, hub layout, combat arena metrics | M | Feature | `gamespec-map` or top-down image, metrics table, critical path |
| `level` | Full content pass on a level | Enemies, pickups, secrets, set dressing, lighting | M/L | Feature | `gamespec-map`, beat chart, encounter list |
| `encounter` | A specific arrangement of challenges | Ambush room, wave 3, platforming gauntlet | S/M | Feature | `gamespec-map` with spawns, wave table |
| `item` | Data entries using existing systems | New sword, potion, key, collectible | S | Feature | Stats row (`gamespec-tuning`), icon asset row |
| `narrative` | Story beats and dialogue | Intro dialogue, lore entries, barks | M | Feature | Dialogue `flowchart`, localization key table |
| `quest` | Objectives with state | Fetch quest, multi-step questline | M | Feature | Quest `stateDiagram`, dependency graph |
| `tutorial` | Teaching the player | First-time dash prompt, onboarding level | M | Feature | Teaching beat chart, prompt mockup |
| `cutscene` | Scripted or cinematic sequences | Boss intro, ending, in-engine camera move | M | Feature | Shot list table, `sequenceDiagram` / `gantt` timeline |

### 🖥️ Interface: screens, controls, reach

| Type | What it covers | Examples | Tier | GH | Must-have visuals |
|------|----------------|----------|:----:|:--:|-------------------|
| `ui-screen` | One menu or screen | Pause menu, inventory, shop, game over | M | Feature | `gamespec-wire` or mockup PNG, element-state table, focus order |
| `hud` | In-game overlay elements | Health bar, cooldown pips, minimap, damage numbers | M | Feature | Mockup PNG over a gameplay screenshot, state table |
| `ui-flow` | Navigation across screens | Title → Save select → Game; pause stack | M | Feature | Navigation `flowchart` (each screen has a back edge) |
| `settings` | Options and persistence | Volume, resolution, rebinding, language | M | Feature | `gamespec-wire`, settings table (key, type, default, persisted) |
| `input` | Controls, devices, rebinding | Gamepad support, touch controls, input buffering | M | Feature | Input table, device diagram |
| `accessibility` | Reach and comfort | Colorblind modes, subtitles, hold-to-toggle, assist mode | M | Feature | Option table, before/after mockups |
| `localization` | Languages and text | String extraction, CSV/PO, font fallback, RTL | M | Feature | Key table, text-overflow mockup |

### ✨ Presentation: look, sound, feel

| Type | What it covers | Examples | Tier | GH | Must-have visuals |
|------|----------------|----------|:----:|:--:|-------------------|
| `art-asset` | Sprites, models, tilesets and their integration | New tileset, character sprite sheet, import settings | S/M | Task | Asset table, reference board |
| `animation` | Animation sets and state blending | AnimationTree, blend spaces, sprite frame sets | M | Feature | Animation `stateDiagram`, `gamespec-frames` |
| `vfx` | Particles and shaders | Dash afterimage, hit sparks, water shader | S/M | Feature | Reference board, cue table |
| `audio` | Sound effects and buses | SFX set, footsteps by surface, bus layout | S/M | Feature | Cue table, bus `flowchart` |
| `music` | Music and adaptive scoring | Combat layers, stingers, crossfades | M | Feature | Music `stateDiagram` |
| `game-feel` | Juice and polish pass | Hitstop, screen shake, squash/stretch, coyote time | S/M | Feature | Cue table, `gamespec-tuning`, before/after GIF |
| `camera` | Framing and follow | Look-ahead, dead zone, room locks, shake | M | Feature | Camera zones diagram, `gamespec-tuning` |
| `lighting` | Lighting and environment | 2D lights, day/night, fog, WorldEnvironment | S/M | Feature | Reference board, before/after |

### ⚙️ Systems & Tech: runtime and engineering

| Type | What it covers | Examples | Tier | GH | Must-have visuals |
|------|----------------|----------|:----:|:--:|-------------------|
| `system` | A core runtime system | Inventory, damage/health, spawner, object pooling, scene loader | L | Feature | `classDiagram`, `sequenceDiagram`, data model |
| `save` | Persistence and migration | Save slots, autosave, versioned migration | M/L | Feature | Save-data `erDiagram`, save/load `sequenceDiagram` |
| `networking` | Multiplayer | Authority model, MultiplayerSynchronizer, lobby | L | Feature | Authority table, `sequenceDiagram` |
| `ai-system` | Shared AI frameworks | Behavior trees, navigation, perception, utility AI | L | Feature | `classDiagram`, decision `flowchart` |
| `physics` | Collision layers, custom physics | Layer matrix, slopes, moving platforms, Jolt | M | Feature | Layer matrix, `gamespec-shapes` |
| `performance` | Optimization work | Draw calls, pooling, MultiMesh, threading | M | Task | Budget table (before/after), profiler capture |
| `refactor` | Tech debt with no behavior change | Split god-node, nullable-reference pass | M | Task | Before/after `classDiagram` or `gamespec-scene` |
| `tooling` | Editor plugins, debug and cheat tools | Level-select cheat menu, `@tool` scripts, debug overlay | M | Task | `gamespec-wire` for tool UI |
| `test` | Test coverage or harness | gdUnit4/GUT suites, scene runners, input replay tests | S/M | Task | Coverage table (REQ → test) |
| `telemetry` | Analytics events for balancing | Death heatmaps, funnel events | M | Feature | Event table (name, payload, when) |

### 🚀 Platform & Release: shipping

| Type | What it covers | Examples | Tier | GH | Must-have visuals |
|------|----------------|----------|:----:|:--:|-------------------|
| `platform` | Porting and export targets | Web export, Android, Steam Deck verified, console | L | Feature | Platform constraint table, budget table |
| `integration` | Third-party SDKs and services | Steamworks (achievements, cloud saves), leaderboards, Discord RPC | M | Feature | `sequenceDiagram`, failure-mode table |
| `release` | A milestone build | Vertical slice, demo, Early Access, patch 1.0.1 | M | Task | Release checklist, scope table (in/cut) |
| `store-assets` | Marketing and store-page assets | Trailer capture, screenshots, capsule art, press kit | S/M | Task | Shot list, asset table with sizes |
| `compliance` | Licenses, ratings, certification | Asset license audit, age rating, privacy, platform cert | M | Task | Checklist table |
| `build-ops` | Distribution and versioning | Versioning scheme, changelogs, Steam depots, itch butler | S/M | Task | Pipeline `flowchart` |

### 🐛 Quality: when things go wrong

| Type | What it covers | Tier | GH | Must-have content |
|------|----------------|:----:|:--:|-------------------|
| `bug` | Behavior differs from spec or expectation | S | Bug | Repro steps, expected vs. actual, environment (Godot version, OS, build), REQ link if any |
| `crash` | Hard crash, freeze or hang | S | Bug | Repro, log/stack trace, frequency |
| `regression` | Used to work; a known change broke it | S | Bug | Last good build/commit, suspected change, test that should have caught it |
| `softlock` | Player can't progress | S | Bug | Repro, `gamespec-map` location, state at the time |
| `exploit` | Sequence break, cheese, dupe | S | Bug | Repro, intended vs. actual path, decision (fix / keep / embrace) |
| `balance` | Numbers feel wrong; no logic change | S | Task | Tuning diff (old → new), evidence (playtest/telemetry) |
| `playtest-finding` | Observation from a playtest | S | Task | Observation, severity, session link; triaged into another type |
| `perf-regression` | Frame time or memory got worse | S | Bug | Budget table before/after, capture, commit range |

### 📦 Meta: organizing work

| Type | What it covers | Tier | GH | Notes |
|------|----------------|:----:|:--:|-------|
| `epic` | Container for related specs | L | Feature | Child spec list + overall goal; uses GitHub sub-issues |
| `task` | A slice generated from a spec's Tasks table | — | Task | **Never authored directly**; created by `gamespec slice` and linked to its REQs |
| `chore` | Trivial maintenance | S | Task | Title + one-line why + done-when |
| `docs` | Documentation only | S | Task | What doc, for whom |

---

## Required sections matrix

**R** = required · **o** = optional · **—** = omitted · Section numbers follow [03 · Spec format](03-spec-format.md#section-anatomy).

| Family / tier | 1 TL;DR | 2 Intent | 3 Scope | 4 Player Exp | 5 Behavior | 6 Space | 7 Present. | 8 Tuning | 9 Tech | 10 Constr. | 11 Verify | 12 Risks | 13 Tasks | 14 Agent |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Foundation (L) | R | R | R | — | o | — | — | — | **R** | R | R | R | R | R |
| Discovery: spike/prototype | R | R | R | o | o | o | o | o | o | — | R (findings) | R | — | o |
| Gameplay (M) | R | R | R | R | **R** | o | **R** | **R** | R | o | R | o | R | R |
| Boss / game-mode (L) | R | R | R | R | **R** | **R** | R | R | R | R | R | R | R | R |
| Content (M) | R | R | R | o | o | **R** | R | o | o | o | R | o | R | R |
| Interface (M) | R | R | R | R | R | — | **R** | o | R | R (a11y) | R | o | R | R |
| Presentation (S/M) | R | o | R | o | o | o | **R** | R | o | o | R | — | R | o |
| Systems & Tech (L) | R | R | R | — | R | — | — | o | **R** | **R** | R | R | R | R |
| Platform & Release | R | R | R | — | o | — | o | — | R | **R** | R | R | R | o |
| Quality (S) | R | — | R (fix scope) | — | **R** (repro) | o | o | o | o | o | R | — | o | o |
| Meta: chore/docs (S) | R | — | R | — | — | — | — | — | — | — | R | — | — | — |

Section 15 (Changelog) appears automatically once a spec is approved.

## Fields and labels

| Field or label | Values (examples) | Purpose |
|--------|-------------------|---------|
| *Issue type* (native) | one of the 10 families | Grouping, colored chip |
| *Spec type* (field) | one of the 70 types (above) | Template selection |
| *Tier* (field) | `S`, `M`, `L` | Ceremony level |
| *Spec status* (field) | `draft`, `clarifying`, `ready`, `approved`, `in-progress`, `verifying`, `done`, `archived`, `rejected` | Lifecycle; the Action keeps it honest |
| *Priority* (field) | `p0`–`p3` | Ordering |
| `area:` | `player`, `combat`, `world-1`, `ui`, `audio`… | Ownership / filtering; from `gamespec.toml` |
| `platform:` | `desktop`, `web`, `mobile`, `deck`, `console` | Platform-specific work |
| `agent:` | `claude`, `cursor`, `codex`, `human` | Who is executing (and to compare later) |
| `needs:` | `human-review`, `playtest`, `art`, `audio` | Blocking human input |
| `milestone` | GitHub milestone (`vertical-slice`, `demo`) | Release grouping |
