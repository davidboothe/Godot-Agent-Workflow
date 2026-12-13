# 03 · The Spec Format ("GameSpec")

> **Status:** Exploration draft · **Read time:** 10 min · **Next:** [04 · Issue types](04-issue-types.md)
> **Worked example:** [`examples/gamespec/changes/0042-player-dash/spec.md`](../examples/gamespec/changes/0042-player-dash/spec.md)

## TL;DR

- **One markdown file per change** (`spec.md`) plus an `assets/` folder. YAML frontmatter is for machines; fixed sections are for humans.
- **A fixed section order** (15 slots). The issue type and tier decide which slots are required, optional, or omitted.
- **Four inline markers** the tool understands: `REQ-…` IDs, `{tuning_param}` refs, `[?]` open questions, `GS-0042` spec links.
- **Typed blocks** for game visuals: `gspec-tuning`, `gspec-map`, `gspec-frames`, `gspec-scene`, `gspec-wire`, `gspec-shapes`.
- **Living docs + changes**: `systems/` describes the game as it is; `changes/` holds proposals as deltas; archiving merges them.

## Repository layout

```text
gamespec/
├── gspec.toml              # project config: id prefix, Godot version, language, platforms, rule overrides
├── constitution.md         # pillars + engineering rules every spec is checked against
├── systems/                # 📚 living truth, one file per system
│   ├── movement.md
│   ├── combat.md
│   └── enemies/slime.md
├── brainstorm/             # 🧠 loose idea docs; frontmatter only is validated
│   └── 2026-12-13-enemy-ideas.md
├── changes/                # 📐 in-flight specs
│   └── 0042-player-dash/
│       ├── spec.md
│       └── assets/
│           ├── hud-mockup.html
│           ├── hud-mockup.png     # generated, committed
│           └── test-room.svg      # generated, committed
└── archive/                # ✅ merged changes, kept for history
    └── 2026-12-20-0042-player-dash/
```

```mermaid
flowchart LR
    BR["brainstorm/*.md"] -->|"gspec promote"| CH["changes/NNNN-slug/spec.md"]
    CH -->|"gspec archive<br/>(after merge)"| AR["archive/"]
    CH -->|"deltas merged"| SY["systems/*.md"]
    SY -->|"read as context<br/>for next change"| CH
    CO["constitution.md"] -.->|"checked against"| CH
```

## Frontmatter

```yaml
---
gspec: 1                     # format version (required)
id: GS-0042                  # unique, prefix from gspec.toml (required)
title: Player dash           # ≤ 60 chars (required)
type: mechanic               # one of the issue types (required)
tier: M                      # S | M | L (required)
status: draft                # see lifecycle below (required)
pillars: [fast-movement]     # must exist in constitution.md
systems: [movement, player]  # living docs this change touches
depends_on: [GS-0040]
tracker:
  github: 42                 # issue number; filled in by `gspec sync`
approval:                    # written by `gspec approve`, never by hand
  by: null
  at: null
  hash: null                 # content hash; later edits are flagged as drift
---
```

The tool publishes a JSON Schema for the frontmatter, so editors and agents in any language can validate it without the CLI.

## Section anatomy

