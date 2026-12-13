# 00 · Vision & Principles

> **Status:** Exploration draft · **Read time:** 4 min · **Next:** [01 · Prior art](01-prior-art.md)

## TL;DR

- One **spec format built for games**, designed so a human can review it fast and any agent can act on it reliably.
- A **Rust CLI** (working name `gamespec`) enforces the format with deterministic checks, renders visuals, and syncs with GitHub Issues.
- Agents keep their freedom over *what* to build and *how*. The tool fixes only the *shape* of the spec.
- Any agent can use it: Claude Code, Cursor, Codex, Copilot and others, through `AGENTS.md`, Agent Skills, an MCP server and plain CLI calls.

## The problem in one picture

```mermaid
flowchart LR
    A["💡 Idea in chat"] -->|"agent writes spec"| B["📄 Wall of text"]
    B -->|"human skims"| C{"Looks right?"}
    C -->|"missed details"| D["🐛 Wrong thing built"]
    C -->|"slow review"| E["😩 Review fatigue"]
    style B fill:#fdd,stroke:#c33
    style D fill:#fdd,stroke:#c33
    style E fill:#fdd,stroke:#c33
```

**What we want instead:**

```mermaid
flowchart LR
    A["💡 Idea"] --> BS["🧠 Brainstorm<br/>(loose, no rules)"]
    BS -->|"promote idea cards"| S["📐 Spec<br/>(strict shape, free content)"]
    S -->|"gamespec check ✅"| R["👀 Visual review<br/>(diagrams, mockups, maps)"]
    R -->|"approve"| SL["🔪 Slice into tasks"]
    SL --> B["🛠️ Build (agents)"]
    B --> V["🎮 Verify<br/>(tests + playtest)"]
    V --> AR["📚 Archive into<br/>living design docs"]
    AR -.->|"next change"| S
    style S fill:#def,stroke:#36c
    style R fill:#dfd,stroke:#3a3
```

## Principles

| # | Principle | What it means in practice |
|---|-----------|---------------------------|
| P1 | **Visual first, prose last** | Each section opens with a diagram, table or mockup. Prose explains only what the visual can't. The tool flags walls of text. |
| P2 | **Same shape every time** | Section order, headings and IDs are fixed for each issue type. A reviewer always knows where to look. |
| P3 | **Strict shape, free content** | Deterministic checks cover structure, IDs, links and drift. Agents choose the design. |
| P4 | **Games are not CRUD apps** | Feel, tuning numbers, state machines, input, juice, playtest criteria and assets are first-class sections. |
| P5 | **Right-sized ceremony** | A typo fix doesn't need a state diagram. Tiers (S/M/L) scale the required sections. *(Borrowed from BMAD.)* |
| P6 | **Specs live in GitHub Issues** | The issue body is the spec. Images and videos are issue attachments. Design truth that changes with code (vision, pillars, system docs) lives in the game repo's `design/` folder. |
| P7 | **Deltas, then archive** | A change describes what it ADDS, MODIFIES or REMOVES. On merge it folds into living system docs. *(Borrowed from OpenSpec.)* |
| P8 | **Uncertainty is explicit** | Open questions use a marker. A spec with unresolved markers can't be marked `ready`. *(Borrowed from Spec Kit.)* |
| P9 | **Traceable** | Requirement IDs flow into tasks, commits, PRs and tests, so "is this done?" is answerable mechanically. |
| P10 | **Agent-agnostic, tracker-semi-agnostic** | GitHub first, behind an adapter. Agents reach it through open standards (AGENTS.md, Skills, MCP, CLI). |

## Who reads what

```mermaid
flowchart TB
    subgraph Spec["spec issue"]
        TLDR["TL;DR card + hero visual"]
        VIS["Visual sections<br/>(state, flow, layout, UI)"]
        REQ["Requirements + scenarios"]
        TUNE["Tuning table"]
        AGENT["Agent notes (collapsed)<br/>files, nodes, signals, tasks"]
    end
    Human(("👤 You")) ==>|"reads first, 2–5 min"| TLDR
    Human ==> VIS
    Human -.->|"spot-checks"| REQ
    Human -.-> TUNE
    Agent(("🤖 Agent")) ==> REQ
    Agent ==> TUNE
    Agent ==> AGENT
    Tool(("⚙️ gamespec")) ==>|"validates all"| Spec
```

The document uses an inverted pyramid. The human-facing summary and visuals come first, and dense agent detail sits in collapsed `<details>` blocks at the end, so neither reader has to wade through the other's material.

## Non-goals (for now)

- Replacing a full Game Design Document. The living `design/systems/` pages grow into one over time.
- Producing game assets. The spec tracks *which* assets are needed and their status.
- Locking you to one agent, one IDE or one tracker.
- Making Node a runtime requirement (see [07 · Tooling](07-tooling-architecture.md)).
