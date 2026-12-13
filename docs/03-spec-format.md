# 03 · The Spec Format ("GameSpec")

> **Status:** Exploration draft, updated for decisions D1–D10 · **Read time:** 10 min · **Next:** [04 · Issue types](04-issue-types.md)
> **Worked example:** [`examples/issues/42-player-dash.md`](../examples/issues/42-player-dash.md)

## TL;DR

- **The GitHub issue *is* the spec.** The issue body holds the whole spec, and nothing spec-related lives in the game's codebase except a small `gamespec.toml` config.
- **The issue number is the ID** (`#42`). A collapsed **TOML metadata block** sits at the top of the body; fixed sections follow for humans.
- **A fixed section order** (15 slots). The issue type and tier decide which slots are required, optional, or omitted.
- **Inline markers** the tool understands: `REQ-…` IDs, `{tuning_param}` refs, `[?]` open questions, `#42` issue links.
- **Typed blocks** for game visuals: `gamespec-tuning`, `gamespec-map`, `gamespec-frames`, `gamespec-scene`, `gamespec-wire`, `gamespec-shapes`.
- **Images live on a `gamespec-assets` branch**, which never merges into the code, and are linked from the issue (see [why not attachments](#images)).
- **Living docs are pinned issues:** a *constitution* issue and one *system* issue per game system. Closed change issues merge their deltas into them.

## Where everything lives

```mermaid
flowchart LR
    subgraph Issues["GitHub Issues: all specs"]
        CON["📌 #1 Constitution<br/>kind:constitution"]
        SYS["📌 #12 System: Movement<br/>kind:system"]
        BR["#37 Brainstorm<br/>kind:brainstorm"]
        CH["#42 Player dash<br/>type:mechanic"]
        T["#43–#48 Tasks<br/>(sub-issues of #42)"]
    end
    subgraph Branch["gamespec-assets branch (orphan)"]
        IMG["issue-42/hud-mockup.ready.png<br/>issue-42/states.svg"]
    end
    subgraph Code["main branch: the game"]
        CFG["gamespec.toml"]
        SRC["Player.cs, scenes, tests"]
    end
    BR -->|"gamespec promote"| CH
    CH -->|"gamespec slice"| T
    T -->|"PRs"| SRC
    CH -->|"gamespec archive (on close)<br/>deltas merged"| SYS
    CON -.->|"checked against"| CH
    IMG -.->|"linked by commit URL"| CH
    SRC -.->|"drift checks"| CH
```

| Thing | Lives in | Why |
|-------|----------|-----|
| Spec (change) | Issue body | Your decision: specs belong in GitHub, not the codebase |
| Spec ID | Issue number | No second numbering scheme |
| Type, tier, status | Metadata block, mirrored to labels | The block is the truth; labels make filtering and boards work |
| Tasks | Sub-issues | Native GitHub hierarchy, assignable to agents |
| Dependencies | Metadata `depends_on`, mirrored to GitHub "blocked by" | Visible in the GitHub UI |
| Constitution | One pinned issue (`kind:constitution`) | Reviewable and commentable like any spec |
| Living system docs | One pinned issue per system (`kind:system`) | Same tooling as specs; Mermaid renders |
| Images | `gamespec-assets` orphan branch | Stays out of the codebase; stable URLs (see below) |
| Tool config | `gamespec.toml` in the game repo | The CLI and CI need it next to the code it cross-checks |
| History and change control | Issue edit history + approval hash in the metadata | GitHub already records every body edit |

### Size limit

A GitHub issue body holds at most **65,536 characters**. The full dash example is about 15,000. Rule GS110 warns at 50,000 and errors at 60,000. The fix is always to **split**: an L-tier spec becomes an `epic` whose children are separate specs.

### Images

**Why not GitHub attachments?** GitHub's REST API has no endpoint for uploading issue attachments; drag-and-drop only works in the web UI. An agent or CI job can't attach images reliably. *(I'm confident about this, but it's worth a 10-minute spike to confirm before building.)*

**What happens instead:**

1. `gamespec render 42` produces PNG/SVG files.
2. It commits them to the orphan branch `gamespec-assets` under `issue-42/`, so they're never part of the game code, never merged, and never in `main`'s history.
3. It writes links pinned to that commit's SHA into the issue body: `https://github.com/OWNER/REPO/blob/<sha>/issue-42/hud.ready.png?raw=true`.
4. Old renders stay reachable through their SHAs, so editing a spec never breaks old comments.
5. HTML mockup **sources** live there too (`issue-42/hud-mockup.html`), so a mockup can be edited and re-rendered later.

You can still drag screenshots into an issue by hand (bug reports from a phone, for example). The checker accepts `user-attachments` links; it just can't create them.

## Metadata block

Collapsed at the very top of the issue body, so on GitHub it shows as one line, **▸ gamespec metadata**:

````markdown
<details><summary>gamespec metadata</summary>

```toml
gamespec = 1                          # format version (required)
type = "mechanic"                     # one of the issue types (required)
tier = "M"                            # S | M | L (required)
status = "draft"                      # see lifecycle below (required)
pillars = ["fast-movement"]           # keys from the constitution issue
systems = ["movement", "player"]      # system issues this change touches
depends_on = ["#40"]

[approval]                            # written by `gamespec approve`, never by hand
by = ""
at = ""
hash = ""                             # content hash; later edits are flagged as drift
```

</details>
````

- The title is the issue title (≤ 60 characters, rule GS111).
- **TOML** (your D2 pick). GitHub doesn't render `+++` frontmatter in issues, so it goes in a fenced `toml` block inside `<details>`. That keeps it collapsed for you and trivially parseable for the tool.
- The tool publishes a JSON Schema for the metadata, so agents in any language can validate it without the CLI.

## Working on a spec locally

Agents and editors are better at files than at API calls, so the CLI round-trips the issue:

```mermaid
sequenceDiagram
    participant A as Agent / you
    participant G as gamespec
    participant GH as GitHub issue #42
    A->>G: gamespec pull 42
    G->>GH: GET body (+ updated_at)
    G-->>A: .gamespec/work/42.md (git-ignored scratch)
    A->>A: edit, gamespec check 42 (offline)
    A->>G: gamespec push 42
    G->>GH: PATCH body only if updated_at is unchanged
    G-->>A: ✅ or "issue changed on GitHub: pull and merge"
```

The scratch folder is git-ignored, so specs never land in the codebase. `gamespec check 42` also works straight against the issue, with no local copy.

## Section anatomy

Every spec uses the **same headings in the same order**. Tiers and types switch slots on or off (see the [matrix](04-issue-types.md#required-sections-matrix)). An optional slot can be omitted, or kept with a one-line `N/A: reason`.

| # | Heading (exact) | Purpose | Primary visual | Reader |
|---|-----------------|---------|----------------|--------|
| 1 | `## TL;DR` | The 30-second card | V1 card + one hero visual | 👤 |
| 2 | `## Intent` | Player fantasy, pillar fit, why now | — (≤ 3 sentences) | 👤 |
| 3 | `## Scope` | In / Out / Later | 3-column table | 👤🤖 |
| 4 | `## Player Experience` | Stories, journey | `journey` / beat chart | 👤 |
| 5 | `## Behavior` | States, flows, rules (EARS + scenarios) | `stateDiagram`, `flowchart`, `gamespec-frames` | 👤🤖 |
| 6 | `## Space` | Layouts, encounters, camera | `gamespec-map`, zone map | 👤🤖 |
| 7 | `## Presentation` | UI, feedback cues, audio, assets | `gamespec-wire` / mockup PNG, cue table, asset table | 👤🤖 |
| 8 | `## Tuning` | Every number | `gamespec-tuning`, curves | 👤🤖 |
| 9 | `## Technical Approach` | Scenes, signals, data, decisions | `gamespec-scene`, `classDiagram`, `sequenceDiagram`, decision table | 🤖👤 |
| 10 | `## Constraints` | Perf, platforms, a11y, save, net | Budget table | 🤖 |
| 11 | `## Verification` | Automated + playtest | Checklist table | 👤🤖 |
| 12 | `## Risks & Questions` | `[?]` list, assumptions, spikes | Risk table | 👤 |
| 13 | `## Tasks` | Vertical slices → sub-issues | Task table with REQ links | 🤖 |
| 14 | `## Agent Notes` | Files, gotchas, ordering (inside `<details>`) | — | 🤖 |
| 15 | `## Changelog` | Edits after approval | Table | 👤 |

> **Why one issue instead of OpenSpec's four files or Spec Kit's six?** Review speed, and it's where you already are on your phone: one scroll, fixed landmarks, agent-only parts collapsed.

### The TL;DR card (fixed fields)

```markdown
## TL;DR

| | |
|---|---|
| **What** | Short burst of horizontal movement with brief invulnerability |
| **Why** | Pillar *fast-movement*: lets skilled players cut through combat |
| **Player sees** | Afterimage trail, whoosh, cooldown pip on HUD |
| **Size / risk** | M · medium (touches collision + state machine) |
| **Touches** | #12 movement · player · hud |
| **Review focus** | ① state diagram ② tuning ranges ③ HUD mockup |

![hero](https://github.com/OWNER/REPO/blob/<sha>/issue-42/dash-states.svg?raw=true)
```

**Review focus** tells the reviewer which two or three visuals matter most for this spec.

## Inline markers

| Marker | Example | Meaning | Checked |
|--------|---------|---------|---------|
| Requirement ID | `REQ-DASH-003` | Stable ID: `REQ-<AREA>-<NNN>` | unique; referenced by ≥ 1 verification row |
| Tuning ref | `{dash_distance}` | A number defined in the tuning block | must exist in `gamespec-tuning` |
| Open question | `[?] Can you dash mid-air twice?` | Blocks `ready` | none left at `ready` or later |
| Issue link | `#40` | Cross-spec reference (native GitHub link) | must resolve to an open or archived spec |
| Delta tag | `` `ADDED` `` `` `MODIFIED` `` `` `REMOVED` `` | How this rule changes the living doc | required on every REQ in a change issue |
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

All typed blocks are **readable as plain text on GitHub** and render to SVG with `gamespec render`.

<details open>
<summary><b><code>gamespec-tuning</code></b>: every number, with units and ranges</summary>

````markdown
```gamespec-tuning
dash_distance:  { default: 96,  unit: px, min: 48,  max: 160, export: Player.dash_distance }
dash_duration:  { default: 0.16, unit: s, min: 0.08, max: 0.3, export: Player.dash_duration }
dash_cooldown:  { default: 0.6, unit: s,  min: 0.2, max: 2.0, export: Player.dash_cooldown }
iframe_window:  { default: 0.1, unit: s,  min: 0,   max: 0.16, note: "≤ dash_duration" }
```
````

Checks: default within `[min, max]`; units from an allow-list; `export` target matches an `[Export]` property in C# code (drift detection); simple constraints such as `≤ dash_duration`.
</details>

<details>
<summary><b><code>gamespec-map</code></b>: tile layouts and blockouts</summary>

````markdown
```gamespec-map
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
<summary><b><code>gamespec-frames</code></b>: timing as a bar</summary>

````markdown
```gamespec-frames
fps: 60
dash:   startup 2 | active 10 [iframes 6] | recovery 4
attack: startup 5 | active 3 [hitbox] | recovery 12 [cancel: dash]
```
````

Renders as a horizontal frame bar. Checks: frames ↔ seconds agree with the tuning block.
</details>

<details>
<summary><b><code>gamespec-scene</code></b>: Godot node trees</summary>

````markdown
```gamespec-scene
Player (CharacterBody2D) script=Player.cs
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
<summary><b><code>gamespec-wire</code></b>: low-fi UI wireframes</summary>

````markdown
```gamespec-wire
screen: HUD  1920x1080
anchor top-left  320x48   HealthBar      states: full|low|critical
anchor top-left  +0+56    DashPips (x2)  states: ready|cooling
anchor bottom    600x40   Subtitle       states: hidden|shown
```
````

Renders as boxes with labels. For hi-fi, write an HTML mockup; `gamespec render` screenshots it through headless Chromium.
</details>

<details>
<summary><b><code>gamespec-shapes</code></b>: hitboxes and collision layers</summary>

````markdown
```gamespec-shapes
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

`gamespec check` suggests bumping the tier when a spec outgrows it: for example, more than 8 REQs or more than 3 systems touched at S/M.

## Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> clarifying: has [?] markers
    clarifying --> draft: answered
    draft --> ready: gamespec check passes, 0 [?]
    ready --> approved: gamespec approve --yes (hash stored)
    approved --> in_progress: first task started
    in_progress --> verifying: all tasks merged
    verifying --> done: auto + playtest pass
    verifying --> in_progress: playtest fails
    done --> archived: gamespec archive (deltas → system issues), issue closed
    approved --> draft: content edited (hash drift)
    draft --> rejected: issue closed as not planned
    rejected --> [*]
    archived --> [*]
```

**Gates:** `ready` requires a clean check. `approved` requires an explicit `gamespec approve <n> --yes`; per your D5 pick, **anyone can run it, with the flag**, and the tool records who did it and the content hash. `done` requires every verification row to have a result.

A GitHub Action re-runs `gamespec check` on every issue edit (`issues: [opened, edited]`), updates the `status:` label, and posts or updates one check-result comment. That way the gates work even when someone edits the issue from the GitHub app.

## Constitution

The pinned **constitution issue** (`kind:constitution`) holds the project's non-negotiables. It is short and checked by machine where possible. Example: [`examples/issues/1-constitution.md`](../examples/issues/1-constitution.md).

| Key | Pillar | Measurable guard |
|-----|--------|------------------|
| `fast-movement` | Movement is the core joy. | No forced stop > 0.3 s outside cutscenes |
| `readable-combat` | Every threat is telegraphed and fair. | Enemy telegraph ≥ 0.4 s |

| ID | Engineering rule |
|----|------------------|
| ENG-1 | C# for all game code (decision D6). |
| ENG-2 | Every tunable number is an `[Export]` property on a node or `Resource`. |
| ENG-3 | Scenes are composed; inheritance depth ≤ 2. |
| ENG-4 | Signals up, calls down. |

Specs reference pillars by key. The checker can enforce numeric pillars against the tuning blocks (for example, telegraph ≥ 0.4 s).
