# 07 · Tooling Architecture (Rust)

> **Status:** Exploration draft, proposal for review · **Read time:** 8 min · **Next:** [08 · Distribution](08-distribution.md)

## TL;DR

- **One static Rust binary, `gamespec`**, that runs as a CLI, an MCP server and a GitHub Action. No Node or Python runtime is required.
- **JavaScript runs only inside a headless browser**, and only for two jobs: validating and rendering Mermaid, and screenshotting HTML mockups. Rust drives Chromium directly over the DevTools protocol; there is no Node process.
- **Everything else is pure Rust:** markdown parsing, linting, `gamespec-*` block → SVG, SVG → PNG, Godot project parsing, GitHub sync.
- Target: `gamespec check` on a 100-spec repo in **< 200 ms**.

## Command surface

Specs live in GitHub issues, so most commands take an issue number and need network access. `check` also works offline on a pulled scratch file.

| Command | Does | Needs browser? | Needs network? |
|---------|------|:--:|:--:|
| `gamespec init [--agents]` | Writes `gamespec.toml`, agent files, issue forms and Actions into the game repo; creates the issue types and custom fields; scaffolds `design/vision.md`, `design/systems/` and `design/mockups/templates/` | | ✅ |
| `gamespec sync-fields` | Re-syncs field options (Pillars, Systems) from `design/` | | ✅ |
| `gamespec new --type T` | Creates a spec issue from the type template | | ✅ |
| `gamespec promote <n> <card>` | Brainstorm card in issue `<n>` → new spec issue | | ✅ |
| `gamespec pull <n>` / `push <n>` | Round-trips an issue body through `.gamespec/work/<n>.md` (git-ignored); `push` refuses if the issue changed meanwhile | | ✅ |
| `gamespec check [<n>…\|file] [--format text\|json\|sarif] [--pr]` | Runs the rules against issues, scratch files or a PR | | for issues |
| `gamespec fix <n>` | Applies safe autofixes | | ✅ |
| `gamespec render <n>` | `gamespec-*` → SVG/PNG; Mermaid validation; HTML mockups → PNG; attaches them to the issue (refuses in CI: CI never posts media) | Mermaid & HTML only | ✅ |
| `gamespec attach <n> <file>…` | Uploads images/videos as `user-attachments` and places them in the body | | ✅ |
| `gamespec review <n>` | Builds the single-file review HTML (optional, for deep reviews) | for renders | ✅ |
| `gamespec approve <n> --yes` | Approval gate (anyone, with the flag, per D5); records who + content hash | | ✅ |
| `gamespec slice <n>` | Tasks table → sub-issues | | ✅ |
| `gamespec verify <n>` | Runs Godot tests (if configured), drift checks, posts the playtest script as a comment | Godot binary optional | ✅ |
| `gamespec archive <n>` | Verifies every delta is already in `design/systems/` (GS209), deletes the `mockups/<n>` branch, closes the spec issue | | ✅ |
| `gamespec status` | Board-like summary of all spec issues | | ✅ |
| `gamespec schema` | Prints JSON Schemas (metadata, tuning, config) | | |
| `gamespec mcp` | MCP server on stdio exposing the commands as typed tools | | |
| `gamespec doctor` | Checks the environment: browser, Godot, .NET SDK, token, versions | | |

## Crate layout

```mermaid
flowchart TB
    cli["gamespec-cli<br/><i>clap, output formats</i>"]
    mcp["gamespec-mcp<br/><i>rmcp stdio server</i>"]
    core["gamespec-core<br/><i>workspace, config, lifecycle</i>"]
    model["gamespec-model<br/><i>types + JSON Schema (schemars)</i>"]
    parse["gamespec-parse<br/><i>markdown → spec AST w/ spans</i>"]
    rules["gamespec-rules<br/><i>rule registry, diagnostics, autofix</i>"]
    godot["gamespec-godot<br/><i>project.godot, .tscn, C# [Export]s, class DB</i>"]
    render["gamespec-render<br/><i>gamespec-* → SVG, resvg → PNG</i>"]
    browser["gamespec-browser<br/><i>chromiumoxide: mermaid + HTML screenshots</i>"]
    review["gamespec-review<br/><i>single-file HTML (minijinja)</i>"]
    tracker["gamespec-tracker<br/><i>Tracker trait</i>"]
    gh["gamespec-github<br/><i>REST via octocrab</i>"]
    agents["gamespec-agents<br/><i>AGENTS.md, skills, rules files</i>"]

    cli --> core
    mcp --> core
    core --> rules & render & review & tracker & agents
    rules --> parse & godot & model
    parse --> model
    render --> parse
    render -.optional.-> browser
    review --> render
    tracker --> gh
```

