# Godot Agent Workflow

A spec-driven workflow for building Godot games with AI agents (Claude Code, Cursor, Codex, Copilot and others) on top of GitHub Issues.

> **Status: exploration phase.** These docs define the spec format, the issue types, the workflow, and the proposed Rust tooling (`gamespec`). No code yet: the docs are up for review first.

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
| 09 | [Decisions & plan](docs/09-open-questions.md) | Round 1 decision log, **round 2 questions**, milestone plan | 5 min |

## See it in practice

Specs live in GitHub issues. These files show what the issue bodies look like:

| Example | Shows |
|---------|-------|
| [`issues/42-player-dash.md`](examples/issues/42-player-dash.md) | A full M-tier `mechanic` spec: state machine, frame data, tile map, HUD mockup (HTML → PNG), tuning, C# scene tree, verification |
| [`issues/51-dash-clips-through-walls.md`](examples/issues/51-dash-clips-through-walls.md) | An S-tier `bug`: four sections, repro, expected vs. actual |
| [`issues/37-brainstorm-world-1-enemies.md`](examples/issues/37-brainstorm-world-1-enemies.md) | Loose brainstorm mode with idea cards |
| [`issues/12-system-movement.md`](examples/issues/12-system-movement.md) | A pinned living system issue that changes merge into |
| [`issues/1-constitution.md`](examples/issues/1-constitution.md) | The pinned constitution issue: pillars and engineering rules |
| [`repo/gamespec.toml`](examples/repo/gamespec.toml) | The only gamespec file in the game's codebase |
| [`assets-branch/issue-42/`](examples/assets-branch/issue-42/) | What lives on the `gamespec-assets` branch: mockup source + rendered PNGs |

**Decisions:** round 1 is recorded in [09 · Open questions](docs/09-open-questions.md); round 2 is open.

## License

MIT
