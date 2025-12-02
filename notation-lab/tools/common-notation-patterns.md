# Common Notation Patterns - Cross-Domain Reference

*Patterns that appear across successful notation systems*

---

## Temporal Patterns (Time & Sequence)

### 1. **Sequential Flow: `→`**
**Meaning:** "Then" or "leads to"
**Examples:**
- Workout: `95×8 → 115×6 → 135×4` (progressive loading)
- Emotion: `⚔³ → ●²` (anger leads to sadness)
- Cooking: `sear → oven finish` (sequential techniques)
- Decision: `IF A THEN B` (consequence)

**Design Principle:** Arrow suggests direction/progression

---

### 2. **Parallel Processes: `∥` or `{A} || {B}`**
**Meaning:** "Simultaneous" or "at the same time"
**Examples:**
- Cooking: `{sear steak} ∥ {reduce sauce}` (parallel tasks)
- Emotion: `◉² & ●³` (joy and sadness simultaneously)

**Design Principle:** Explicit parallelism prevents sequential misinterpretation

---

### 3. **Oscillation: `↔`**
**Meaning:** "Back and forth" or "alternating"
**Examples:**
- Emotion: `◉³ ↔ ⚠²` (excitement alternating with anxiety)
- Workout: `{A ↔ B}` (alternating sets)

**Design Principle:** Double arrow suggests repeated switching

---

### 4. **Duration: `[time]`**
**Meaning:** "Lasts for" or "duration of"
**Examples:**
- Emotion: `[2h]` (lasted 2 hours)
- Workout: `|90s|` (rest for 90 seconds)
- Cooking: `3m` (cook for 3 minutes)

**Design Principle:** Brackets or specific time units make duration explicit

---

### 5. **Until Condition: `→cue`**
**Meaning:** "Continue until" or "process until"
**Examples:**
- Cooking: `→golden` (cook until golden)
- Workout: `→failure ^` (continue to failure)

**Design Principle:** Arrow to endpoint rather than fixed duration

---

## Intensity/Magnitude Patterns

### 6. **Scalar Intensity: Subscript/Superscript Numbers**
**Meaning:** Scale or magnitude
**Examples:**
- Emotion: `◉⁴` (intensity 4 on 1-5 scale)
- Workout: `~8` (RPE 8 on 1-10 scale)
- Cooking: `🔥⁹` (heat level 9 on 1-10)

**Design Principle:** Numbers as modifiers for continuous quantities

---

### 7. **Progressive States: ◐ ◓ ◑ ◕**
**Meaning:** Stages of transformation
**Examples:**
- Cooking: `◐ raw → ◓ softened → ◑ tender → ◕ mushy`

**Design Principle:** Visual progression (filling circle) suggests state evolution

---

### 8. **Extremes: `^` (maximum) or `⌄` (minimum)**
**Meaning:** To the limit
**Examples:**
- Workout: `^` (to failure)
- Cooking: `🔥^` (maximum heat)
- Decision: `MAX(value)` or `MIN(cost)`

**Design Principle:** Caret/triangle points to extreme

---

## Composition Patterns

### 9. **Multiplication/Repetition: `×`**
**Meaning:** Repeated elements
**Examples:**
- Workout: `135×5×3` (135 lbs, 5 reps, 3 sets)
- Math: `3×4` (three times four)

**Design Principle:** × universally means repetition or scaling

---

### 10. **Addition/Combination: `+`**
**Meaning:** Combined or together
**Examples:**
- Workout superset: `{BP + RW}` (bench press + rows)
- Cooking: `+tomatoes` (add tomatoes)
- Decision criteria: `$ + ❤ + 🎯` (money + happiness + goals)

**Design Principle:** + means additive combination

---

### 11. **Grouping: `{}`, `[]`, `()`**
**Meaning:** Elements that belong together
**Pattern:**
- `{}` often for sets/groups of items
- `[]` often for modifiers/context/optional
- `()` often for parameters/sub-expressions

