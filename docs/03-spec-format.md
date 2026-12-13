# 03 · The Spec Format ("GameSpec")

> **Status:** Exploration draft, updated for decision rounds 1–3 · **Read time:** 10 min · **Next:** [04 · Issue types](04-issue-types.md)
> **Worked example:** [`examples/issues/42-player-dash.md`](../examples/issues/42-player-dash.md)

## TL;DR

- **The GitHub issue *is* the spec.** The issue body holds the whole spec while it is being designed and built.
- **Metadata lives in native GitHub fields:** issue type, custom issue fields (the family's spec type, Tier, Spec status, Pillars…), sub-issues and "blocked by" dependencies. The issue body stays pure content.
- **Design truth lives in the game repo, not a wiki:** `design/vision.md` (pillars), `design/systems/*.md` (one living doc per system) and engineering rules in `AGENTS.md`. A PR that implements a spec updates the system doc in the same PR, so docs and code can't drift apart and both get reviewed together.
- **A fixed section order** (15 slots). The issue type and tier decide which slots are required, optional, or omitted.
- **Inline markers** the tool understands: `REQ-…` IDs, `{tuning_param}` refs, `[?]` open questions, `#42` issue links.
- **Typed blocks** for game visuals: `gamespec-tuning` (TOML), `gamespec-map`, `gamespec-frames`, `gamespec-scene`, `gamespec-wire`, `gamespec-shapes`.
- **Images and videos are real issue attachments** (`user-attachments`), uploaded by gamespec the same way `gh --attach` does. CI never posts media; it runs checks and tests. See [Images and videos](#images-and-videos).

## Where everything lives

```mermaid
flowchart LR
    subgraph Issues["GitHub Issues: all specs"]
        BR["#37 Brainstorm<br/>type: Concept"]
        CH["#42 Player dash<br/>type: Gameplay · Gameplay type: mechanic"]
        T["#43–#48 Tasks<br/>(sub-issues of #42)"]
    end
    subgraph Code["Game repo (main)"]
        AG["AGENTS.md: engineering rules"]
        CON["design/vision.md: pillars"]
        SYS["design/systems/movement.md"]
        CFG["gamespec.toml"]
        SRC["Player.cs, scenes, tests"]
    end
    subgraph MB["Branch mockups/42 (temporary)"]
        IMG["hud-mockup.html"]
    end
    BR -->|"gamespec promote"| CH
    CH -->|"gamespec slice"| T
    T -->|"PRs: Closes #44"| SRC
    T -->|"same PR applies deltas"| SYS
    CON -.->|"checked against"| CH
    IMG -.->|"rendered PNG → attached"| CH
    SRC -.->|"drift checks"| CH
```

| Thing | Lives in | Notes |
|-------|----------|-------|
| Spec content | Issue body | D3/D4 |
| Spec ID | Issue number | `#42` |
| Family | Native **issue type** (12: Concept, Gameplay, World, Narrative, Art, Audio, UI/UX, Tech, Tools, QA, Platform, Release) | Colored chip everywhere in GitHub |
| Spec type | One single-select field per family (*Gameplay type*, *Art type*…), pinned to that issue type | 4–12 options each; see [04](04-issue-types.md#fields) |
| Tier, status | Custom fields **Tier**, **Spec status** (single select) | Editable from the GitHub UI; the Action re-checks on change |
| Pillars, systems | Custom fields **Pillars**, **Systems** (multi select) | Options synced from `design/vision.md` and `design/systems/` by `gamespec init`/`sync-fields` |
| Approval | Custom field **Approval** (text: who · when · content hash) | Written by `gamespec approve`, never by hand |
| Format version | Custom field **Spec format** (number) | For `gamespec migrate` |
| Tasks | Sub-issues | Native hierarchy, assignable to agents |
| Dependencies | Native "blocked by" | REST: `issues/{n}/dependencies/blocked_by` |
| Vision, pillars | `design/vision.md` in the game repo | W1; changed by PR, reviewed like code |
| Engineering rules | `AGENTS.md` in the game repo (`CLAUDE.md` holds `@AGENTS.md`) | Every agent reads it automatically |
| Living system docs | `design/systems/<name>.md` in the game repo | W2; updated in the same PR as the code (ENG-6, GS209) |
| Rendered images, videos | Issue attachments (`user-attachments`) | See below. Never committed, never posted by CI |
| HTML mockup sources | Temporary branch `mockups/<n>`, deleted when the spec closes | W3; reusable templates go in `design/mockups/templates/` |
| Tool config | `gamespec.toml` in the game repo | The CLI and CI need it next to the code they cross-check |

> **Verified against GitHub's REST API description (Dec 2026):** personal accounts *and* orgs can define issue types (`/user/issue-types`) and custom issue fields (`/user/issue-fields`: text, number, date, single select, multi select). Issues expose `type`, `issue_field_values`, sub-issues and dependencies. Setting field values needs push access. For a public repo, fields should use `visibility = "all"`.

### Size limit

A GitHub issue body holds at most **65,536 characters**. The full dash example is about 15,000. Rule GS110 warns at 50,000 and errors at 60,000. The fix is always to **split**: an L-tier spec becomes an `epic` whose children are separate specs.

### Images and videos

**Agents can attach images and videos exactly like a person.** Since GitHub CLI v2.99 (August 2026), `gh issue create|edit|comment --attach <file>` uploads to GitHub's own `user-attachments` storage with an ordinary token, and rewrites local `![alt](./shot.png)` references in the body to the uploaded URL. *(Verified: [GitHub docs](https://github.com/github/docs/blob/main/content/github-cli/github-cli/attaching-files-with-github-cli.md), `cli/cli` `internal/attachments/client.go`.)*

```mermaid
flowchart LR
    W["scratch file<br/>![HUD](./hud.ready.png)<br/>./clip.mp4"] -->|"gamespec push 42"| U["upload each local file<br/>uploads.github.com/user-attachments/assets"]
    U --> R["body rewritten to<br/>github.com/user-attachments/assets/&lt;uuid&gt;"]
    R --> I["issue #42: images inline,<br/>videos with a player"]
```

| Route | Images inline | Videos with a player | Works with | Notes |
|-------|:---:|:---:|-----------|-------|
| **`user-attachments` upload** (default) | ✅ | ✅ | User tokens with **push access**: your `gh auth` token, a fine-grained PAT, Copilot/Claude agents running as you | The same thing drag-and-drop does. Private-repo uploads are visible only to people with access; public-repo uploads are effectively public |
| CI | — | — | Actions `GITHUB_TOKEN` | **CI never posts media (Q1).** It runs checks and tests. (`GITHUB_TOKEN` also gets 404 on the upload endpoint today, cli/cli#14309) |

- **Supported types:** png, jpg, gif, webp, svg, mp4, mov, webm. Size limit: 10 MB (free plans), up to 100 MB for video on paid plans. Use H.264 for video.
- **Videos must come from `user-attachments`.** GitHub strips `<video>` tags pointing anywhere else, and externally hosted videos only show as links. A video URL needs its own paragraph to get a player.
- **HTML mockup sources** can't be attachments (wrong file type). They go on a temporary `mockups/42` branch (`hud-mockup.html`), and the rendered PNGs are attached to the issue. When the spec closes, the branch is deleted; anything worth reusing is first copied to `design/mockups/templates/`.
- **How gamespec uploads:** it calls the same endpoint gh uses, or shells out to `gh ≥ 2.99` (see [07](07-tooling-architecture.md)). The endpoint isn't in the public REST description, so `gamespec doctor` checks that the current token can upload and says so plainly if it can't.

## No metadata block in the body

Because native fields hold the metadata (R3), the issue body is **pure content**: TL;DR first, nothing machine-only on top. When an agent pulls a spec, gamespec puts the fields into the scratch file as a TOML header (D2), and `push` writes them back to the fields:

````markdown
+++
# .gamespec/work/42.md: local scratch only; on GitHub these are native fields
issue = 42
title = "Player dash"
issue_type = "Gameplay"
spec_type = "mechanic"
tier = "M"
status = "ready"
pillars = ["fast-movement", "readable-combat"]
systems = ["movement", "player", "hud"]
blocked_by = [40]
+++

## TL;DR
…
````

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

![hero](https://github.com/user-attachments/assets/<uuid>)
```

**Review focus** tells the reviewer which two or three visuals matter most for this spec.

## Inline markers

| Marker | Example | Meaning | Checked |
|--------|---------|---------|---------|
| Requirement ID | `REQ-DASH-003` | Stable ID: `REQ-<AREA>-<NNN>` | unique; referenced by ≥ 1 verification row |
| Tuning ref | `{dash_distance}` | A number defined in the tuning block | must exist in `gamespec-tuning` |
| Open question | `[?] Can you dash mid-air twice?` | Blocks `ready` | none left at `ready` or later |
| Issue link | `#40` | Cross-spec reference (native GitHub link) | must resolve to an open or archived spec |
| Delta tag | `` `ADDED` `` `` `MODIFIED` `` `` `REMOVED` `` | How this rule changes the living system doc | required on every REQ in a change issue |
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
dash_distance =  { default = 96, unit = "px", min = 48, max = 160, export = "Player.DashDistance" }
dash_duration =  { default = 0.16, unit = "s", min = 0.08, max = 0.3, export = "Player.DashDuration" }
dash_cooldown =  { default = 0.6, unit = "s", min = 0.2, max = 2.0, export = "Player.DashCooldown" }
iframe_window =  { default = 0.1, unit = "s", min = 0, max = 0.16, note = "≤ dash_duration" }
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
    done --> archived: gamespec archive (system doc verified), issue closed
    approved --> draft: content edited (hash drift)
    draft --> rejected: issue closed as not planned
    rejected --> [*]
    archived --> [*]
```

**Gates:** `ready` requires a clean check. `approved` requires `gamespec approve <n> --yes`. Anyone can run it (D5), but whether an **agent** may approve is configurable per project and per tier (R5, `[approval]` in `gamespec.toml`). The tool records who approved and the content hash in the approval fields. `done` requires every verification row to have a result.

A GitHub Action re-runs `gamespec check` on every issue edit (`issues: [opened, edited]`), updates the **Spec status** field, and posts or updates one check-result comment. That way the gates work even when someone edits the issue from the GitHub app.

## Pillars and engineering rules

The project's non-negotiables live in the game repo, where agents already look. **Pillars** go in [`design/vision.md`](../examples/repo/design/vision.md); **engineering rules** go in [`AGENTS.md`](../examples/repo/AGENTS.md), which Claude (via `CLAUDE.md` → `@AGENTS.md`), Cursor, Codex and Copilot all read. Both are short and checked by machine where possible.

| Key | Pillar | Measurable guard |
|-----|--------|------------------|
| `fast-movement` | Movement is the core joy. | No forced stop > 0.3 s outside cutscenes |
| `readable-combat` | Every threat is telegraphed and fair. | Enemy telegraph ≥ 0.4 s |

| ID | Engineering rule |
|----|------------------|
| ENG-1 | C# for all game code (D6). GDScript only for web-targeted games, decided in the setup spec (R6). |
| ENG-2 | Every tunable number is an `[Export]` property on a node or `Resource`. |
| ENG-3 | Scenes are composed; inheritance depth ≤ 2. |
| ENG-4 | Signals up, calls down. |

Specs reference pillars by key. The checker can enforce numeric pillars against the tuning blocks (for example, telegraph ≥ 0.4 s).