## Key dependency choices

| Need | Choice | Why | Alternatives |
|------|--------|-----|--------------|
| CLI | `clap` (derive) | Standard; generates shell completions and man pages | — |
| Markdown AST with positions | `comrak` (GFM) | Source positions for diagnostics and autofix; GFM tables | `markdown-rs` (mdast), `pulldown-cmark` (faster, flatter) |
| Config, tuning blocks, scratch headers | `toml` (decided: D2) | First-class in Rust, strict, no YAML 1.1 surprises | — |
| Config | `toml` | Rust-native, strict | — |
| Schemas | `schemars` | Same types produce the JSON Schema for non-Rust agents | — |
| Diagnostics | `miette` | Pretty spans in a terminal; JSON/SARIF serialization is our own | `ariadne`, `codespan-reporting` |
| SVG for typed blocks | Hand-written SVG builders | Deterministic output, golden-testable, tiny | `svg` crate |
| SVG → PNG | `resvg` | Pure Rust, deterministic, no browser | — |
| Browser | `chromiumoxide` (CDP) | Drives Chrome/Chromium from Rust; no Node | `headless_chrome`, `fantoccini` (WebDriver) |
| Mermaid | Bundled `mermaid.min.js` (pinned) loaded into the headless page | The only reference implementation; GitHub uses it too | Pure-Rust renderers (watch list; none is complete yet) |
| C# `[Export]` (primary, D6) | `tree-sitter` + `tree-sitter-c-sharp` | Real parse of properties, attributes and initializers; no .NET needed | Roslyn (needs the .NET SDK) |
| GDScript `@export` (tool scripts only) | `tree-sitter-gdscript` | Covers `@tool` glue scripts | Regex (fragile) |
| C# `[Export]` | `tree-sitter-c-sharp` | Same approach | Roslyn (needs .NET) |
| `.tscn` / `project.godot` | Hand-written parser | The format is small and INI-like with Godot variants | — |
| Godot class DB | Generated from `extension_api.json` per version, embedded | Validates node classes offline | Query a Godot binary at runtime |
| Hashing | `blake3` | Fast content hashes for approval and render freshness | `sha2` |
| GitHub | `octocrab` + raw REST | Issues, issue types, issue fields, sub-issues, dependencies are all REST | `reqwest` directly |
| Attachments | Direct `POST uploads.github.com/user-attachments/assets?name=…&content_type=…&repository_id=…` (what `gh --attach` calls), behind a trait | Same result as drag-and-drop; no gh dependency | Shell out to `gh ≥ 2.99 --attach`. No fallback: a token that gets 404 (Actions `GITHUB_TOKEN`) is reported by `doctor` |
| MCP | `rmcp` (official Rust SDK) | Typed tools, stdio transport | — |
| Templates | `minijinja` | Spec templates, review page, agent files | `askama` (compile-time) |
| Tests | `insta` snapshots + fixture repos | Golden files for diagnostics, SVGs, issue bodies | — |

## Where JavaScript is (and isn't)

```mermaid
flowchart LR
    subgraph Rust["gamespec process (Rust)"]
        P["parse + rules"]
        R["typed blocks → SVG/PNG"]
        D["CDP driver"]
    end
    subgraph Chromium["headless Chromium (sandboxed)"]
        MJ["mermaid.min.js<br/>(embedded in gamespec binary)"]
        HM["your mockup.html"]
    end
    D -->|"load page, inject diagram"| MJ
    MJ -->|"SVG or parse error"| D
    D -->|"open file, set viewport"| HM
    HM -->|"PNG screenshot"| D
    N["❌ no Node.js<br/>❌ no npm install<br/>❌ no node_modules"]
```

