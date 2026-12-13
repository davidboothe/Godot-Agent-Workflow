# 01 · Prior Art: What We Borrow and What We Skip

> **Status:** Exploration draft · **Read time:** 5 min · **Next:** [02 · What a game spec needs](02-game-spec-needs.md)

## TL;DR

None of the existing frameworks is built for games or for fast visual review. Each one gets one or two things very right, and we take those parts.

| Framework | Best idea we steal | What we skip |
|-----------|--------------------|--------------|
| **GitHub Spec Kit** | Mandatory `[NEEDS CLARIFICATION]` markers, checklists as gates, prioritized independently testable stories, a "constitution" of project rules | Heavy phase gates, many files per feature, Python setup, a generic web-app mindset |
| **OpenSpec** | Living `specs/` plus in-flight `changes/` folders, **delta requirements** (ADDED / MODIFIED / REMOVED), archive-on-merge, `SHALL` + scenario format | Requirements-only specs with almost no visuals; nothing about feel or tuning |
| **BMAD Method** | **Scale-adaptive** depth (fast lane vs. full depth), specialist roles (analyst, PM, UX, architect), a brainstorm step before planning, the "ticket *is* the spec" idea, a Game Dev Studio module with GDD templates | A persona-heavy ceremony; long documents |
| **Kiro (AWS)** | `requirements.md` → `design.md` → `tasks.md` split, **EARS** requirement syntax, tasks traced back to requirement IDs | IDE lock-in |
| **Classic gamedev (GDD, one-pagers, beat charts)** | Pillars, core loop, "player fantasy", tuning sheets, level beat charts, paper prototypes | 100-page GDDs nobody reads; no machine checks |

## Side by side

```mermaid
quadrantChart
    title Where each approach sits
    x-axis "Low ceremony" --> "High ceremony"
    y-axis "Text heavy" --> "Visual / reviewable"
    quadrant-1 "Thorough + reviewable"
    quadrant-2 "Our target"
    quadrant-3 "Fast but opaque"
    quadrant-4 "Heavy + opaque"
    "Spec Kit": [0.80, 0.25]
    "OpenSpec": [0.30, 0.25]
    "BMAD full": [0.85, 0.35]
    "BMAD quick": [0.20, 0.20]
    "Kiro": [0.55, 0.35]
    "Classic GDD": [0.75, 0.55]
    "gamespec (goal)": [0.35, 0.85]
```

## What each framework's spec looks like

<details>
<summary><b>Spec Kit</b>: <code>specs/003-feature/spec.md</code> + <code>plan.md</code>, <code>research.md</code>, <code>data-model.md</code>, <code>contracts/</code>, <code>tasks.md</code></summary>

- User stories with priority (P1, P2…), each with "Why this priority" and "Independent test"
- Acceptance scenarios in **Given / When / Then**
- Functional requirements `FR-001: System MUST …`
- `[NEEDS CLARIFICATION: …]` inline markers
- Success criteria `SC-001` (measurable, technology-agnostic)
- Assumptions and edge cases
- A "constitution" with articles (library-first, test-first, simplicity gate…) checked by the plan step

**Lesson:** templates that *constrain* the model produce better output. "Forcing explicit uncertainty markers" and "preventing premature implementation details" work well.
</details>

<details>
<summary><b>OpenSpec</b>: <code>openspec/specs/</code> (truth) + <code>openspec/changes/&lt;name&gt;/</code> (proposal, delta specs, design, tasks)</summary>

```markdown
## ADDED Requirements
### Requirement: Theme selection
The app SHALL let users switch between light and dark themes.
#### Scenario: User toggles dark mode
- **WHEN** the user clicks the theme toggle
- **THEN** the app switches to dark mode and persists the choice
```

- Proposal = why + scope + approach. Design = technical decisions. Tasks = checklist.
- `archive` merges the deltas into `specs/`, so the living specs always describe the current game.
- Its philosophy: "fluid not rigid, iterative not waterfall, built for brownfield."

**Lesson:** the change-vs-truth split is exactly what a game needs as systems evolve over months.
</details>

<details>
<summary><b>BMAD Method</b>: brief → PRD → UX → architecture → epics/stories; v7 "ticket tree"</summary>

- Scale-adaptive: small changes go straight to build, complex work gets the full chain.
- Agents with roles: Analyst (brainstorm/brief), PM (PRD), UX, Architect, Scrum (story slicing), Dev.
- **Game Dev Studio (GDS)** module: game briefs, GDDs, narrative design, Godot-aware planning.
- BMad Loop: a deterministic orchestrator around agent work.

**Lesson:** brainstorming is a separate, legitimate phase, and the amount of process should scale with the size of the change.
</details>

<details>
<summary><b>Kiro</b>: <code>.kiro/specs/&lt;feature&gt;/requirements.md · design.md · tasks.md</code></summary>

EARS (Easy Approach to Requirements Syntax):

| Pattern | Template |
|---|---|
| Ubiquitous | The `<system>` SHALL `<response>` |
| Event | WHEN `<trigger>` THE `<system>` SHALL `<response>` |
| State | WHILE `<state>` THE `<system>` SHALL `<response>` |
| Unwanted | IF `<condition>` THEN THE `<system>` SHALL `<response>` |
| Optional | WHERE `<feature>` THE `<system>` SHALL `<response>` |

**Lesson:** EARS maps almost perfectly onto game logic ("WHILE airborne, WHEN dash pressed…"), and a strict grammar is checkable by machine.
</details>

## The gap none of them fill

```mermaid
mindmap
  root((Missing for games))
    Feel
      Tuning numbers with units and ranges
      Juice: hitstop, shake, SFX, VFX cues
      Playtest acceptance, not just unit tests
    Behavior
      State machines as the primary artifact
      Frame data / timing windows
      AI decision flow
    Space
      Level layouts and blockouts
      Encounter placement
      Camera framing
    Interface
      UI and HUD mockups
      Input maps and controller parity
    Production
      Asset manifests with status
      Performance budgets per platform
      Engine-specific structure: scenes, nodes, signals
    Review
      Visual-first layout
      Wall-of-text detection
      Spec ↔ code drift checks
```

That map is the brief for [02 · What a game spec needs](02-game-spec-needs.md).
