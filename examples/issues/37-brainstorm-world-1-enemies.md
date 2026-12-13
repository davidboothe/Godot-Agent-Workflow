<!-- Example body of GitHub issue #37 · title: "Brainstorm: World 1 enemies" · labels: kind:brainstorm -->
<details><summary>gamespec metadata</summary>

```toml
gamespec = 1
kind = "brainstorm"
topic = "Enemy roster for World 1"
pillars = ["readable-combat", "fast-movement"]
```

</details>


## Prompt

Which enemies teach and test the dash (#42) without being frustrating?

## Idea cards

| ID | Idea | Fun hook | Teaches | Cost | Pillar fit | Verdict |
|----|------|----------|---------|:----:|:----------:|:-------:|
| I-1 | Slime that bounces on a rhythm | Read the beat, dash through | Dash i-frames | S | ✅ | ⭐ promote |
| I-2 | Charging boar | Bait the charge, dodge past | Dash timing | S | ✅ | ⭐ promote |
| I-3 | Splitter slime (splits on hit) | Crowd control puzzle | Dash through gaps | M | ✅ | 🤔 later |
| I-4 | Invisible ghost | Surprise | — | M | ❌ breaks *readable-combat* | ✗ |
| I-5 | Turret with slow bullets | Weave through patterns | Air dash | S | ✅ | ⭐ promote |

```mermaid
quadrantChart
    title Fun vs. cost
    x-axis "Cheap" --> "Expensive"
    y-axis "Meh" --> "Fun"
    quadrant-1 "Plan carefully"
    quadrant-2 "Do first"
    quadrant-3 "Skip"
    quadrant-4 "Avoid"
    "I-1 Bounce slime": [0.2, 0.75]
    "I-2 Boar": [0.25, 0.7]
    "I-3 Splitter": [0.55, 0.8]
    "I-4 Ghost": [0.55, 0.25]
    "I-5 Turret": [0.2, 0.55]
```

## Teach → Test → Twist

```mermaid
flowchart LR
    T1["Teach<br/>I-1 alone, wide room"] --> T2["Test<br/>I-1 + spike run"]
    T2 --> T3["Twist<br/>I-2 charges through the slime's rhythm"]
    T3 --> T4["Conclude<br/>I-5 turret gauntlet with air dash"]
```

## Next

`gamespec promote 37 I-1 --type enemy`
