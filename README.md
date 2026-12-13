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
| 03 | [The spec format](docs/03-spec-format.md) | Where things live (issues, fields, wiki), 15 fixed sections, markers, typed blocks, lifecycle | 10 min |
| 04 | [Issue types](docs/04-issue-types.md) | **12 game-dev families, 93 spec types**, triage, required-sections matrix, fields | 12 min |
| 05 | [Workflow](docs/05-workflow.md) | Brainstorm vs. strict mode, agent commands, review page, GitHub mapping | 7 min |
| 06 | [Validation rules](docs/06-validation-rules.md) | Deterministic vs. agentic checks; ~50 rule IDs, including anti-wall-of-text rules | 6 min |
| 07 | [Tooling architecture](docs/07-tooling-architecture.md) | Rust crate layout, dependencies, how to avoid Node, Godot cross-checks | 8 min |
| 08 | [Distribution](docs/08-distribution.md) | Releases, installers, Homebrew, GitHub Action, cloud agents, agent files | 5 min |
| 09 | [Decisions & plan](docs/09-open-questions.md) | Decision logs, **round 3 questions**, spikes, milestone plan | 5 min |

## See it in practice

Specs live in GitHub issues, with images and videos as real issue attachments; living docs live in the GitHub wiki. These files show what each looks like:

| Example | Shows |
|---------|-------|
| [`issues/42-player-dash.md`](examples/issues/42-player-dash.md) | A full M-tier `mechanic` spec issue: state machine, frame data, tile map, HUD mockup (HTML → PNG), TOML tuning, C# scene tree, verification. The top comment lists its native fields |
| [`issues/51-dash-clips-through-walls.md`](examples/issues/51-dash-clips-through-walls.md) | An S-tier `bug`: four sections, repro, expected vs. actual |
| [`issues/37-brainstorm-world-1-enemies.md`](examples/issues/37-brainstorm-world-1-enemies.md) | Loose brainstorm mode with idea cards |
| [`wiki/Constitution.md`](examples/wiki/Constitution.md) | Wiki page: pillars and engineering rules |
| [`wiki/System-Movement.md`](examples/wiki/System-Movement.md) | Wiki page: a living system doc that closed specs merge into |
| [`wiki/_assets/issue-42/`](examples/wiki/_assets/issue-42/) | The HUD mockup's HTML source (kept in the wiki) and its rendered PNGs (attached to the real issue) |
| [`repo/gamespec.toml`](examples/repo/gamespec.toml) | The only gamespec file in the game's codebase: fields, approval policy, hooks |

**Decisions:** rounds 1–2 are logged in [09](docs/09-open-questions.md); round 3 has three questions and six spikes.

## License

MIT
