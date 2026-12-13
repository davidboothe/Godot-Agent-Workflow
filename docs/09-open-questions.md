# 09 · Open Questions & Proposed Build Plan

> **Status:** Needs your decisions · **Read time:** 4 min

## Decisions needed before building

| # | Question | Options | My recommendation |
|---|----------|---------|-------------------|
| D1 | **Tool name** | `gspec` · `godspec` · `gaw` · other | `gspec` (short, says what it is). Check for crates.io and Homebrew name collisions before v0.1 |
| D2 | **Frontmatter syntax** | YAML (`---`) · TOML (`+++`) | **YAML.** GitHub renders YAML frontmatter as a table and agents write it reliably. Parse it with a strict, maintained crate and reject YAML 1.1 quirks |
| D3 | **One file or several per spec** | Single `spec.md` · OpenSpec-style (proposal/specs/design/tasks) | **Single file**, for review speed. Offer `gspec export --split` if an agent wants several |
| D4 | **Where specs live** | `gamespec/` in the game repo · a separate "design" repo | **In the game repo**, so specs, code and PRs stay together. Revisit if several games share systems |
| D5 | **Who may approve** | Interactive human only · anyone with a flag · GitHub reviewer approval | **GitHub-native:** approval = a 👍 review/label by a listed maintainer, verified by `gspec`. The local `approve` command is for solo mode |
| D6 | **Language default for new games** | GDScript · C# · per project | **Per project** in `gspec.toml`; the `setup` type forces the decision via an ADR |
| D7 | **Test framework for automated verification** | GUT · gdUnit4 · both | **Both** via adapters. Default to gdUnit4 for C#, GUT for GDScript |
| D8 | **Should `gspec` call an LLM itself?** | Never · optional | **Never.** It stays deterministic. Agents bring the intelligence; the tool brings the rules |
| D9 | **Rendered images: commit or generate in CI?** | Commit · CI artifact | **Commit.** GitHub issues and PRs show them with no build, and the freshness rule (GS405) keeps them honest |
| D10 | **Hi-fi mockups: HTML only, or also Godot screenshots?** | HTML · Godot scene capture | **HTML for v1.** Later: `gspec verify` captures the real Godot UI and shows it next to the mockup |

## Proposed build plan (after you sign off on the docs)

```mermaid
gantt
    title gspec v0 roadmap (sequence, not dates)
    dateFormat X
    axisFormat %s
    section M0 Format
    Normative spec + JSON Schemas          :m0a, 0, 2
    Templates for the 10 families          :m0b, after m0a, 2
    section M1 Check
    Parser + model                         :m1a, after m0a, 2
    Rules GS1xx-GS3xx, GS5xx, GS7xx        :m1b, after m1a, 3
    JSON / SARIF output + GitHub Action    :m1c, after m1b, 1
    section M2 Visuals
    gspec-map / frames / scene / wire SVG  :m2a, after m1a, 3
    Chromium: mermaid + HTML screenshots   :m2b, after m2a, 2
    Review page                            :m2c, after m2b, 2
    section M3 Agents & tracker
    init --agents, skills, MCP             :m3a, after m1c, 2
    GitHub sync / slice                    :m3b, after m3a, 2
    section M4 Godot
    project.godot / tscn / @export drift   :m4a, after m1b, 3
    verify + archive                       :m4b, after m4a, 2
    section M5 Ship
    cargo-dist, installers, tap            :m5a, after m1c, 1
```

**Milestone exit criteria**

| Milestone | Done when |
|-----------|-----------|
| M0 | The example dash spec passes a hand review against the written format spec |
| M1 | `gspec check` catches every seeded error in a fixture repo of bad specs; runs in CI |
| M2 | `gspec review 0042` produces a single HTML file you'd rather read than the markdown |
| M3 | Claude Code and Cursor each create, check and sync a spec with no extra prompting beyond the generated files |
| M4 | Changing an `@export` default in code flags drift in the spec |
| M5 | A cloud agent installs `gspec` in < 5 s from a fresh container |

## Things worth prototyping early (spikes)

- **Review page UX.** Mock it in HTML first and iterate with you before writing Rust.
- **The `gspec-wire` DSL.** Is a text wireframe readable enough, or should UI always go straight to HTML mockups?
- **Mermaid subset parser.** How much of `stateDiagram-v2` do we need to cross-check states reliably?
- **Agent compliance.** Give Claude, Cursor and Codex the same feature prompt and the generated skills, then count `check` iterations to reach green.
