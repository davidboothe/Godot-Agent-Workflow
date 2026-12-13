# 05 · Workflow: Brainstorm → Spec → Review → Build → Verify → Archive

> **Status:** Exploration draft · **Read time:** 7 min · **Next:** [06 · Validation rules](06-validation-rules.md)

## TL;DR

- **Two modes.** *Brainstorm* is loose: agents diverge, you react, and nothing is enforced. *Spec* is strict: same shape every time, checked by the tool.
- **Seven agent commands** (skills/slash commands) cover the loop. Each one wraps a `gamespec` CLI call, so every agent behaves the same way.
- **The GitHub issue is the spec.** Nothing spec-related lives in the codebase. `gamespec pull`/`push` round-trip an issue through a scratch file for agents, and a GitHub Action re-checks every edit.

## The loop

```mermaid
flowchart LR
    subgraph Loose["🧠 Loose mode"]
        B1["/gamespec-brainstorm"]
    end
    subgraph Strict["📐 Strict mode"]
        S1["/gamespec-spec"] --> S2["/gamespec-clarify"]
        S2 --> S3["/gamespec-review"]
        S3 -->|"you approve"| S4["/gamespec-slice"]
    end
    subgraph Build["🛠️ Build"]
        I1["/gamespec-build T1…Tn"]
    end
    subgraph Close["✅ Close"]
        V1["/gamespec-verify"] --> A1["/gamespec-archive"]
    end
    B1 -->|"promote cards"| S1
    S4 --> I1 --> V1
    A1 -.->|"design/systems up to date"| B1
```

| Command | Mode | What the agent does | What `gamespec` enforces |
|---------|------|---------------------|-----------------------|
| `/gamespec-brainstorm <topic>` | Loose | Proposes ideas as **idea cards**; asks provoking questions; may sketch quick visuals | Fields + card table only |
| `/gamespec-spec <idea or #n>` | Strict | Creates or fills the spec issue from the type template; marks unknowns `[?]` | Full rule set; status = `draft` |
| `/gamespec-clarify` | Strict | Asks you the `[?]` questions one at a time, with suggested answers; updates the spec | Re-check; `[?]` count goes down |
| `/gamespec-review` | Strict | Renders visuals, opens the review page, summarizes "review focus" | `ready` gate; renders are fresh |
| *(you)* `gamespec approve` | Gate | — | Human-only; stores the content hash |
| `/gamespec-slice` | Strict | Splits the work into vertical slices; creates sub-issues | Each REQ covered by ≥ 1 task; no orphan tasks |
| `/gamespec-build <task>` | Free | Implements one task on a branch, updates the matching `design/systems/*.md` page, opens a PR referencing REQ IDs | PR check: spec still approved, no drift, REQs referenced, system doc updated (GS209) |
| `/gamespec-verify` | Strict | Runs automated tests; produces a playtest script for you | Every verification row has a result |
| `/gamespec-archive` | Strict | Confirms the system docs in `design/systems/` already carry the deltas (they were updated in the build PRs); deletes the `mockups/<n>` branch; closes the spec issue | Every delta is present in the system doc (GS209) |

## Brainstorm mode

Brainstorming is meant to be divergent, so **the tool stays out of the way**. Only the fields and the idea-card table shape are checked, and only so cards can later be *promoted*.

```markdown
<!-- Issue #37 "Brainstorm: World 1 enemies" · Issue type: Concept · Concept type: brainstorm · Pillars: readable-combat -->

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

`gamespec promote 37 I-1 --type enemy` creates a new spec issue pre-filled from the card and links it back to the brainstorm issue.

## Who does what (sequence)

```mermaid
sequenceDiagram
    actor You
    participant Agent as Agent (Claude / Cursor / …)
    participant G as gamespec CLI
    participant GH as GitHub Issues
    participant Repo as game repo (code only)

    You->>Agent: "Spec the dash from I-2 in #37"
    Agent->>G: gamespec promote 37 I-2 --type mechanic
    G->>GH: new issue #42 from the mechanic template
    Agent->>G: gamespec pull 42 → fill sections, visuals, [?]
    Agent->>G: gamespec check 42 --format json
    G-->>Agent: 3 errors (missing cue table, {iframe} undefined, …)
    Agent->>G: fix → check ✅ (status → clarifying: 2 [?])
    Agent->>You: 2 questions, with suggestions
    You->>Agent: answers
    Agent->>G: gamespec render 42 && gamespec push 42
    G->>GH: images/videos attached (user-attachments), body + fields updated
    GH-->>You: issue #42 on your phone: TL;DR, diagrams, mockups
    You->>GH: 👍 or comments
    Agent->>G: gamespec approve 42 --yes (records who + hash)
    Agent->>G: gamespec slice 42
    G->>GH: sub-issues #43–#48 linked to REQs
    loop each task
        Agent->>Repo: branch, code, tests
        Agent->>GH: PR "Closes #44 · REQ-DASH-004"
        GH->>G: CI: gamespec check --pr
    end
    Agent->>G: gamespec verify 42
    G-->>You: playtest script (3 checks) as an issue comment
    You->>GH: results
    Agent->>G: gamespec archive 42 (verify system doc, delete mockups/42, close #42)
```

## The review experience

This is the part that matters most for your time. **The issue itself is the main review surface**, and it works on a phone: TL;DR card first, then the review-focus visuals, with everything else collapsed. For deeper reviews, `gamespec review <n>` also produces one self-contained HTML page:

```gamespec-wire
screen: Review page  1440x900
anchor top        1440x64   Header: #42 Player dash · M · ready · 2 min read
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
| Spec | Issue body (the whole spec); discussion in comments | Linear issue / Jira story |
| Type | Native issue type (one of 12 families) + that family's type field | Issue type / label |
| Tier, status, pillars, approval | Custom issue fields | Custom fields / workflow state |
| Dependencies | Native "blocked by" | Relations |
| Tasks | Sub-issues | Sub-issues / subtasks |
| Epic | Parent issue | Project / epic |
| Images, videos | Issue attachments for everyone: people by drag-and-drop, agents via the same upload `gh --attach` uses. CI never posts media | Attachment upload |
| Review | Issue comment thread + PR review | Comments |
| Spec gate | Action on issue edits → check comment + *Spec status* field | Webhook + CLI |
| Code gate | Action `gamespec check --pr` → SARIF annotations on PR | Generic CLI exit code |
| Living docs | Game repo: `design/vision.md`, `design/systems/*.md`, `AGENTS.md`; changed by PR | Same (docs travel with the code) |

**Truth lives in GitHub's own data:** the body for content, native fields for metadata. Anyone can change a field from the GitHub UI or app; the Action re-checks and comments if a change breaks a rule (for example, status set to `approved` without approval fields). Concurrent body edits are caught by `push` comparing `updated_at`.

## Agent instruction surface

All agents get the same instructions from one source, generated by `gamespec init --agents`:

| File | Read by |
|------|---------|
| `AGENTS.md` | Cursor, Codex, Copilot, Gemini CLI, Jules, Amp, and most others |
| `CLAUDE.md` → `@AGENTS.md` import | Claude Code |
| `.claude/skills/gamespec-*/SKILL.md` (Agent Skills format) | Claude Code, Codex, Cursor and other skill-aware agents |
| `.cursor/rules/gamespec.mdc` | Cursor |
| `.github/copilot-instructions.md` | GitHub Copilot |
| MCP server `gamespec mcp` | Any MCP client (typed tools: `check`, `new`, `render`, `sync`, `slice`) |

The skill text is thin: *when* to run which command and how to read its JSON. The rules themselves live in the Rust binary, so every agent gets the same enforcement.
