<!--
Example body of GitHub issue #42 · title: "Player dash"
Native GitHub data (the truth for metadata, decision R3):
  Issue type:  Gameplay
  Fields:      Spec type = mechanic · Tier = M · Spec status = ready · Pillars = fast-movement, readable-combat
               Systems = movement, player, hud · Spec format = 1 · Approved by / Approved at / Spec hash = (empty until approved)
  Blocked by:  #40
  Sub-issues:  #43–#48 (created by `gamespec slice`)
-->

## TL;DR

| | |
|---|---|
| **What** | A short, fast horizontal burst with brief invulnerability, once on the ground and once per jump in the air |
| **Why** | Pillar *fast-movement*: skilled players cut through levels and slip past attacks |
| **Player sees** | Afterimage trail, whoosh, a HUD pip that empties and refills |
| **Size / risk** | M · medium: touches collision, the player state machine and the HUD |
| **Touches** | [Movement](../wiki/System-Movement.md) · player · hud |
| **Review focus** | ① [State machine](#state-machine) ② [Tuning ranges](#tuning) ③ [HUD mockup](#hud) |

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Grounded
    Grounded --> Dash: dash pressed + ready
    Airborne --> Dash: dash pressed + air_dash_left
    Dash --> Recovery: after dash_duration
    Dash --> Recovery: hit wall
    Recovery --> Grounded: on floor
    Recovery --> Airborne: in air
    Grounded --> Airborne: jump / walk off
    Airborne --> Grounded: land (refill air dash)
```

## Intent

The player should feel like a blur that the world can't pin down. The dash gives expert players a skill expression tool without blocking new players: it is optional on the critical path of World 1 and required only in optional challenge rooms.

## Scope

| In | Out | Later |
|----|-----|-------|
| Horizontal dash (left/right) | Vertical / diagonal dash | 8-way dash upgrade (`ability`) |
| 1 ground dash, 1 air dash per airtime | Dash attack (damage) | Dash-cancel from attacks |
| I-frames during part of the dash | Dashing through enemies' bodies | Phase-through gates |
| HUD cooldown pip | Dash stamina meter | Upgrade: 2 air dashes |
| Afterimage VFX + whoosh SFX + small shake | Unique per-skin VFX | Haptics tuning per controller |

## Player Experience

**Stories**

| ID | As a player I want… | So that… | Priority |
|----|---------------------|----------|:--------:|
| ST-1 | to dash across gaps and spike runs | I move fast and feel skilled | P1 |
| ST-2 | to dash through an enemy's attack at the right moment | I survive by timing, not by luck | P1 |
| ST-3 | to see when my dash is ready again | I can plan my next move | P2 |

**Input**

| Action | KB/M | Gamepad | Touch | Buffer |
|--------|------|---------|-------|--------|
| `dash` (+new) | `Shift` | `RB` / `R1` | Swipe button right-bottom | {dash_buffer} |

**Journey through the test room**

```mermaid
journey
    title First minute with the dash
    section Discover
      Prompt shows dash button: 3: Player
      First dash on flat ground: 4: Player
    section Use
      Clear the spike run: 5: Player
      Mistime and hit the wall: 2: Player
    section Master
      Dash through slime bounce: 5: Player
```

## Behavior

### State machine

The full player state machine after this change. New states are **Dash** and **DashRecovery**.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Run: move input
    Run --> Idle: no input
    Idle --> Jump: jump
    Run --> Jump: jump
    Jump --> Fall: apex
    Run --> Fall: walk off ledge
    Fall --> Idle: land
    Idle --> Dash: dash ∧ dash_ready
    Run --> Dash: dash ∧ dash_ready
    Jump --> Dash: dash ∧ air_dash_left
    Fall --> Dash: dash ∧ air_dash_left
    Dash --> DashRecovery: dash_duration elapsed ∨ wall hit
    DashRecovery --> Idle: on floor
    DashRecovery --> Fall: in air
    state Dash {
        [*] --> Invulnerable
        Invulnerable --> Vulnerable: iframe_window elapsed
    }
```

### Timing

```gamespec-frames
fps: 60
dash: startup 0 | active 9 [iframes 6] | recovery 4
```

### Rules

#### REQ-DASH-001 · Dash on input `ADDED`
WHEN the player presses `dash` WHILE in state `Idle|Run` AND `dash_ready` THE player SHALL travel {dash_distance} over {dash_duration} in the facing direction.

- **Scenario: grounded dash right.** GIVEN player idle on floor facing right · WHEN `dash` pressed · THEN x increases by {dash_distance} (±1 px) and state ends in `Idle`.
- **Scenario: direction held overrides facing.** GIVEN facing right, holding left · WHEN `dash` pressed · THEN the dash goes left.

#### REQ-DASH-002 · Air dash limit `ADDED`
WHEN the player presses `dash` WHILE in state `Jump|Fall` THE player SHALL dash only if fewer than {air_dashes} air dashes have been used since leaving the floor.

- **Scenario: one air dash.** GIVEN player jumped and air-dashed once · WHEN `dash` pressed again before landing · THEN nothing happens and no SFX plays.
- **Scenario: refill on land.** GIVEN air dash used · WHEN the player lands · THEN the air dash is available again.

#### REQ-DASH-003 · No gravity during dash `ADDED`
WHILE in state `Dash` THE player SHALL keep vertical velocity at 0.

- **Scenario: flat air dash.** GIVEN player falling · WHEN dash starts · THEN y is unchanged until `DashRecovery`.

#### REQ-DASH-004 · Invulnerability window `ADDED`
WHILE in state `Dash` AND less than {iframe_window} has elapsed THE player SHALL ignore damage from `enemy_hit` areas.

- **Scenario: dodge the slime bounce.** GIVEN a slime hitbox overlapping the dash path · WHEN the player dashes through within the window · THEN no damage is taken.
- **Scenario: late overlap.** GIVEN overlap begins after {iframe_window} · THEN damage applies normally.

#### REQ-DASH-005 · Walls stop the dash `ADDED`
IF the player collides with `world` during `Dash` THEN THE player SHALL stop flush against the wall and enter `DashRecovery`.

- **Scenario: dash into a wall.** GIVEN a wall 1 tile ahead · WHEN `dash` pressed · THEN the player ends touching the wall with no overlap at any frame rate (30–240 fps).

#### REQ-DASH-006 · Cooldown and buffer `ADDED`
WHEN `dash` is pressed WHILE the cooldown is active AND less than {dash_buffer} remains THE player SHALL dash as soon as the cooldown ends.

- **Scenario: buffered dash.** GIVEN cooldown has 50 ms left · WHEN `dash` pressed · THEN the dash starts on the frame the cooldown ends.

#### REQ-MOVE-004 · Momentum after dash `MODIFIED`
WHEN `DashRecovery` ends THE player SHALL keep {dash_exit_speed_ratio} of the dash speed as horizontal velocity, then decelerate normally.

- **Scenario: smooth exit.** GIVEN a dash right ends in the air · THEN horizontal speed equals dash speed × {dash_exit_speed_ratio} on the first `Fall` frame.

## Space

Test room for building and playtesting (`res://levels/test/dash_test_room.tscn`). The spike run (5 tiles = 80 px) is shorter than {dash_distance}.

```gamespec-map
title: Dash test room
tile: 16px
legend:
  "#": wall
  ".": air
  "=": floor
  "P": player spawn
  "^": spikes
  "E": slime (bounces every 1.2 s)
  "W": tall wall (wall-stop test)
---
##############################
#............................#
#............................#
#P.....^^^^^.......E.....W...#
#======.....=============W===#
##############################
```

## Presentation

### HUD

One pip under the health bar. Full = ready, radial fill while cooling. The second, smaller pip shows the air dash and appears only while airborne.

| State: ready | State: cooling |
|---|---|
| ![HUD ready](../wiki/_assets/issue-42/hud-mockup.ready.png) <!-- gamespec:render src=hud-mockup.html state=ready --> | ![HUD cooling](../wiki/_assets/issue-42/hud-mockup.cooling.png) <!-- gamespec:render src=hud-mockup.html state=cooling --> |

Source: [`hud-mockup.html`](../wiki/_assets/issue-42/hud-mockup.html) (wiki repo). In the real issue, the two PNGs are issue attachments (`github.com/user-attachments/assets/…`), uploaded by `gamespec push`.

### Feedback cues

| Event | VFX | SFX | Shake/Hitstop | Haptic |
|-------|-----|-----|---------------|--------|
| Dash start | Afterimage ×3, @asset:vfx_afterimage | @asset:sfx_dash_whoosh | shake {dash_shake} | light 40 ms |
| I-frame dodge succeeded | White flash on sprite 1 frame | @asset:sfx_dodge_ting | hitstop {dodge_hitstop} | medium 60 ms |
| Wall stop | Dust puff | @asset:sfx_wall_bump | none | light 30 ms |
| Dash refilled | HUD pip pop | @asset:sfx_pip_ready (quiet) | none | none |
| Dash denied (no air dash) | none | none | none | none |

### Assets

| ID | Type | State | Path | License |
|----|------|-------|------|---------|
| `vfx_afterimage` | shader + GPUParticles2D | placeholder | `res://vfx/afterimage.tscn` | own |
| `sfx_dash_whoosh` | audio | placeholder | `res://audio/sfx/dash_whoosh.ogg` | CC0 (placeholder) |
| `sfx_dodge_ting` | audio | placeholder | `res://audio/sfx/dodge_ting.ogg` | CC0 (placeholder) |
| `sfx_wall_bump` | audio | placeholder | `res://audio/sfx/wall_bump.ogg` | CC0 (placeholder) |
| `sfx_pip_ready` | audio | placeholder | `res://audio/sfx/pip_ready.ogg` | CC0 (placeholder) |
| `ui_dash_pip` | texture | placeholder | `res://ui/hud/dash_pip.png` | own |

## Tuning

```gamespec-tuning
dash_distance =         { default = 96, unit = "px", min = 48, max = 160, export = "Player.DashDistance" }
dash_duration =         { default = 0.15, unit = "s", min = 0.08, max = 0.3, export = "Player.DashDuration" }
dash_cooldown =         { default = 0.6, unit = "s", min = 0.2, max = 2.0, export = "Player.DashCooldown" }
iframe_window =         { default = 0.1, unit = "s", min = 0, max = 0.15, export = "Player.IframeWindow", constraint = "<= dash_duration" }
air_dashes =            { default = 1, unit = "count", min = 0, max = 3, export = "Player.AirDashes" }
dash_buffer =           { default = 0.1, unit = "s", min = 0, max = 0.2, export = "Player.DashBuffer" }
dash_exit_speed_ratio = { default = 0.4, unit = "ratio", min = 0, max = 1, export = "Player.DashExitSpeedRatio" }
dash_shake =            { default = 2, unit = "px", min = 0, max = 6, export = "CameraRig.DashShake" }
dodge_hitstop =         { default = 0.05, unit = "s", min = 0, max = 0.1, export = "HitStop.DodgeDuration" }
```

Implied dash speed = {dash_distance} / {dash_duration} = 640 px/s (run speed is 180 px/s).

## Technical Approach

### Scene changes

```gamespec-scene
Player (CharacterBody2D) script=Player.cs
├─ StateMachine (Node) script=StateMachine.cs
│  ├─ Idle, Run, Jump, Fall (Node)
│  ├─ Dash (Node) script=States/DashState.cs +new
│  └─ DashRecovery (Node) script=States/DashRecoveryState.cs +new
├─ Sprite (AnimatedSprite2D) ~changed (dash animation)
├─ Hurtbox (Area2D) layer=player_hurt mask=enemy_hit
│  └─ Shape (CollisionShape2D)
├─ DashCooldown (Timer) one_shot=true +new
└─ Afterimage (GPUParticles2D) +new
```

### Signals

```mermaid
sequenceDiagram
    participant Dash as Dash state
    participant P as Player
    participant HUD as HUD (DashPips)
    participant Cam as CameraRig
    participant Audio as AudioBus
    Dash->>P: dash_started(direction)
    P-->>HUD: dash_availability_changed(ground_ready, air_left)
    P-->>Cam: shake(dash_shake)
    P-->>Audio: play(sfx_dash_whoosh)
    Dash->>P: dash_ended(reason: timeout|wall)
    P-->>HUD: dash_cooldown_progress(t)
```

### Decisions

| Decision | Chosen | Rejected | Why |
|----------|--------|----------|-----|
| Movement during dash | Set `Velocity`, `MoveAndSlide()` each physics frame | Tween position | Tween ignores collision; root cause of tunneling bugs |
| I-frames | Disable `Hurtbox.Monitorable` for the window | Global "invulnerable" flag | Localized; no other system needs to check a flag |
| Cooldown | `Timer` node | Manual delta counter | Visible in the editor; signals for the HUD |

## Constraints

| Metric | Budget | Platform |
|--------|--------|----------|
| Afterimage particles alive | ≤ 24 | all |
| Extra draw calls during dash | ≤ 3 | web |
| Frame-rate independence | Same distance ±1 px at 30, 60, 144, 240 fps | all |

**Accessibility:** WHERE *reduced motion* is enabled, the afterimage and shake are off (REQ to be added in #40's settings follow-up).

## Verification

| ID | Covers | Kind | Pass when |
|----|--------|------|-----------|
| V-1 | REQ-DASH-001 | auto | `DashDistanceMatchesTuning` passes at 30/60/144/240 fps (±1 px) |
| V-2 | REQ-DASH-002 | auto | `AirDashLimitedPerAirtime` passes |
| V-3 | REQ-DASH-003 | auto | `NoGravityDuringDash` passes |
| V-4 | REQ-DASH-004 | auto | `IFramesOnlyInsideWindow` passes (in / out of window) |
| V-5 | REQ-DASH-005 | auto | `WallStopNeverOverlaps` passes at all frame rates |
| V-6 | REQ-DASH-006 | auto | `BufferedDashFiresOnCooldownEnd` passes |
| V-7 | REQ-MOVE-004 | auto | `ExitMomentumKeepsRatio` passes |
| PT-1 | ST-1 | playtest | ≥ 4 of 5 testers clear the spike run within 3 tries |
| PT-2 | ST-2 | playtest | ≥ 3 of 5 testers dodge the slime bounce on purpose within 2 min |
| PT-3 | ST-3 | playtest | 5 of 5 testers can say when the dash is ready, when asked |

## Risks & Questions

| Risk | Likelihood | Impact | Mitigation |
|------|:----------:|:------:|------------|
| Tunneling through thin walls at low fps | M | H | `MoveAndSlide` + V-5 at 30 fps |
| Dash trivializes World 1 combat | M | M | Cooldown ≥ 0.6 s; revisit in PT-2 |

All questions resolved (was: `[?] ground + air dash share one cooldown?` → **Yes, one cooldown; the air dash count is separate.**)

## Tasks

| # | Slice | Covers | Depends | Size |
|---|-------|--------|---------|:----:|
| T1 | Dash + DashRecovery states, ground dash, wall stop, tests | REQ-DASH-001, REQ-DASH-003, REQ-DASH-005 | — | M |
| T2 | Air dash limit, cooldown and buffer | REQ-DASH-002, REQ-DASH-006 | T1 | S |
| T3 | I-frames window | REQ-DASH-004 | T1 | S |
| T4 | Exit momentum | REQ-MOVE-004 | T1 | S |
| T5 | HUD pips, VFX, SFX, shake (placeholders) | ST-3 | T2 | M |
| T6 | Dash test room scene | ST-1, ST-2 | T1 | S |

## Agent Notes

<details>
<summary>Implementation notes for agents (files, gotchas, ordering)</summary>

- **Files:** `Player/Player.cs`, `Player/States/DashState.cs` (+new), `Player/States/DashRecoveryState.cs` (+new), `UI/Hud/DashPips.tscn` + `DashPips.cs` (+new), `project.godot` (`[input]` add `dash`).
- Add `dash` to the InputMap with the bindings from the Input table. Keep the `ui_*` actions untouched.
- Every tuning param is an `[Export(PropertyHint.Range, "min,max,step")]` property, using the min/max from the tuning block.
- Use the shared `StateMachine` (ENG-5); states emit; the Player relays signals (ENG-4). Declare signals as `[Signal] public delegate void DashStartedEventHandler(Vector2 direction);`.
- Tests go in `Tests/Player/DashTests.cs` (gdUnit4, `[TestSuite]`). Override `Engine.PhysicsTicksPerSecond` for the fps matrix.
- Gotcha: `IsOnWall()` is only valid after `MoveAndSlide()`; check it after the move in the same frame.
- Gotcha: reset the air dash count in `Idle`/`Run` `Enter()`, not on the `Landed` signal (it fires before the state change).
- Gotcha: every class using `[Signal]` or `[Export]` must be `partial`.

</details>

## Changelog

| Date | Change | Re-approved |
|------|--------|:-----------:|
| — | — | — |
