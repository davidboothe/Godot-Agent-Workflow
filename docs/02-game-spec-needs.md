# 02 · What a Game Spec Needs

> **Status:** Exploration draft · **Read time:** 8 min · **Next:** [03 · The spec format](03-spec-format.md)

## TL;DR

- A game spec answers **six questions**: *Why is it fun? What does the player do? How does it behave? Where does it happen? What does it look, sound and feel like? How do we know it works?*
- Most answers are better shown than told. Below is a catalog of **25 visual aid types**, each tied to a section and a renderer.
- Everything in this doc becomes a **section** or a **block type** in the [spec format](03-spec-format.md).

## The six questions → spec sections

```mermaid
flowchart LR
    Q1["❤️ Why is it fun?"] --> S1["Intent & Player Fantasy<br/>Pillar fit · Core loop impact"]
    Q2["🎮 What does the player do?"] --> S2["Player Experience<br/>Stories · Journey · Input map"]
    Q3["⚙️ How does it behave?"] --> S3["Behavior<br/>State machines · Flows · Rules (EARS)"]
    Q4["🗺️ Where does it happen?"] --> S4["Space<br/>Layouts · Blockouts · Camera"]
    Q5["✨ Look, sound, feel?"] --> S5["Presentation & Feel<br/>UI mockups · Juice cues · Assets · Tuning"]
    Q6["✅ How do we know it works?"] --> S6["Verification<br/>Scenarios · Automated tests · Playtest checks"]
```

## Content dimensions in detail

| Dimension | What goes in it | Why games need it | Usually required for |
|-----------|-----------------|-------------------|----------------------|
| **Intent** | One-sentence player fantasy, problem or opportunity, pillar alignment | Stops "cool feature" creep that doesn't serve the game | All gameplay types |
| **Scope** | In / out / later, as a 3-column table | Agents over-build when the edges are unclear | All |
| **Player stories** | "As a player I want… so that…" with priority, each independently playable | Keeps vertical slices playable | Feature, mechanic, UI |
| **Player journey** | Emotional beat curve across the interaction | Fun is about pacing, not just function | Mechanic, level, onboarding |
| **Rules** | EARS requirements with IDs (`REQ-DASH-003`) | Precise, testable, machine-checkable | All buildable types |
| **State machine** | Player/enemy/UI states, transitions, guards | Most game bugs are state bugs | Mechanic, enemy, UI flow, boss |
| **Timing / frame data** | Startup, active, recovery, cooldown, input buffer, coyote time | Feel lives in milliseconds | Combat, movement, abilities |
| **Tuning parameters** | Name, unit, default, min, max, owner (designer/code), `[Export]` mapping | Numbers change constantly; they must be visible and tweakable | Mechanic, enemy, economy, camera |
| **Input** | Actions, default bindings (KB/M, gamepad, touch), buffering, rebinding | Controller parity and rebinding are easy to forget | Mechanic, UI, controls |
| **Space** | Level layout, encounter placement, metrics (jump height vs. gap width) | Level geometry must match mechanic metrics | Blockout, level, encounter |
| **Camera** | Framing, follow rules, dead zones, shake | Camera is half of feel | Mechanic, level, camera |
| **UI / HUD** | Wireframe or mockup, states (normal, disabled, focused), navigation graph | Reviewers judge UI by looking, not reading | UI, HUD, menus, onboarding |
| **Juice & feedback** | VFX, SFX, haptics, hitstop, screen shake, as a cue table (event → feedback) | Missing feedback = "feels bad", and nobody can say why | Mechanic, enemy, UI |
| **Audio** | Cue list, music states, mixing bus, adaptive rules | Audio is often forgotten until the end | Audio, mechanic, level |
| **Narrative** | Dialogue tree, quest graph, barks, localization keys | Branching is unreviewable as prose | Narrative, quest |
| **Data model** | Resources (`.tres`), save data shape, IDs | Data-driven content needs a contract | System, content, save |
| **Architecture** | Scene tree, node types, signals, autoloads, class diagram | Agents need Godot structure; humans need the big picture | Setup, system, feature |
| **Assets** | Manifest: id, type, placeholder/final, owner, path, license | Tracks what's still grey-box | Feature, enemy, level, UI |
| **Performance budget** | Frame time, draw calls, node/physics-body count, memory, per platform | Prevents "works on my PC" | System, level, enemy (swarms), port |
| **Accessibility** | Remapping, colorblind-safe cues, subtitles, difficulty assists, reduced motion | Cheaper to design in than to retrofit | UI, mechanic, audio |
| **Platforms** | Targets and constraints (desktop, web, mobile, Steam Deck, console) | Input and perf differ wildly | Setup, UI, port, perf |
| **Save / persistence** | What persists, when, and how it migrates | Save corruption is the worst bug class | System, progression |
| **Multiplayer** | Authority, sync, prediction, what replicates | Changes everything if added late | Networking |
| **Telemetry** | Events to log for balancing | "Is it fun?" needs data later | Economy, progression, balance |
| **Risks & open questions** | `[?]` markers, assumptions, spikes needed | Uncertainty made explicit | All |
| **Verification** | Given/When/Then scenarios, automated tests (gdUnit4 / GUT), playtest script with pass criteria | Code tests ≠ fun; both are needed | All buildable types |
| **Agent notes** | Files to touch, nodes, signals, ordering, gotchas | Dense detail kept out of the human's way | All buildable types |

