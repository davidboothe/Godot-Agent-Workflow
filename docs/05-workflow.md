# 05 · Workflow: Brainstorm → Spec → Review → Build → Verify → Archive

> **Status:** Exploration draft · **Read time:** 7 min · **Next:** [06 · Validation rules](06-validation-rules.md)

## TL;DR

- **Two modes.** *Brainstorm* is loose: agents diverge, you react, and nothing is enforced. *Spec* is strict: same shape every time, checked by the tool.
- **Seven agent commands** (skills/slash commands) cover the loop. Each one wraps a `gspec` CLI call, so every agent behaves the same way.
- **GitHub is a view.** The spec file in git is the truth. `gspec sync` writes the issue body, labels and sub-issues from it.

## The loop

```mermaid
flowchart LR
    subgraph Loose["🧠 Loose mode"]
        B1["/gspec-brainstorm"]
    end
    subgraph Strict["📐 Strict mode"]
        S1["/gspec-spec"] --> S2["/gspec-clarify"]
        S2 --> S3["/gspec-review"]
        S3 -->|"you approve"| S4["/gspec-slice"]
    end
    subgraph Build["🛠️ Build"]
        I1["/gspec-build T1…Tn"]
    end
    subgraph Close["✅ Close"]
        V1["/gspec-verify"] --> A1["/gspec-archive"]
    end
    B1 -->|"promote cards"| S1
    S4 --> I1 --> V1
    A1 -.->|"systems/ updated"| B1
```

| Command | Mode | What the agent does | What `gspec` enforces |
|---------|------|---------------------|-----------------------|
| `/gspec-brainstorm <topic>` | Loose | Proposes ideas as **idea cards**; asks provoking questions; may sketch quick visuals | Frontmatter only |
| `/gspec-spec <idea or GS-id>` | Strict | Writes `spec.md` from the type template; marks unknowns `[?]` | Full rule set; status = `draft` |
| `/gspec-clarify` | Strict | Asks you the `[?]` questions one at a time, with suggested answers; updates the spec | Re-check; `[?]` count goes down |
| `/gspec-review` | Strict | Renders visuals, opens the review page, summarizes "review focus" | `ready` gate; renders are fresh |
| *(you)* `gspec approve` | Gate | — | Human-only; stores the content hash |
| `/gspec-slice` | Strict | Splits the work into vertical slices; creates sub-issues | Each REQ covered by ≥ 1 task; no orphan tasks |
| `/gspec-build <task>` | Free | Implements one task on a branch, opens a PR referencing REQ IDs | PR check: spec still approved, no drift, REQs referenced |
| `/gspec-verify` | Strict | Runs automated tests; produces a playtest script for you | Every verification row has a result |
| `/gspec-archive` | Strict | Merges deltas into `systems/`; moves the change to `archive/` | Deltas apply cleanly |

## Brainstorm mode

Brainstorming is meant to be divergent, so **the tool stays out of the way**. Only the frontmatter and the idea-card table shape are checked, and only so cards can later be *promoted*.

```markdown
---
gspec: 1
kind: brainstorm
topic: Enemy roster for World 1
pillars: [readable-combat]
---

## Prompt
What enemies teach the dash without being frustrating?

## Idea cards

| ID | Idea | Fun hook | Teaches | Cost | Pillar fit | Verdict |
|----|------|----------|---------|:----:|:----------:|:-------:|
| I-1 | Slime that splits on hit | Crowd control puzzle | Dash through gaps | M | ✅ | ⭐ promote |
| I-2 | Charging boar | Dodge timing | Dash i-frames | S | ✅ | ⭐ promote |
| I-3 | Invisible ghost | Surprise | — | M | ❌ unreadable | ✗ |
```

```mermaid
quadrantChart
    title Fun vs. cost
    x-axis "Cheap" --> "Expensive"
    y-axis "Meh" --> "Fun"
    quadrant-1 "Plan carefully"
    quadrant-2 "Do first"
    quadrant-3 "Skip"
    quadrant-4 "Avoid"
    "I-1 Split slime": [0.5, 0.8]
    "I-2 Boar": [0.2, 0.7]
    "I-3 Ghost": [0.55, 0.3]
```

**Brainstorm techniques the skill can offer** (the agent picks or you ask):

| Technique | Use when |
|-----------|----------|
| *Verb × Noun grid* | You need mechanic variety: "dash × enemy", "dash × hazard", "dash × puzzle" |
| *Teach / Test / Twist* | Designing content that introduces a mechanic (Nintendo-style four-step) |
| *Fantasy first* | "What should the player feel like?" → back into mechanics |
| *Constraint cards* | Random constraints ("no jumping", "one hit kills") to break ruts |
| *Steal & twist* | Name references, then change one axis |
| *Kill your darlings* | Critique pass: which ideas fight the pillars? |
| *Player-type lens* | Explorer / achiever / socializer / competitor takes |

