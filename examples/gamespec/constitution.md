---
gspec: 1
kind: constitution
---

# Constitution

## Pillars

| Key | Pillar | Measurable guard |
|-----|--------|------------------|
| `fast-movement` | Movement is the core joy; nothing stops momentum for long. | No forced stop > 0.3 s outside cutscenes |
| `readable-combat` | Every threat is telegraphed and fair. | Enemy telegraph ≥ 0.4 s |
| `short-sessions` | A meaningful run fits in 10 minutes. | Checkpoint ≤ 90 s apart |

## Engineering rules

| ID | Rule |
|----|------|
| ENG-1 | Typed GDScript. C# only with an `architecture` ADR. |
| ENG-2 | Every tunable number is an `@export` on a node or `Resource`. |
| ENG-3 | Compose scenes; inheritance depth ≤ 2. |
| ENG-4 | Signals up, calls down. No `get_parent()` chains. |
| ENG-5 | Player and enemy logic use the shared `StateMachine` node. |