**Examples:**
- Workout: `{BP + RW}` (superset group)
- Emotion: `{thoughts}` (cognitive layer)
- Cooking: `[pause]` (form cue)
- Workout tempo: `(3-1-1-0)` (four parameters)
- Decision: `◇[context]` (decision with context)

**Design Principle:** Different brackets for different containment semantics

---

### 12. **Cascade/Dropset: `>>`**
**Meaning:** Immediate descent/reduction
**Examples:**
- Workout: `185×6 >> 155×8 >> 135×10` (dropset)
- Process: Step A >> Step B >> Step C (immediate progression)

**Design Principle:** Double arrow suggests rapid succession

---

## Uncertainty/Confidence Patterns

### 13. **Unknown: `?`**
**Meaning:** Uncertain or unknown value
**Examples:**
- Decision: `market_conditions?` (unknown factor)
- Emotion: `{?}` (confused thoughts)

**Design Principle:** Universal symbol for questions/uncertainty

---

### 14. **Approximation: `~`**
**Meaning:** "About" or "approximately"
**Examples:**
- Cooking: `~5m` (about 5 minutes)
- Workout: `~8` (RPE roughly 8)

**Design Principle:** Tilde suggests wiggle/imprecision

---

### 15. **Confidence Levels: Filled/Empty Circles**
**Meaning:** Degree of certainty
**Examples:**
- Decision: `○₀` → `◔₂₅` → `◑₅₀` → `◕₇₅` → `●₁₀₀`

**Design Principle:** Visual filling correlates with confidence

---

## Layer/Level Patterns

### 16. **Hidden/Visible: `(inner | outer)`**
**Meaning:** Different layers or perspectives
**Examples:**
- Emotion: `(●⁴ | ◐²)` (deep sadness hidden, showing contentment)

**Design Principle:** Pipe separates contrasting layers

---

### 17. **Trigger/Cause: `← trigger`**
**Meaning:** Caused by or triggered by
**Examples:**
- Emotion: `← {event}` (triggered by event)
- Cooking: `←fond` (derived from fond)

**Design Principle:** Arrow pointing back shows origin

---

### 18. **Result/Effect: `→ result`**
**Meaning:** Leads to or results in
**Examples:**
- Emotion: `⚔³ → [breathing] → ≈³` (anger → breathing → calm)
- Decision: `→ outcome` (leads to outcome)

**Design Principle:** Arrow pointing forward shows consequence

---

## Negation/Absence Patterns

