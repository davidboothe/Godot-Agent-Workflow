# 09 · Open Questions & Proposed Build Plan

> **Status:** Rounds 1–2 decided (R2 corrected) · Q2 decided · Q1 and Q3 open · spikes listed · **Read time:** 4 min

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
| D9 | Images | **Attach them to issues** | Done for real: agents attach images and videos like people do (see R2) |
| D10 | Hi-fi mockups | **HTML for v1** | Unchanged |

## Decision log (round 2)

| # | Question | Decision | What changed |
|---|----------|----------|--------------|
| R1 | Where living docs live | **GitHub Wiki** | `Constitution` and `System-*` wiki pages; `archive` pushes to `REPO.wiki.git` |
| R2 | Images | **You were right.** Since gh v2.99 (Aug 2026), `gh issue create/edit/comment --attach` uploads images *and videos* to `user-attachments` with a normal token, the same as drag-and-drop. I had checked only the REST API description, and the endpoint isn't listed there. Verified in GitHub's docs and the gh source | Images and videos are real issue attachments; gamespec uploads them itself. Wiki `_assets/` keeps only HTML mockup sources and a CI fallback |
| R3 | Truth for type/status/tier | **Native GitHub fields** | Re-checked the API: personal accounts can define **issue types** and **custom issue fields** (text, number, date, single/multi select). The TOML block is gone from issue bodies |
| R4 | Which repo | **The game repo** | Unchanged |
| R5 | Agents approving | **Configurable per project** | `[approval] agents_may_approve = ["S"]` in `gamespec.toml`; rule GS708 |
| R6 | C# vs Web | **Allow GDScript for web games** | `language` per project; rule GS608 enforces language ↔ platforms; drift checks read both `[Export]` and `@export` |
| D8 | AI inside gamespec | **Not in v1; leave a hook** | Advisory-only `[hooks]` in `gamespec.toml` (see [07](07-tooling-architecture.md#extension-hook-d8-no-ai-in-v1)) |

## Decision log (round 3, partial)

| # | Question | Decision | What changed |
|---|----------|----------|--------------|
| Q2 | Native issue types | **12 game-dev families** (researched by a subagent; see [04](04-issue-types.md#sources-behind-the-families)) | Concept, Gameplay, World, Narrative, Art, Audio, UI/UX, Tech, Tools, QA, Platform, Release; 93 spec types; one type field per family |

## Round 3: open questions

| # | Question | Options | Recommendation |
|---|----------|---------|----------------|
| Q1 | CI jobs with only `GITHUB_TOKEN` can't upload attachments yet. What should they do? | Fall back to wiki-hosted images, no videos · use a bot account's PAT stored as a secret so CI can attach videos too · CI never posts media | **Fall back to the wiki**, and revisit when cli/cli#14309 is fixed. Most media comes from agents running as you anyway |
| Q3 | Wikis have no pull requests. How does `archive` change wiki pages? | Push directly and link the wiki commit in the closing comment · post the proposed wiki diff on the issue and wait for 👍 first | **Post the diff, wait for 👍** for MODIFIED/REMOVED rules; direct push for pure ADDED |

## Spikes before building (verify, don't assume)

| # | Check | Why it matters |
|---|-------|----------------|
| S1 | The upload endpoint works with the token types we'll use (gh login, fine-grained PAT, Claude/Copilot agents) on your repos | Attachments are the main media route |
| S1b | Wiki-hosted fallback images render in **private** repo issues | Only matters for the CI fallback |
| S2 | Mermaid renders on wiki pages | System pages rely on diagrams |
| S3 | Field budget: 18 gamespec fields + GitHub's 4 defaults fit under the 25-field limit, and per-type pinning works as documented | Families use one type field each |
| S4 | A fresh wiki needs its first page created in the web UI before `git push` works | `gamespec init` may need one manual step |
| S5 | Issue fields/types are available on personal accounts for your repo and plan (they're in the API description; may be in preview) | R3 depends on it |
| S6 | Godot 4 C# Web export status for your Godot version | R6 assumes it's unsupported |

## Round 1 questions (original list, kept for reference)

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
    Templates for the 12 families          :m0b, after m0a, 2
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
