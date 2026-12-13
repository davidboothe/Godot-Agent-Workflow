# Vision & pillars

> Lives in the game repo (`design/vision.md`). Agents see it through `AGENTS.md`. gamespec reads the pillar keys from the table below to validate specs and fill the *Pillars* field options.

**Player fantasy:** a blur the world can't pin down. Fast, readable, bite-sized runs.

```mermaid
flowchart LR
    Run["Run a level"] --> Fight["Read and dodge threats"]
    Fight --> Reward["Collect, unlock"]
    Reward --> Upgrade["Upgrade movement"]
    Upgrade --> Run
```

## Pillars

| Key | Pillar | Measurable guard |
|-----|--------|------------------|
| `fast-movement` | Movement is the core joy; nothing stops momentum for long. | No forced stop > 0.3 s outside cutscenes |
| `readable-combat` | Every threat is telegraphed and fair. | Enemy telegraph ≥ 0.4 s |
| `short-sessions` | A meaningful run fits in 10 minutes. | Checkpoint ≤ 90 s apart |