## Visual aid catalog

Legend: **GH** = renders natively in GitHub markdown. **gamespec** = rendered by the CLI into SVG/PNG. **✓check** = deterministic validation possible.

| # | Visual | Best for | Format | GH | ✓check |
|---|--------|----------|--------|:--:|:------:|
| V1 | **TL;DR card** | Every spec, top of page | Fixed table (what / why / size / risk / visuals index) | ✅ | ✓ fields present |
| V2 | **State diagram** | Player/enemy/UI/game states | Mermaid `stateDiagram-v2` | ✅ | ✓ parses; states match transition table |
| V3 | **Flowchart** | Decision logic, AI, game rules, input handling | Mermaid `flowchart` | ✅ | ✓ parses |
| V4 | **Sequence diagram** | Signals between nodes, network messages, save flow | Mermaid `sequenceDiagram` | ✅ | ✓ participants exist in scene tree |
| V5 | **Scene tree** | Godot node hierarchy | ` ```gamespec-scene ` indented tree → SVG; also plain text | ✅ (text) | ✓ node types valid Godot classes; diff vs. `.tscn` |
| V6 | **Class / module diagram** | Base classes, autoloads, architecture | Mermaid `classDiagram` | ✅ | ✓ parses |
| V7 | **Level layout / tilemap** | Blockouts, test rooms, encounter placement | ` ```gamespec-map ` ASCII grid + legend → SVG | ✅ (text) | ✓ legend complete, metrics (gap ≤ jump range) |
| V8 | **Top-down zone map** | World/level connectivity, metroidvania gating | Mermaid `flowchart` or `block-beta` | ✅ | ✓ every gate has a key |
| V9 | **Low-fi wireframe** | UI layout, quick review | ` ```gamespec-wire ` box DSL → SVG | ✅ (text) | ✓ every element has a state list |
| V10 | **Hi-fi UI mockup** | HUD, menus, final look | HTML/CSS file → PNG screenshot (headless Chromium) | ✅ (PNG) | ✓ screenshot up to date (hash) |
| V11 | **UI navigation graph** | Menu flow, focus order for gamepad | Mermaid `flowchart` | ✅ | ✓ every screen reachable + has back |
| V12 | **Frame-data timeline** | Attacks, dashes, animations, i-frames | ` ```gamespec-frames ` → SVG bar; or Mermaid `gantt` | ✅ | ✓ phases sum to total; matches tuning |
| V13 | **Tuning table** | All numbers | ` ```gamespec-tuning ` (YAML/TOML) → table | ✅ | ✓ default within min/max; drift vs. `[Export]` |
| V14 | **Tuning curve** | Damage scaling, XP curves, difficulty ramps | Mermaid `xychart-beta` | ✅ | ✓ matches formula if given |
| V15 | **Player journey / beat chart** | Emotional pacing of a level or feature | Mermaid `journey` or `xychart-beta` (intensity over time) | ✅ | — |
| V16 | **Economy flow** | Sources and sinks of currency/resources | Mermaid `sankey-beta` | ✅ | ✓ sources/sinks balance |
| V17 | **Loot / probability chart** | Drop tables, gacha, spawn weights | Mermaid `pie` + table | ✅ | ✓ weights sum to 100% |
| V18 | **Dialogue / quest graph** | Branching narrative | Mermaid `flowchart` | ✅ | ✓ no dead ends; all keys localized |
| V19 | **Input map** | Actions × devices | Table, optional controller diagram SVG | ✅ | ✓ actions exist in `project.godot` |
| V20 | **Feedback cue table** | Juice: event → VFX/SFX/shake/haptic | Table | ✅ | ✓ every state transition has a cue or an explicit "none" |
| V21 | **Idea / priority quadrant** | Brainstorm: fun vs. cost | Mermaid `quadrantChart` / `mindmap` | ✅ | — |
| V22 | **Before / after media** | Bugs, polish, regressions | PNG/GIF/MP4 issue attachments | ✅ | ✓ links resolve |
| V23 | **Reference board** | Art direction, feel references | Image grid + "what to take from each" | ✅ | — |
| V24 | **Hitbox / collision diagram** | Hurtboxes, layers, masks | ` ```gamespec-shapes ` → SVG; plus layer matrix table | ✅ (text) | ✓ layers named in `project.godot` |
| V25 | **Gameplay clip** | Feel references, prototype captures, bug repros, polish before/after, playtest moments | MP4/WebM issue attachment (plays inline); captured with Godot's Movie Maker mode (`--write-movie`) or a screen recorder | ✅ | ✓ ≤ size limit; H.264; on its own line |

