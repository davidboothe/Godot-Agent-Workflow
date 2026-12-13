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
| 03 | [The spec format](docs/03-spec-format.md) | Where things live (issues, fields, `design/` docs), 15 fixed sections, markers, typed blocks, lifecycle | 10 min |
| 04 | [Issue types](docs/04-issue-types.md) | **12 game-dev families, 93 spec types**, triage, required-sections matrix, fields | 12 min |
| 05 | [Workflow](docs/05-workflow.md) | Brainstorm vs. strict mode, agent commands, review page, GitHub mapping | 7 min |
| 06 | [Validation rules](docs/06-validation-rules.md) | Deterministic vs. agentic checks; ~50 rule IDs, including anti-wall-of-text rules | 6 min |
| 07 | [Tooling architecture](docs/07-tooling-architecture.md) | Rust crate layout, dependencies, how to avoid Node, Godot cross-checks | 8 min |
| 08 | [Distribution](docs/08-distribution.md) | Releases, installers, Homebrew, GitHub Action, cloud agents, agent files | 5 min |
| 09 | [Decisions & plan](docs/09-open-questions.md) | Decision logs, spikes, milestone plan | 5 min |

## See it in practice

Specs live in GitHub issues, with images and videos as real issue attachments; pillars, engineering rules and living system docs live in the game repo. Nothing goes in a wiki. These files show what each looks like:

| Example | Shows |
|---------|-------|
| [`issues/42-player-dash.md`](examples/issues/42-player-dash.md) | A full M-tier `mechanic` spec issue: state machine, frame data, tile map, HUD mockup (HTML → PNG), TOML tuning, C# scene tree, verification. The top comment lists its native fields |
| [`issues/51-dash-clips-through-walls.md`](examples/issues/51-dash-clips-through-walls.md) | An S-tier `bug`: four sections, repro, expected vs. actual |
| [`issues/37-brainstorm-world-1-enemies.md`](examples/issues/37-brainstorm-world-1-enemies.md) | Loose brainstorm mode with idea cards |
| [`repo/AGENTS.md`](examples/repo/AGENTS.md) + [`CLAUDE.md`](examples/repo/CLAUDE.md) | Engineering rules and the gamespec block every agent reads |
| [`repo/design/vision.md`](examples/repo/design/vision.md) | Vision and pillars, in the game repo |
| [`repo/design/systems/movement.md`](examples/repo/design/systems/movement.md) | A living system doc, updated in the same PR as the code |
| [`repo/design/mockups/templates/`](examples/repo/design/mockups/templates/) | Reusable HTML mockup templates |
| [`mockups-branch/42/`](examples/mockups-branch/42/) | What the temporary `mockups/42` branch holds: the HUD mockup HTML (its PNGs are attached to the real issue) |
| [`repo/gamespec.toml`](examples/repo/gamespec.toml) | gamespec config: families, fields, `design/` paths, approval policy, hooks |

**Decisions:** rounds 1–3 are logged in [09](docs/09-open-questions.md). No open questions remain; four spikes are left before building.

## License

MIT
