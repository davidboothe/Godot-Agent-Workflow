# 06 · Validation: Deterministic vs. Agentic

> **Status:** Exploration draft · **Read time:** 6 min · **Next:** [07 · Tooling architecture](07-tooling-architecture.md)

## TL;DR

- **The tool checks shape, references, consistency and drift.** These are things with one right answer.
- **The agent judges design**: is it fun, is it scoped right, is it the best approach. The skill prompts guide that, but nothing hard-blocks on it.
- **You judge taste and intent.** The approve gate is human-only.
- Rules have stable IDs (`GS1xx`…), severities, and autofixes where safe, like a linter. Output is human text, JSON for agents, or SARIF for GitHub PR annotations.

## Who checks what

```mermaid
flowchart TB
    subgraph D["⚙️ Deterministic (gamespec, blocks)"]
        d1["Structure: sections, order, headings"]
        d2["Schema: issue fields, tables, typed blocks"]
        d3["References: REQ, {param}, GS-ids, assets, files"]
        d4["Consistency: frames ↔ seconds, ranges, weights = 100%"]
        d5["Drift: spec ↔ Godot project ↔ approval hash"]
        d6["Readability: paragraph length, visual presence"]
    end
    subgraph A["🤖 Agentic (skill prompts, advises)"]
        a1["Is the fantasy clear?"]
        a2["Missing edge cases?"]
        a3["Over-scoped? Should it split?"]
        a4["Better Godot approach?"]
        a5["Conflicts with existing design/systems docs?"]
    end
    subgraph H["👤 Human (approves)"]
        h1["Is it fun / on-vision?"]
        h2["Do the visuals match what I imagine?"]
        h3["Right priority?"]
    end
    D --> A --> H
```

## Rule catalog (initial)

**Severity:** ⛔ error (blocks `ready`) · ⚠️ warning · 💡 hint. **Fix:** 🔧 safe autofix available.

### GS1xx: Structure

