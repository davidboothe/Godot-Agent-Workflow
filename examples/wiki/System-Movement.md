<!-- Example GitHub wiki page: System-Movement (living doc, decision R1) -->

> Living document: the current truth. Changed only by `gamespec archive`, which merges the deltas from closed spec issues into this wiki page.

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
run_speed =      { default = 180, unit = "px/s", min = 100, max = 300, export = "Player.RunSpeed" }
run_accel_time = { default = 0.08, unit = "s", min = 0, max = 0.3, export = "Player.RunAccelTime" }
run_decel_time = { default = 0.06, unit = "s", min = 0, max = 0.3, export = "Player.RunDecelTime" }
jump_height =    { default = 56, unit = "px", min = 32, max = 96, export = "Player.JumpHeight" }
coyote_time =    { default = 0.1, unit = "s", min = 0, max = 0.2, export = "Player.CoyoteTime" }
jump_cut_ratio = { default = 0.5, unit = "ratio", min = 0, max = 1, export = "Player.JumpCutRatio" }
```

## History

| Spec | Change | Archived |
|------|--------|----------|
| #40 | Initial movement | 2026-12-01 |