`gspec promote brainstorm/2026-12-13-enemy-ideas.md I-1 --type enemy` creates `changes/0043-split-slime/spec.md` pre-filled from the card.

## Who does what (sequence)

```mermaid
sequenceDiagram
    actor You
    participant Agent as Agent (Claude / Cursor / …)
    participant G as gspec CLI
    participant Repo as git repo
    participant GH as GitHub

    You->>Agent: "Spec the dash from I-2"
    Agent->>G: gspec new --type mechanic --from I-2
    G->>Repo: changes/0042-player-dash/spec.md (template)
    Agent->>Repo: fill sections, visuals, [?] markers
    Agent->>G: gspec check --format json
    G-->>Agent: 3 errors (missing cue table, {iframe} undefined, …)
    Agent->>Repo: fix
    Agent->>G: gspec check ✅  (status → clarifying: 2 [?])
    Agent->>You: 2 questions, with suggestions
    You->>Agent: answers
    Agent->>G: gspec render && gspec sync
    G->>GH: issue #42 body + labels + images
    You->>G: gspec review 0042 (opens local HTML) → gspec approve 0042
    G->>Repo: approval hash written
    Agent->>G: gspec slice 0042
    G->>GH: sub-issues T1..T4 linked to REQs
    loop each task
        Agent->>Repo: branch, code, tests
        Agent->>GH: PR "T2: dash i-frames (REQ-DASH-004)"
        GH->>G: CI: gspec check --pr
    end
    Agent->>G: gspec verify 0042
    G-->>You: playtest script (3 checks)
    You->>G: results
    Agent->>G: gspec archive 0042
```

## The review experience

This is the part that matters most for your time. `gspec review <id>` produces **one self-contained HTML page**, also posted as the GitHub issue body in a reduced form:

```gspec-wire
screen: Review page  1440x900
anchor top        1440x64   Header: GS-0042 Player dash · M · ready · 2 min read
anchor left       320x836   Sticky nav: TL;DR · Behavior · Presentation · Tuning · Verify · Questions(0)
anchor center     760x420   Hero: review-focus visuals ①②③ as tabs
anchor center     760x400   Section cards (collapsed by default except review focus)
anchor right      360x836   Checklist: ☐ states make sense ☐ ranges sane ☐ HUD OK ☐ out-of-scope OK
```

Design rules for the review page:

1. **Review focus first.** The two or three visuals the spec author flagged are shown first, as tabs.
2. **Collapsed by default.** Everything else is a one-line card you can expand.
3. **A diff view after approval.** When a spec changes, the page shows only the sections that changed, with visual diffs (old vs. new diagram side by side).
4. **The checklist is generated from the type** (enemy → "telegraphs ≥ 0.4 s?", UI → "every element has a focused state?").
5. **Comments map back to lines.** "Comment on this diagram" in the GitHub issue links to the spec line.

## GitHub mapping (adapter)

| Concept | GitHub | Other trackers (future adapters) |
|---------|--------|----------------------------------|
| Spec | Issue (body generated between `<!-- gspec:begin -->` markers; human comments untouched) | Linear issue / Jira story |
| Type | `type:*` label + native issue type | Issue type / label |
| Status | `status:*` label + Project field | Workflow state |
| Tasks | Sub-issues | Sub-issues / subtasks |
| Epic | Parent issue | Project / epic |
| Images | Committed in repo, linked by raw URL (stable, reviewable in PR) | Attachment upload |
| Review | Issue comment thread + PR review | Comments |
| CI gate | GitHub Action `gspec check` → SARIF annotations on PR | Generic CLI exit code |

**Direction of truth:** spec → tracker, always. If someone edits the issue body inside the generated block, `gspec sync` detects it, refuses to overwrite, and asks for the edit to be moved into the spec file.

## Agent instruction surface

All agents get the same instructions from one source, generated by `gspec init --agents`:

| File | Read by |
|------|---------|
| `AGENTS.md` | Cursor, Codex, Copilot, Gemini CLI, Jules, Amp, and most others |
| `CLAUDE.md` → `@AGENTS.md` import | Claude Code |
| `.claude/skills/gspec-*/SKILL.md` (Agent Skills format) | Claude Code, Codex, Cursor and other skill-aware agents |
| `.cursor/rules/gspec.mdc` | Cursor |
| `.github/copilot-instructions.md` | GitHub Copilot |
| MCP server `gspec mcp` | Any MCP client (typed tools: `check`, `new`, `render`, `sync`, `slice`) |

The skill text is thin: *when* to run which command and how to read its JSON. The rules themselves live in the Rust binary, so every agent gets the same enforcement.
