# Workout Notation System (WNS)

*A precise symbolic language for encoding exercise routines*

## Problem This Notation Solves

Traditional workout logging is ambiguous:
- "3 sets of 10 pushups" - What rest? What tempo? What failure point?
- "Bench press 135×5×3" - Warmup sets? RPE? Form cues?

**WNS makes workouts reproducible and analyzable.**

---

## Core Primitives

### Exercise Symbols
Use standard abbreviations or create your own:
- `BP` = Bench Press
- `SQ` = Squat
- `DL` = Deadlift
- `PU` = Pull-up
- `PS` = Push-up
- `RW` = Row

### Weight Notation
- `135` = 135 pounds/kg (specify units in workout header)
- `BW` = Bodyweight
- `BW+25` = Bodyweight + 25 lbs/kg
- `@80%` = 80% of one-rep max

### Set Structure: `weight × reps × sets`
- `135×5×3` = 3 sets of 5 reps at 135 lbs
- `BW×10×4` = 4 sets of 10 reps at bodyweight

### Tempo: `(eccentric-pause-concentric-pause)`
- `(3-1-1-0)` = 3 sec down, 1 sec pause, 1 sec up, no pause at top
- `(2-0-X-0)` = 2 sec down, no pause, explosive up, no pause
- `(1-1-1-1)` = slow and controlled throughout

### Rest Intervals: `|time|`
- `|90s|` = 90 seconds rest
- `|2m|` = 2 minutes rest
- `|:30|` = 30 seconds rest

### Intensity Markers
- `^` = To failure
- `~8` = RPE 8 (rate of perceived exertion, scale 1-10)
- `≈` = As Many Reps As Possible (AMRAP)

### Form Cues: `[cue]`
- `[pause]` = Pause at bottom/top
- `[1.5]` = 1.5 rep style (full + half)
- `[wide]` = Wide grip
- `[close]` = Close grip

---

## Combination Rules

### Basic Exercise
```
BP 135×5×3 (3-0-1-0) |90s|
```
**Reads**: Bench press, 135 lbs, 5 reps, 3 sets, 3-second eccentric, explosive concentric, 90-second rest

### Exercise to Failure
```
PU BW×≈×3 ~9 |2m|
```
**Reads**: Pull-ups, bodyweight, AMRAP, 3 sets, RPE 9, 2-minute rest

### Form Variation
```
SQ 225×3×5 (3-1-1-0) [pause] |3m|
```
**Reads**: Squat, 225 lbs, 3 reps, 5 sets, slow tempo with pause at bottom, 3-minute rest

### Progressive Sets (Pyramids)
```
BP: 95×8 → 115×6 → 135×4 → 155×2 |90s|
```
**Reads**: Bench press pyramid: 95×8, then 115×6, then 135×4, then 155×2, all with 90-second rest

### Supersets: `{A + B}`
```
{BP 135×8×3 + RW 100×10×3} |60s|
```
**Reads**: Superset of bench press and rows, 3 rounds, 60-second rest between rounds

### Dropsets: `weight >> weight >> weight`
```
BP: 185×6 >> 155×8 >> 135×10 [no rest]
```
**Reads**: Bench press dropset: 185×6, immediately drop to 155×8, immediately drop to 135×10

---

## Complete Workout Examples

### Example 1: Strength Focus
```
=== WORKOUT: Upper Strength ===
Date: 2025-12-02
Units: lbs

BP 185×5×5 (3-0-X-0) |3m| ~7
→ warm: 45×10, 95×5, 135×3

RW 135×8×4 (2-0-1-1) [wide] |2m| ~8

{
  PS BW×15×3 (2-0-1-0) +
  PU BW×8×3 (2-1-X-0)
} |90s|

BP 135×≈ (2-0-1-0) ^ [close]
→ finisher set
```

### Example 2: Hypertrophy Focus
```
=== WORKOUT: Leg Hypertrophy ===
Date: 2025-12-02
Units: kg

SQ 100×12×4 (3-1-1-0) |90s| ~8
→ tempo emphasis

SQ 60×20 (2-0-1-0) |0s|
→ widowmaker set

{
  Lunge 40×10×3 [each leg] +
  Calf BW+20×15×3 (1-2-1-0)
} |60s| ~9
```

---

## Notation Patterns (What Makes This Work)

### 1. Compositionality
Each symbol is independent:
- `BP` specifies movement
- `135` specifies load
- `×5×3` specifies volume
- `(3-0-1-0)` specifies tempo
- `|90s|` specifies rest

You can combine any valid symbols: `BP 135×5×3 (3-0-1-0) |90s| ~7 [pause]`

### 2. Economy
Frequent concepts are shortest:
- Weight-reps-sets is just `135×5×3`
- Standard tempo can be omitted (defaults to `(1-0-1-0)`)
- Standard rest can be omitted (defaults to `|90s|`)

### 3. Visual Correspondence
- `×` suggests multiplication (sets × reps)
- `|time|` looks like a pause/rest
- `→` shows progression/sequence
- `+` shows combination (supersets)
- `>>` shows descending (dropsets)

### 4. Extensibility
Add new symbols as needed:
- `[tempo pause]` for longer pauses
- `~cluster~` for cluster sets
- `{A ↔ B}` for alternating sets
- `@1RM` for percentage of max

---

## Practice Exercises

### Reading Practice
Decode these into plain English:

1. `BP 155×8×3 (2-0-X-0) |2m| ~8`
2. `{SQ 185×5×5 + PU BW×10×5} |90s|`
3. `DL: 135×5 → 185×5 → 225×3 → 275×1 |3m|`
4. `PS BW×≈ (3-1-1-1) ^ [wide]`

### Writing Practice
Encode these into WNS:

1. "Squat 200 lbs for 5 sets of 5 reps, with 3-second eccentric and 3-minute rest, RPE 7"
2. "Superset: Bench press 135×10 for 3 sets paired with rows 115×12 for 3 sets, 60-second rest"
3. "Pull-ups at bodyweight, as many reps as possible for 4 sets, 2-minute rest, to failure each set"
4. "Deadlift pyramid: warmup at 135×8, then 225×5, then 315×3, then 405×1, with 3-minute rest"

### Design Challenge
**Extend WNS to encode:**
1. Cluster sets (e.g., 3 reps, rest 20s, 3 reps, rest 20s, 3 reps = 1 set)
2. Mechanical drop sets (change exercise variation instead of weight)
3. Rest-pause sets (go to failure, rest 15s, continue)

---

## What You Learn From This Notation

1. **Domain Primitives**: Workouts decompose into: movement, load, volume, tempo, rest, intensity
2. **Compositional Rules**: Independent dimensions can combine freely
3. **Default Values**: Common cases can be implicit (standard rest, standard tempo)
4. **Visual Semantics**: Symbol shape suggests meaning (`×` for multiplication, `|` for pause)
5. **Progressive Extension**: Start simple, add complexity as needed

**Next**: Study `emotion-notation.md` to see completely different primitives applied to internal states.