- **When no browser is available**, `gamespec check` still runs every rule except GS402 (full Mermaid parse). Instead, a Rust **subset parser** for `stateDiagram-v2` and `flowchart` extracts states and edges for the cross-checks (GS403, GS407, GS408) and catches common syntax errors. `gamespec doctor` says what's missing.
- **GitHub-hosted runners already have Chrome**, and so do the Claude Code cloud containers. Locally, `gamespec` finds Chrome, Edge or Chromium automatically, or uses the path set in `gamespec.toml`.
- **Why not Node for mockups?** You don't need it. An HTML mockup is just a file, and the browser is the renderer. Node would only be orchestration, and Rust does that better.

## HTML mockup conventions

Mockups are plain HTML with a tiny contract, so screenshots are deterministic:

```html
<!-- branch mockups/42: hud-mockup.html -->
<!doctype html>
<meta name="gamespec:viewport" content="1920x1080">
<meta name="gamespec:states" content="ready,cooling">   <!-- one PNG per state -->
<link rel="stylesheet" href="theme.css">  <!-- copied from design/mockups/templates/ -->
<body data-state="ready"> … </body>
```

- One PNG per declared state (`hud-mockup.ready.png`, `hud-mockup.cooling.png`), applied via `data-state`. The PNGs are attached to the issue; the HTML lives on the temporary `mockups/42` branch and is deleted with it when the spec closes.
- Reusable pieces (a `theme.css` with the game's palette and fonts, layout templates like [`hud-overlay.html`](../examples/repo/design/mockups/templates/hud-overlay.html)) live in `design/mockups/templates/` on main. `theme.css` can later be generated from a Godot `Theme` resource.
- No network access is allowed during the screenshot (blocked via CDP), so renders are reproducible.

## Godot integration points

```mermaid
flowchart LR
    S["spec issue"] -->|"tuning export:"| E["[Export] properties<br/>(.cs)"]
    S -->|"Input table"| PG["project.godot [input]"]
    S -->|"gamespec-scene"| T[".tscn files"]
    S -->|"layers"| PL["project.godot [layer_names]"]
    S -->|"assets"| FS["res:// files"]
    S -->|"verify"| GT["Godot headless:<br/>gdUnit4 (C#) / GUT tests"]
    G["gamespec-godot"] -.reads.-> E & PG & T & PL & FS
    G -.runs.-> GT
```

**Future (not v1):** a small Godot editor plugin, `addons/gamespec/`, that shows the linked spec for the selected scene and live tuning sliders bound to the `gamespec-tuning` ranges. The binary stays the source of rules; the plugin only shells out to `gamespec --format json`.

## Extension hook (D8: no AI in v1)

gamespec never calls a model itself in v1. To leave room for later, `gamespec.toml` can name **external commands** for lifecycle events:

```mermaid
flowchart LR
    E["check · approve · verify · archive"] -->|"JSON on stdin:<br/>issue, diagnostics, diff"| H["your command<br/>(could call any model)"]
    H -->|"JSON: advisory notes"| C["posted as a comment<br/>marked 'advisory'"]
    E -->|"pass/fail decided before the hook runs"| R["result unchanged"]
```

- Hooks are **advisory only**: they can add a comment, never change a check result, a field or the body.
- Off by default; no built-in model clients, no API keys in gamespec.
- If agents keep falling short at one lifecycle step, that step is where a hook goes first.

## Determinism guarantees

| Guarantee | How |
|-----------|-----|
| Same input → byte-identical output | Sorted maps, fixed float formatting, no timestamps in renders |
| Renders are reproducible | Pinned mermaid.js inside the binary, fixed fonts embedded, network blocked |
| Freshness is checkable | Each rendered asset has a `.gamespec.json` sidecar with the source hash and gamespec version |
| Format evolution is safe | *Spec format* field; `gamespec migrate` upgrades spec issues between format versions |

## Performance targets

| Operation | Target |
|-----------|--------|
| `check` a single spec | < 20 ms |
| `check` 100 specs + Godot project cross-checks | < 200 ms |
| Render all `gamespec-*` blocks for one spec | < 50 ms |
| Mermaid render (warm browser) | < 150 ms per diagram |
| Binary size | < 25 MB (with embedded mermaid.js + class DB) |
