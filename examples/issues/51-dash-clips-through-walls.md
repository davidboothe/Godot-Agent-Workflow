<!-- Example body of GitHub issue #51 · title: "Dash clips through thin walls at 30 fps" · labels: type:bug, tier:S, status:draft -->
<details><summary>gamespec metadata</summary>

```toml
gamespec = 1
type = "bug"
tier = "S"
status = "draft"
pillars = ["fast-movement"]
systems = ["movement"]
depends_on = ["#42"]

[approval]  # written by `gamespec approve`, never by hand
by = ""
at = ""
hash = ""
```

</details>


## TL;DR

| | |
|---|---|
| **What** | At 30 fps, dashing into a 1-tile wall can put the player inside or past it |
| **Why** | Breaks REQ-DASH-005; can softlock the player inside geometry |
| **Player sees** | Player pops through the wall or gets stuck in it |
| **Size / risk** | S · high (softlock potential) |
| **Touches** | #12 movement |
| **Review focus** | ① [Repro](#behavior) ② [Fix scope](#scope) |

## Scope

| In | Out | Later |
|----|-----|-------|
| Make the dash collision-safe at 30–240 fps | Changing dash tuning | Generic "unstuck" safety net (`system`) |

## Behavior

**Environment:** Godot 4.5 · build `a1b2c3d` · Windows 11 · `physics_ticks_per_second = 30`

**Repro**

1. Open `res://levels/test/dash_test_room.tscn`, set physics ticks to 30.
2. Stand 1 tile left of the `W` wall in the test room.
3. Press `dash`.

| Expected (REQ-DASH-005) | Actual |
|---|---|
| Player stops flush against the wall | 3 of 10 tries: player ends inside the wall; 1 of 10: on the other side |

**Broken path**

```mermaid
flowchart LR
    A["DashState.Enter()"] --> B["Tween position += dash_distance"]
    B --> C{"collision checked?"}
    C -->|"no: tween ignores physics"| D["❌ overlap / tunnel"]
    style D fill:#fdd,stroke:#c33
```

Root cause (suspected): `DashState.cs` uses a `Tween` on `Position`, which contradicts the decision table in #42 (velocity + `MoveAndSlide()`).

## Verification

| ID | Covers | Kind | Pass when |
|----|--------|------|-----------|
| V-1 | REQ-DASH-005 | auto | `WallStopNeverOverlaps` passes at 30, 60, 144, 240 fps |
| V-2 | REQ-DASH-005 | manual | 0 of 20 dashes at 30 fps overlap the wall |
