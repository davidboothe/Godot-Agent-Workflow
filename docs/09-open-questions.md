# 09 · Open Questions & Proposed Build Plan

> **Status:** Round 1 decided · round 2 open · **Read time:** 4 min

## Decision log (round 1, 2026-12-13)

| # | Question | Decision | What changed in the docs |
|---|----------|----------|--------------------------|
| D1 | Tool name | **`gamespec`** | Renamed everywhere (CLI, blocks `gamespec-*`, config `gamespec.toml`) |
| D2 | Metadata syntax | **TOML** | A collapsed `toml` block at the top of each issue body (GitHub doesn't render `+++` frontmatter) |
| D3 | One file or several | **Neither: the spec lives in a GitHub issue** | One issue per spec; agents use `gamespec pull`/`push` scratch files |
| D4 | Where specs live | **GitHub Issues** | Issue number = spec ID; living docs become pinned issues; only `gamespec.toml` stays in the repo |
| D5 | Who approves | **Anyone, with a flag** | `gamespec approve <n> --yes` records who + content hash |
| D6 | Language | **Always C#** | Examples, constitution and drift checks are C#-first (`[Export]`, gdUnit4) |
| D7 | Test framework | **Support both** | gdUnit4 is the default (it tests C# directly); GUT kept for GDScript tool scripts |
| D8 | Should gamespec call an AI model? | **Undecided: review the SDLC first** | See the [SDLC review page](https://claude.ai/artifact/RXVnfcM7yK8Fmv1YGMGxpW) |
| D9 | Images | **Attach them to issues** | The API can't upload attachments, so images go on a `gamespec-assets` orphan branch, linked from the issue (see round 2, R2) |
| D10 | Hi-fi mockups | **HTML for v1** | Unchanged |

## Round 2: questions raised by round 1

| # | Question | Options | Recommendation |
|---|----------|---------|----------------|
| R1 | Where do living system docs and the constitution live? | Pinned issues · GitHub Wiki · Discussions | **Pinned issues.** Same tooling, Mermaid renders, comments work. The wiki has no API beyond git |
| R2 | Images, given the API can't attach files | `gamespec-assets` orphan branch in the game repo · separate assets repo · manual drag-and-drop only | **Orphan branch.** Never merges into code; links pinned to commits; agents can do it unattended |
| R3 | What's the truth for type, status and tier? | TOML block, mirrored to labels · native GitHub fields (labels, issue type, Projects), TOML only for extras | **TOML block, mirrored.** One parseable place; the Action keeps labels in step |
| R4 | Which repo's issues hold the specs? | The game repo · a separate design repo per game | **The game repo.** PRs close spec tasks with `Closes #44` |
| R5 | Can agents approve (D5 allows anyone with the flag)? | Yes · only S-tier · humans only, by convention | **Only S-tier** (bugs, chores). M/L needs a human, since approval is your main control point |
| R6 | C# can't export to Web in Godot 4 (as far as I know; verify for your target version). Accept that? | Accept: no web builds · keep a GDScript exception for web games | **Accept** unless a web build matters. Drop `web` from the default platform list |

## Decisions needed before building (original list, kept for reference)

| # | Question | Options | My recommendation |
|---|----------|---------|-------------------|
| D1 | **Tool name** | `gamespec` · `godspec` · `gaw` · other | `gamespec` (short, says what it is). Check for crates.io and Homebrew name collisions before v0.1 |
| D2 | **Frontmatter syntax** | YAML (`---`) · TOML (`+++`) | **YAML.** GitHub renders YAML frontmatter as a table and agents write it reliably. Parse it with a strict, maintained crate and reject YAML 1.1 quirks |
| D3 | **One file or several per spec** | Single `spec.md` · OpenSpec-style (proposal/specs/design/tasks) | **Single file**, for review speed. Offer `gamespec export --split` if an agent wants several |
| D4 | **Where specs live** | `gamespec/` in the game repo · a separate "design" repo | **In the game repo**, so specs, code and PRs stay together. Revisit if several games share systems |
| D5 | **Who may approve** | Interactive human only · anyone with a flag · GitHub reviewer approval | **GitHub-native:** approval = a 👍 review/label by a listed maintainer, verified by `gamespec`. The local `approve` command is for solo mode |
| D6 | **Language default for new games** | GDScript · C# · per project | **Per project** in `gamespec.toml`; the `setup` type forces the decision via an ADR |
| D7 | **Test framework for automated verification** | GUT · gdUnit4 · both | **Both** via adapters. Default to gdUnit4 for C#, GUT for GDScript |
| D8 | **Should `gamespec` call an LLM itself?** | Never · optional | **Never.** It stays deterministic. Agents bring the intelligence; the tool brings the rules |
| D9 | **Rendered images: commit or generate in CI?** | Commit · CI artifact | **Commit.** GitHub issues and PRs show them with no build, and the freshness rule (GS405) keeps them honest |
| D10 | **Hi-fi mockups: HTML only, or also Godot screenshots?** | HTML · Godot scene capture | **HTML for v1.** Later: `gamespec verify` captures the real Godot UI and shows it next to the mockup |

## Proposed build plan (after you sign off on the docs)

```mermaid
gantt
    title gamespec v0 roadmap (sequence, not dates)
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
    gamespec-map / frames / scene / wire SVG  :m2a, after m1a, 3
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
| M1 | `gamespec check` catches every seeded error in a fixture repo of bad specs; runs in CI |
| M2 | `gamespec review 0042` produces a single HTML file you'd rather read than the markdown |
| M3 | Claude Code and Cursor each create, check and sync a spec with no extra prompting beyond the generated files |
| M4 | Changing an `@export` default in code flags drift in the spec |
| M5 | A cloud agent installs `gamespec` in < 5 s from a fresh container |

## Things worth prototyping early (spikes)

- **Review page UX.** Mock it in HTML first and iterate with you before writing Rust.
- **The `gamespec-wire` DSL.** Is a text wireframe readable enough, or should UI always go straight to HTML mockups?
- **Mermaid subset parser.** How much of `stateDiagram-v2` do we need to cross-check states reliably?
- **Agent compliance.** Give Claude, Cursor and Codex the same feature prompt and the generated skills, then count `check` iterations to reach green.
