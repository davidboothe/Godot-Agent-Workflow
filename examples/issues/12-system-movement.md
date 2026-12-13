<!-- Example body of GitHub issue #12 · title: "System: Movement" · labels: kind:system, pinned -->
<details><summary>gamespec metadata</summary>

```toml
gamespec = 1
kind = "system"
system = "movement"
```

</details>


> Living document: the current truth. Pinned issue. Changed only by `gamespec archive`, which merges the deltas from closed change issues.

## Requirements

### REQ-MOVE-001 · Run
WHEN horizontal input is held THE player SHALL accelerate to {run_speed} over {run_accel_time}.

### REQ-MOVE-002 · Jump
WHEN `jump` is pressed WHILE grounded or within {coyote_time} of leaving the floor THE player SHALL jump to {jump_height}.

### REQ-MOVE-003 · Variable jump
WHEN `jump` is released WHILE rising THE player SHALL multiply vertical velocity by {jump_cut_ratio}.

### REQ-MOVE-004 · Momentum
WHEN movement input stops THE player SHALL decelerate to 0 over {run_decel_time}.

> #42 proposes `MODIFIED` REQ-MOVE-004 (momentum after dash). After archive, this section will show the merged text and a history link.

## Tuning

```gamespec-tuning
run_speed:      { default: 180,  unit: px/s, min: 100, max: 300, export: Player.run_speed }
run_accel_time: { default: 0.08, unit: s,    min: 0,   max: 0.3, export: Player.run_accel_time }
run_decel_time: { default: 0.06, unit: s,    min: 0,   max: 0.3, export: Player.run_decel_time }
jump_height:    { default: 56,   unit: px,   min: 32,  max: 96,  export: Player.jump_height }
coyote_time:    { default: 0.1,  unit: s,    min: 0,   max: 0.2, export: Player.coyote_time }
jump_cut_ratio: { default: 0.5,  unit: ratio, min: 0,  max: 1,   export: Player.jump_cut_ratio }
```

## History

| Spec | Change | Archived |
|------|--------|----------|
| #40 | Initial movement | 2026-12-01 |