Every spec uses the **same headings in the same order**. Tiers and types switch slots on or off (see the [matrix](04-issue-types.md#required-sections-matrix)). An optional slot can be omitted, or kept with a one-line `N/A: reason`.

| # | Heading (exact) | Purpose | Primary visual | Reader |
|---|-----------------|---------|----------------|--------|
| 1 | `## TL;DR` | The 30-second card | V1 card + one hero visual | 👤 |
| 2 | `## Intent` | Player fantasy, pillar fit, why now | — (≤ 3 sentences) | 👤 |
| 3 | `## Scope` | In / Out / Later | 3-column table | 👤🤖 |
| 4 | `## Player Experience` | Stories, journey | `journey` / beat chart | 👤 |
| 5 | `## Behavior` | States, flows, rules (EARS + scenarios) | `stateDiagram`, `flowchart`, `gspec-frames` | 👤🤖 |
| 6 | `## Space` | Layouts, encounters, camera | `gspec-map`, zone map | 👤🤖 |
| 7 | `## Presentation` | UI, feedback cues, audio, assets | `gspec-wire` / mockup PNG, cue table, asset table | 👤🤖 |
| 8 | `## Tuning` | Every number | `gspec-tuning`, curves | 👤🤖 |
| 9 | `## Technical Approach` | Scenes, signals, data, decisions | `gspec-scene`, `classDiagram`, `sequenceDiagram`, decision table | 🤖👤 |
| 10 | `## Constraints` | Perf, platforms, a11y, save, net | Budget table | 🤖 |
| 11 | `## Verification` | Automated + playtest | Checklist table | 👤🤖 |
| 12 | `## Risks & Questions` | `[?]` list, assumptions, spikes | Risk table | 👤 |
| 13 | `## Tasks` | Vertical slices → sub-issues | Task table with REQ links | 🤖 |
| 14 | `## Agent Notes` | Files, gotchas, ordering (inside `<details>`) | — | 🤖 |
| 15 | `## Changelog` | Edits after approval | Table | 👤 |

> **Why one file instead of OpenSpec's four or Spec Kit's six?** Review speed. One scroll, fixed landmarks, and the agent-only parts collapsed. `gspec` can still *export* to the multi-file layout if an agent prefers it.

### The TL;DR card (fixed fields)

```markdown
## TL;DR

| | |
|---|---|
| **What** | Short burst of horizontal movement with brief invulnerability |
| **Why** | Pillar *fast-movement*: lets skilled players cut through combat |
| **Player sees** | Afterimage trail, whoosh, cooldown pip on HUD |
| **Size / risk** | M · medium (touches collision + state machine) |
| **Touches** | systems/movement · systems/player · HUD |
| **Review focus** | ① state diagram ② tuning ranges ③ HUD mockup |

![hero](assets/dash-states.svg)
```

**Review focus** tells the reviewer which two or three visuals matter most for this spec.

## Inline markers

| Marker | Example | Meaning | Checked |
|--------|---------|---------|---------|
| Requirement ID | `REQ-DASH-003` | Stable ID: `REQ-<AREA>-<NNN>` | unique; referenced by ≥ 1 verification row |
| Tuning ref | `{dash_distance}` | A number defined in the tuning block | must exist in `gspec-tuning` |
| Open question | `[?] Can you dash mid-air twice?` | Blocks `ready` | none left at `ready` or later |
| Spec link | `GS-0040` | Cross-spec reference | must resolve |
| Delta tag | `` `ADDED` `` `` `MODIFIED` `` `` `REMOVED` `` | How this rule changes the living doc | required on every REQ in `changes/` |
| Asset ref | `@asset:sfx_dash_whoosh` | Links to the asset table | must exist in the table |

## Requirements: EARS + scenarios

Each rule is an H3 with ID, short name and delta tag, then **one EARS sentence**, then **scenarios**:

```markdown
### REQ-DASH-001 · Dash on input `ADDED`
WHEN the player presses `dash` WHILE in state `Idle|Run|Jump|Fall` AND `dash_ready`
THE player SHALL travel {dash_distance} over {dash_duration} in the held direction.

- **Scenario: grounded dash right.** GIVEN player idle on floor facing right ·
  WHEN `dash` pressed with no direction held · THEN player moves +{dash_distance} x
  and ends in `Idle`.
- **Scenario: blocked by wall.** GIVEN a wall 1 tile ahead · WHEN `dash` pressed ·
  THEN player stops flush against the wall and never overlaps it.
```

EARS keywords map onto game logic:

| EARS | Game reading | Example |
|------|--------------|---------|
| `WHEN` | Input / event | WHEN `attack` pressed… |
| `WHILE` | Current state | WHILE airborne… |
| `IF … THEN` | Unwanted / edge case | IF the player is stunned THEN dash input SHALL be buffered for {buffer_window}. |
| `WHERE` | Optional feature / setting | WHERE *reduced motion* is enabled the afterimage SHALL be disabled. |
| *(none)* | Always true | The dash SHALL never pass through `world` collision. |

## Typed blocks (game visuals as text)

All typed blocks are **readable as plain text on GitHub** and render to SVG with `gspec render`.

<details open>
<summary><b><code>gspec-tuning</code></b>: every number, with units and ranges</summary>

````markdown
```gspec-tuning
dash_distance:  { default: 96,  unit: px, min: 48,  max: 160, export: Player.dash_distance }
dash_duration:  { default: 0.16, unit: s, min: 0.08, max: 0.3, export: Player.dash_duration }
dash_cooldown:  { default: 0.6, unit: s,  min: 0.2, max: 2.0, export: Player.dash_cooldown }
iframe_window:  { default: 0.1, unit: s,  min: 0,   max: 0.16, note: "≤ dash_duration" }
```
````

Checks: default within `[min, max]`; units from an allow-list; `export` target matches an `@export` var in code (drift detection); simple constraints such as `≤ dash_duration`.
</details>

<details>
<summary><b><code>gspec-map</code></b>: tile layouts and blockouts</summary>

````markdown
```gspec-map
title: Dash test room
tile: 16px
legend:
  "#": wall
  ".": air
  "=": floor
  "P": player spawn
  "^": spikes
  "E": enemy slime
  "|": one-way gate
---
####################
#..................#
#P.....^^^^^.....E.#
#====..=====..=====#
####################
```
````

Checks: every glyph in the legend; rows the same width; optional metric rules (for example, a spike run of 5 tiles = 80 px must be ≤ `{dash_distance}`).
</details>

<details>
<summary><b><code>gspec-frames</code></b>: timing as a bar</summary>

````markdown
```gspec-frames
fps: 60
dash:   startup 2 | active 10 [iframes 6] | recovery 4
attack: startup 5 | active 3 [hitbox] | recovery 12 [cancel: dash]
```
````

Renders as a horizontal frame bar. Checks: frames ↔ seconds agree with the tuning block.
</details>

<details>
<summary><b><code>gspec-scene</code></b>: Godot node trees</summary>

````markdown
```gspec-scene
Player (CharacterBody2D) script=player.gd
├─ Sprite (AnimatedSprite2D)
├─ Hurtbox (Area2D) layer=player_hurt
│  └─ Shape (CollisionShape2D)
├─ DashTimer (Timer) one_shot=true
└─ AfterimageEmitter (GPUParticles2D) +new
```
````

Checks: node classes are real Godot classes (for the pinned engine version); `+new`, `~changed` and `-removed` markers show the delta; can diff against the real `.tscn`.
</details>

<details>
<summary><b><code>gspec-wire</code></b>: low-fi UI wireframes</summary>

````markdown
```gspec-wire
screen: HUD  1920x1080
anchor top-left  320x48   HealthBar      states: full|low|critical
anchor top-left  +0+56    DashPips (x2)  states: ready|cooling
anchor bottom    600x40   Subtitle       states: hidden|shown
```
````

Renders as boxes with labels. For hi-fi, use `assets/*.html`; `gspec render` screenshots it through headless Chromium.
</details>

<details>
<summary><b><code>gspec-shapes</code></b>: hitboxes and collision layers</summary>

````markdown
```gspec-shapes
unit: px
body:    rect 12x28 at 0,0
hurtbox: rect 10x24 at 0,2  layer=player_hurt mask=enemy_hit
```
````
</details>

## Fixed tables

Some sections use markdown tables with **exact column headers**. The checker validates the headers and the cell formats.

| Table | Section | Columns |
|-------|---------|---------|
| Scope | Scope | `In` · `Out` · `Later` |
| Feedback cues | Presentation | `Event` · `VFX` · `SFX` · `Shake/Hitstop` · `Haptic` |
| Assets | Presentation | `ID` · `Type` · `State` (placeholder/wip/final) · `Path` · `License` |
| Input | Player Experience | `Action` · `KB/M` · `Gamepad` · `Touch` · `Buffer` |
| Decisions | Technical Approach | `Decision` · `Chosen` · `Rejected` · `Why` |
| Budget | Constraints | `Metric` · `Budget` · `Platform` |
| Verification | Verification | `ID` · `Covers` · `Kind` (auto/playtest/manual) · `Pass when` |
| Tasks | Tasks | `#` · `Slice` · `Covers` · `Depends` · `Size` |
| Risks | Risks & Questions | `Risk` · `Likelihood` · `Impact` · `Mitigation` |

## Tiers

```mermaid
flowchart LR
    S["<b>S · Quick</b><br/>bug, tweak, chore<br/>TL;DR · Scope · Behavior/Repro · Verification"]
    M["<b>M · Standard</b><br/>feature, enemy, screen<br/>+ Player Exp · Presentation · Tuning · Tech · Tasks"]
    L["<b>L · System / Epic</b><br/>new system, boss, setup<br/>+ Constraints · Risks · child specs · ADR"]
    S --> M --> L
```

`gspec check` suggests bumping the tier when a spec outgrows it: for example, more than 8 REQs or more than 3 systems touched at S/M.

## Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> clarifying: has [?] markers
    clarifying --> draft: answered
    draft --> ready: gspec check passes, 0 [?]
    ready --> approved: human runs gspec approve (hash stored)
    approved --> in_progress: first task started
    in_progress --> verifying: all tasks merged
    verifying --> done: auto + playtest pass
    verifying --> in_progress: playtest fails
    done --> archived: gspec archive (deltas → systems/)
    approved --> draft: content edited (hash drift)
    draft --> rejected
    rejected --> [*]
    archived --> [*]
```

**Gates are deterministic:** `ready` requires a clean check; `approved` requires a human (the CLI refuses when it detects it is running non-interactively unless `--as-human` and a token are given, configurable); `done` requires every verification row ticked.

## Constitution

`constitution.md` holds the project's non-negotiables. It is short and checked by machine where possible.

```markdown
## Pillars
- fast-movement: Movement is the core joy; nothing should stop momentum for > 0.3 s.
- readable-combat: Every enemy attack is telegraphed ≥ 0.4 s.

## Engineering rules
- ENG-1 Language: GDScript (typed). C# only for perf-critical systems with an ADR.
- ENG-2 Every tunable number is an @export on a Resource or node.
- ENG-3 Scenes are composed; inheritance depth ≤ 2.
- ENG-4 Signals up, calls down.
```

Specs reference pillars by key. The checker can enforce numeric pillars against the tuning blocks (for example, telegraph ≥ 0.4 s).