| ID | Rule | Sev | Fix |
|----|------|:---:|:---:|
| GS101 | Required issue fields set (issue type, the family's type field, Tier, Spec status); no other family's type field is set | ⛔ | |
| GS102 | Required sections for `type` × `tier` present | ⛔ | 🔧 inserts stub |
| GS103 | Sections in canonical order | ⛔ | 🔧 reorders |
| GS104 | Heading text exactly matches canonical names | ⛔ | 🔧 |
| GS105 | Unknown top-level section | ⚠️ | |
| GS106 | Optional section uses `N/A: <reason>` if kept but empty | ⚠️ | |
| GS107 | TL;DR card has all fixed fields, and `Review focus` points at visuals that exist | ⛔ | |
| GS108 | Agent Notes wrapped in `<details>` | ⚠️ | 🔧 |
| GS109 | Tier suggests a bump (> 8 REQs, > 3 systems, > 6 tasks at S/M) | 💡 | |
| GS110 | Issue body size: warn at 50,000 characters, error at 60,000 (GitHub's limit is 65,536) | ⚠️ / ⛔ | |
| GS111 | Issue title ≤ 60 characters | ⚠️ | |

### GS2xx: Requirements and verification

| ID | Rule | Sev | Fix |
|----|------|:---:|:---:|
| GS201 | REQ ID format `REQ-<AREA>-<NNN>` and unique across the repo | ⛔ | |
| GS202 | Each REQ has exactly one EARS sentence using a known keyword pattern | ⛔ | |
| GS203 | Each REQ has ≥ 1 scenario (GIVEN / WHEN / THEN) | ⛔ | |
| GS204 | In change issues: each REQ carries a delta tag; `MODIFIED`/`REMOVED` IDs exist in a `design/systems/` doc | ⛔ | |
| GS205 | Each REQ covered by ≥ 1 verification row | ⛔ | |
| GS206 | Playtest rows have a measurable `Pass when` (number, ratio or observable event) | ⚠️ | |
| GS207 | Each REQ covered by ≥ 1 task (after slicing) | ⛔ | |
| GS208 | `SHALL` used in the requirement, not `should`/`may` | ⚠️ | 🔧 |
| GS209 | PR mode: a PR that references a REQ with a delta tag also changes the matching `design/systems/*.md` doc, and the doc's text matches the delta (ENG-6). Archive re-runs it across all REQs | ⛔ | |

### GS3xx: Tuning and numbers

| ID | Rule | Sev | Fix |
|----|------|:---:|:---:|
| GS301 | Every `{param}` reference defined in `gamespec-tuning` | ⛔ | |
| GS302 | `min ≤ default ≤ max`; unit from the allow-list | ⛔ | |
| GS303 | Declared constraints hold (`iframe_window ≤ dash_duration`) | ⛔ | |
| GS304 | Bare numbers with units in prose ("5 tiles", "0.3s") outside tables | ⚠️ | 🔧 extracts to a param stub |
| GS305 | `gamespec-frames` totals match the tuning seconds at the declared fps | ⛔ | |
| GS306 | Probability tables sum to 100% (± 0.1) | ⛔ | |
| GS307 | Numeric pillars from `design/vision.md` hold (telegraph ≥ 0.4 s) | ⛔ | |

### GS4xx: Visuals

| ID | Rule | Sev | Fix |
|----|------|:---:|:---:|
| GS401 | Required visuals for the type present (see the [04 matrix](04-issue-types.md)) | ⛔ | |
| GS402 | Mermaid block parses (validated during render) | ⛔ | |
| GS403 | State names in `stateDiagram` match the states named in REQ `WHILE` clauses | ⚠️ | |
| GS404 | `gamespec-map` legend covers all glyphs; rows equal width | ⛔ | |
| GS405 | Rendered images are fresh: each one carries a `<!-- gamespec:render src=… hash=… -->` marker, and the hash matches the current source | ⛔ | 🔧 re-render + re-attach |
| GS410 | Videos are `user-attachments` URLs on their own line (other hosts don't get a player) | ⚠️ | |
| GS411 | Local file references (`./shot.png`) left in a pushed body (upload didn't happen) | ⛔ | 🔧 attach |
| GS406 | Image links resolve; alt text present | ⛔ | |
| GS407 | UI-flow graph: every screen reachable and has a back/exit edge | ⚠️ | |
| GS408 | Dialogue/quest graph has no dead ends (except marked terminals) | ⚠️ | |
| GS409 | Feedback cue table covers every state transition (or says `none`) | ⚠️ | |

### GS5xx: Readability (the anti-wall-of-text rules)

| ID | Rule | Default | Sev |
|----|------|---------|:---:|
| GS501 | Max words per paragraph | 80 | ⚠️ |
| GS502 | Max sentences in Intent | 3 | ⛔ |
| GS503 | Max consecutive prose paragraphs without a visual/table/list | 2 | ⚠️ |
| GS504 | Max sentence length | 35 words | 💡 |
| GS505 | TL;DR `What` ≤ 20 words | 20 | ⛔ |
| GS506 | Estimated human read time (excluding Agent Notes) ≤ budget for tier | S 2 · M 5 · L 10 min | ⚠️ |

All thresholds are configurable in `gamespec.toml`.

### GS6xx: Godot project cross-checks

| ID | Rule | Sev |
|----|------|:---:|
| GS601 | Input actions in the Input table exist in `project.godot` `[input]` (or are `+new` in Tasks) | ⚠️ before build, ⛔ at verify |
| GS602 | `export:` targets in tuning match `[Export]` properties in `.cs` (and `@export` in any `.gd` tool scripts), and defaults agree (**drift**) | ⚠️ / ⛔ at verify |
| GS603 | `gamespec-scene` node classes are valid for the pinned Godot version | ⛔ |
| GS604 | `gamespec-scene` matches the real `.tscn` at verify time (ignoring `+new` before build) | ⚠️ |
| GS605 | Physics layer names exist in `project.godot` `[layer_names]` | ⚠️ |
| GS606 | Paths in the asset table exist when state = `final` | ⛔ at verify |
| GS607 | Autoloads referenced in Technical Approach exist | ⚠️ |
| GS608 | Language matches platforms: C# projects can't target `web`; GDScript only when `web` is a platform (R6) | ⛔ |

### GS7xx: Lifecycle and process

| ID | Rule | Sev |
|----|------|:---:|
| GS701 | No `[?]` markers at status ≥ `ready` | ⛔ |
| GS702 | Approved spec content hash unchanged, or a Changelog entry + re-approval | ⛔ |
| GS703 | Status transition is legal (see the lifecycle diagram) | ⛔ |
| GS704 | `depends_on` specs exist and aren't `rejected` | ⛔ |
| GS705 | PR mentions ≥ 1 task or REQ of an approved spec (PR mode) | ⚠️ |
| GS706 | Status field transition is legal and its gates hold (e.g. `approved` ⇒ approval fields set and hash matches) | ⛔ |
| GS708 | Approver allowed by `[approval]` policy (agents only for configured tiers) | ⛔ |
| GS709 | Pillars/Systems field options match `design/vision.md` and `design/systems/` | ⚠️ 🔧 |
| GS707 | Pillars and systems referenced exist | ⛔ |

## Output formats

```text
$ gamespec check 42
#42 Player dash
  ⛔ GS301 line 88  {iframe} is not defined in gamespec-tuning (did you mean {iframe_window}?)
  ⛔ GS401 —        type=mechanic requires a feedback cue table in "Presentation"
  ⚠️ GS501 line 23  paragraph is 112 words (max 80): consider a table or list
  💡 GS109 —        9 REQs at tier M; consider tier L or splitting

2 errors, 1 warning, 1 hint · status stays: draft
```

```json
{"issue":42,"rule":"GS301","severity":"error",
 "line":88,"col":14,"message":"{iframe} is not defined in gamespec-tuning",
 "suggestion":{"replace":"{iframe_window}"},"docs":"https://…/rules/GS301"}
```

Agents get JSON with suggestions and doc links. GitHub gets SARIF, so errors appear as inline PR annotations.

## Why this split works for agents

- **Errors are cheap to fix and unambiguous**, so an agent can loop `check → fix → check` without asking you.
- **Judgment calls never hard-block.** Hints and the agentic review raise them; they don't fail CI.
- **Drift checks close the loop.** Once code exists, the spec and the game can't silently diverge: tuning defaults, input actions and scene trees are compared mechanically.
