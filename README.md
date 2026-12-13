# Godot Agent Workflow

A spec-driven workflow for building Godot games with AI agents (Claude Code, Cursor, Codex, Copilot and others) on top of GitHub Issues.

> **Status: exploration phase.** These docs define the spec format, the issue types, the workflow, and the proposed Rust tooling (`gspec`, a working name). No code yet: the docs are up for review first.

```mermaid
flowchart LR
    BS["🧠 Brainstorm"] --> S["📐 Spec"] --> R["👀 Visual review"] --> SL["🔪 Slice"] --> B["🛠️ Build"] --> V["🎮 Verify"] --> A["📚 Archive"]
    A -.-> S
```

## Read in this order

| # | Doc | What you'll get | Time |
|---|-----|-----------------|:----:|
| 00 | [Vision & principles](docs/00-vision.md) | The problem, 10 principles, who reads what | 4 min |
| 01 | [Prior art](docs/01-prior-art.md) | What we borrow from Spec Kit, OpenSpec, BMAD, Kiro, classic GDDs | 5 min |
| 02 | [What a game spec needs](docs/02-game-spec-needs.md) | 27 content dimensions + **24 visual aid types** | 8 min |
| 03 | [The spec format](docs/03-spec-format.md) | File layout, frontmatter, 15 fixed sections, markers, typed blocks, lifecycle | 10 min |
| 04 | [Issue types](docs/04-issue-types.md) | **70 types in 10 families**, decision tree, required-sections matrix, labels | 12 min |
| 05 | [Workflow](docs/05-workflow.md) | Brainstorm vs. strict mode, agent commands, review page, GitHub mapping | 7 min |
| 06 | [Validation rules](docs/06-validation-rules.md) | Deterministic vs. agentic checks; ~50 rule IDs, including anti-wall-of-text rules | 6 min |
| 07 | [Tooling architecture](docs/07-tooling-architecture.md) | Rust crate layout, dependencies, how to avoid Node, Godot cross-checks | 8 min |
| 08 | [Distribution](docs/08-distribution.md) | Releases, installers, Homebrew, GitHub Action, cloud agents, agent files | 5 min |
| 09 | [Open questions & plan](docs/09-open-questions.md) | **10 decisions for you** + milestone plan | 4 min |

## See it in practice

| Example | Shows |
|---------|-------|
| [`changes/0042-player-dash/spec.md`](examples/gamespec/changes/0042-player-dash/spec.md) | A full M-tier `mechanic` spec: state machine, frame data, tile map, HUD mockup (HTML → PNG), tuning, scene tree, verification |
| [`changes/0051-dash-clips-through-walls/spec.md`](examples/gamespec/changes/0051-dash-clips-through-walls/spec.md) | An S-tier `bug`: four sections, repro, expected vs. actual |
| [`brainstorm/2026-12-13-world-1-enemies.md`](examples/gamespec/brainstorm/2026-12-13-world-1-enemies.md) | Loose brainstorm mode with idea cards |
| [`systems/movement.md`](examples/gamespec/systems/movement.md) | A living system doc that changes merge into |
| [`constitution.md`](examples/gamespec/constitution.md) · [`gspec.toml`](examples/gamespec/gspec.toml) | Project pillars, engineering rules, config |

## License

MIT