### Rendering strategy at a glance

```mermaid
flowchart LR
    subgraph Native["Renders on GitHub as-is"]
        M["Mermaid blocks"]
        T["Tables"]
        I["Images / GIFs"]
    end
    subgraph Rendered["Rendered by gamespec (Rust)"]
        G1["gamespec-map"] --> SVG1["SVG"]
        G2["gamespec-wire"] --> SVG2["SVG"]
        G3["gamespec-frames"] --> SVG3["SVG"]
        G4["gamespec-scene"] --> SVG4["SVG"]
        H["mockup.html"] -->|"headless Chromium<br/>(driven from Rust)"| PNG["PNG"]
    end
    Rendered -->|"attached to the issue<br/>(user-attachments)"| Native
```

Rule of thumb:
- **Mermaid first.** GitHub renders it, agents write it well, and it diffs cleanly.
- **`gamespec-*` blocks** for game-specific visuals Mermaid can't express (tile maps, frame data, wireframes). Their source is readable text, so they still mean something on GitHub before rendering.
- **HTML mockups** only for hi-fi UI. The PNG is attached to the issue, so it shows without a build.
- **Video** whenever motion is the point: feel, timing, juice, bugs. Videos are attached to the issue and play inline.

## Minimum visuals by type (preview)

The full matrix is in [04 · Issue types](04-issue-types.md). A taste:

| Type | Required visuals | Recommended |
|------|------------------|-------------|
| Mechanic | State diagram, tuning table, feedback cues | Frame timeline, test-room map |
| Enemy / AI | State diagram, decision flowchart, tuning table | Encounter map, hitbox diagram |
| UI screen | Wireframe **or** mockup, navigation graph | Hi-fi mockup, input map |
| Blockout | Level map, metrics table | Beat chart, zone map |
| Bug | Repro steps, expected vs. actual | Before/after media, state diagram of the broken path |
| Architecture | Class or scene diagram, decision table | Sequence diagram |

## Anti-patterns the format should block

| Anti-pattern | Detected by | Fix |
|--------------|-------------|-----|
| Paragraph > ~80 words | `gamespec check` (prose rule) | Split it, or turn it into a table or list |
| Section with no visual where one is required | Required-visual rule | Add the diagram |
| "Feels good" as acceptance criterion | Playtest rule: criteria need an observable threshold | "8/10 testers complete the gap on first or second try" |
| Magic numbers in prose ("dash ~5 tiles") | Tuning rule: numbers with units must reference a tuning param | Move them to the tuning table and reference `{dash_distance}` |
| Implementation in the intent section | Section-scope lint (heuristic, warning only) | Move it to agent notes |
| Unresolved `[?]` at `ready` | Status gate | Answer it or move it to "Later" |