### 19. **Negation: `¬` or `⚠`**
**Meaning:** "Not" or warning against
**Examples:**
- Cooking: `¬▓` (specifically NOT browned)
- Cooking: `⚠¬▒` (warning: don't let char)

**Design Principle:** Mathematical negation symbol or warning

---

### 20. **Suppression/Blocking: `⊗`**
**Meaning:** Blocked or suppressed
**Examples:**
- Emotion: `⚔⁴ ⊗ → ○³` (anger suppressed → numbness)

**Design Principle:** Circle with X shows blocking

---

## Comparison/Options Patterns

### 21. **Options: `A | B | C`**
**Meaning:** Mutually exclusive choices
**Examples:**
- Decision: `option_A | option_B | option_C`

**Design Principle:** Pipe separates alternatives

---

### 22. **Range: `X-Y` or `X..Y`**
**Meaning:** Continuous range
**Examples:**
- Cooking: `🍳⁶⁻⁸` (heat level 6 to 8)
- Decision: `$1200..$1500` (price range)

**Design Principle:** Dash or dots show span

---

## Context/Metadata Patterns

### 23. **Location/Context: `@`**
**Meaning:** At or in context of
**Examples:**
- Emotion: `@chest` (felt in chest)
- Emotion: `@friend` (with friend)
- Programming: `@annotation` (metadata)

**Design Principle:** @ means "at" in digital contexts

---

### 24. **Constraints: `⊗{conditions}`**
**Meaning:** Must satisfy
**Examples:**
- Decision: `⊗{budget < $1000}` (constraint-based)

**Design Principle:** Crossed circle with conditions

---

### 25. **Emphasis/Intensity: `!`**
**Meaning:** Emphasis or brief/intense
**Examples:**
- Emotion: `[!]` (brief flash, < 30s)

**Design Principle:** Universal emphasis symbol

---

## When to Use Which Pattern

### For Time & Process:
- **Sequence:** Use `→`
- **Duration:** Use `[time]` or `|time|`
- **Parallel:** Use `∥` or `&`
- **Oscillation:** Use `↔`
- **Until condition:** Use `→cue`

### For Intensity:
- **Scalar:** Use subscript/superscript numbers
- **States:** Use progressive symbols (◐◓◑◕)
- **Extremes:** Use `^` or `⌄`

### For Structure:
- **Repetition:** Use `×`
- **Combination:** Use `+`
- **Grouping:** Use `{}`, `[]`, or `()`

### For Uncertainty:
- **Unknown:** Use `?`
- **Approximate:** Use `~`
- **Confidence:** Use filled circles (○◔◑◕●)

### For Causality:
- **Trigger:** Use `←`
- **Result:** Use `→`
- **Layers:** Use `(A | B)`

---

## Pattern Composition Hierarchy

```
Level 1: Primitives (base symbols)
    ↓
Level 2: Modified Primitives (primitive + intensity/context)
    ↓
Level 3: Simple Compositions (2-3 primitives combined)
    ↓
Level 4: Complex Compositions (nested, layered structures)
    ↓
Level 5: Domain Patterns (recurring complex structures)
```

**Example progression (workout):**
- L1: `BP` (bench press)
- L2: `BP 135` (bench press, 135 lbs)
- L3: `BP 135×5×3` (bench press, 135 lbs, 5 reps, 3 sets)
- L4: `BP 135×5×3 (3-0-1-0) |90s| ~7` (full specification)
- L5: `{BP + RW}` (superset pattern)

---

## Universal Design Principles

Based on these patterns, **successful notation systems:**

1. **Borrow from mathematics:** ×, +, →, ∥, etc. have universal meaning
2. **Use visual correspondence:** Shape suggests meaning
3. **Layer incrementally:** Start simple, add detail progressively
4. **Distinguish levels:** Different brackets for different semantic layers
5. **Make frequent patterns short:** Economy for common cases
6. **Keep symbols distinct:** Avoid confusion at a glance
7. **Allow defaults:** Omit standard cases
8. **Compose freely:** Any valid combination should be unambiguous

---

## When Designing New Notation: Pattern Checklist

Before inventing new symbols, check if these patterns apply:
- [ ] Is this a sequence? → Use `→`
- [ ] Is this repetition? → Use `×`
- [ ] Is this a combination? → Use `+` or `{}`
- [ ] Is this intensity/scale? → Use subscript numbers
- [ ] Is this duration? → Use `[time]`
- [ ] Is this uncertainty? → Use `?` or `~`
- [ ] Is this a trigger/cause? → Use `←`
- [ ] Is this a result? → Use `→`
- [ ] Is this context? → Use `@` or `[context]`
- [ ] Is this a range? → Use `-` or `..`

**If none apply → Then invent new notation.**
**If some apply → Use the established pattern.**

---

## Cross-Domain Pattern Recognition Exercise

**Try this:**
1. Pick a pattern from above (e.g., `→` for sequence)
2. Find it in all 4 example notations (workout, emotion, cooking, decision)
3. Notice how the SAME pattern adapts to different domains
4. Understand the underlying semantic (sequence) remains constant

**This is how you develop notation design intuition.**

---

*"Good artists borrow, great artists steal."* — Also true for notation designers. Use these patterns shamelessly.
