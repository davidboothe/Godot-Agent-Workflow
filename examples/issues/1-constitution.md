<!-- Example body of GitHub issue #1 · title: "Constitution" · labels: kind:constitution, pinned -->
<details><summary>gamespec metadata</summary>

```toml
gamespec = 1
kind = "constitution"
```

</details>


## Pillars

| Key | Pillar | Measurable guard |
|-----|--------|------------------|
| `fast-movement` | Movement is the core joy; nothing stops momentum for long. | No forced stop > 0.3 s outside cutscenes |
| `readable-combat` | Every threat is telegraphed and fair. | Enemy telegraph ≥ 0.4 s |
| `short-sessions` | A meaningful run fits in 10 minutes. | Checkpoint ≤ 90 s apart |

## Engineering rules

| ID | Rule |
|----|------|
| ENG-1 | C# for all game code (.NET 8, nullable enabled). GDScript only for `@tool` editor glue, with an `architecture` ADR. |
| ENG-2 | Every tunable number is an `[Export]` property on a node or `Resource`. |
| ENG-3 | Compose scenes; inheritance depth ≤ 2. |
| ENG-4 | Signals up, calls down. No `GetParent()` chains. |
| ENG-5 | Player and enemy logic use the shared `StateMachine` node. |
