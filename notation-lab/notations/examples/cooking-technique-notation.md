# Cooking Technique Notation (CTN)

*A symbolic language for encoding cooking methods, not recipes*

## Problem This Notation Solves

Recipes list ingredients and steps, but don't encode *technique*:
- "Sauté the onions" - What heat? How long? What color? What pan movement?
- "Cook until done" - Useless without technique knowledge
- "Season to taste" - What's the seasoning strategy?

**CTN encodes the actual cooking method so techniques become transferable.**

---

## Core Primitives

### Heat Application Methods
```
🔥 = Direct heat (grilling, broiling)
🌊 = Wet heat (boiling, steaming, braising)
🍳 = Dry pan heat (sautéing, pan-frying, searing)
🔲 = Oven heat (baking, roasting)
☢ = Microwave
❄ = Cold (no heat, refrigeration, freezing)
```

### Heat Levels (1-10 scale)
- `🔥²` = Low heat
- `🔥⁵` = Medium heat
- `🔥⁹` = High heat
- `🔥^` = Maximum heat

### Time Notation
- `3m` = 3 minutes
- `20s` = 20 seconds
- `1h` = 1 hour
- `~5m` = Approximately 5 minutes
- `→golden` = Until visual cue reached

### Transformations: `input → [process] → output`
```
onion → [🍳⁵ 5m] → translucent
```
**Reads**: Onion becomes translucent via medium pan heat for 5 minutes

### Texture States
```
◐ = Raw/fresh
◓ = Partially cooked/softened
◑ = Fully cooked/tender
◕ = Overcooked/mushy
▓ = Caramelized/browned
▒ = Charred/blackened
░ = Crispy/crunchy
```

### Motion Symbols
```
↻ = Stir/mix continuously
⟲ = Toss/flip
○ = Don't disturb (let it sit)
⤴ = Fold gently
◐◑ = Turn/flip once
≋ = Shake/agitate
```

---

## Combination Rules

### Basic Technique
```
🍳⁹ [○ 2m] → sear → ◐◑ → [○ 2m]
```
**Reads**: High pan heat, don't disturb for 2 minutes (sear), flip once, don't disturb for 2 minutes

### Layered Process
```
garlic → [🍳³ 30s ↻] → fragrant → +tomatoes → [🍳⁵ 5m ⟲]
```
**Reads**: Garlic in medium-low pan heat, stir continuously for 30 seconds until fragrant, then add tomatoes, medium heat, toss for 5 minutes

### Temperature Progression
```
🍳⁹ → sear → 🔲⁴⁰⁰°F → finish
```
**Reads**: Sear in hot pan, then finish in 400°F oven

### Texture Transformation
```
vegetable [◐ → ◓ → ◑ → ▓]
```
**Reads**: Vegetable goes from raw → softened → tender → caramelized

---

## Technique Patterns

### 1. **The Classic Sauté**
```
SAUTÉ = 🍳⁶⁻⁸ + ↻ + thin cuts + oil coating
```

Example:
```
onion (thin slice) → [🍳⁷ 2T oil ↻ 5m] → ◓ translucent
```

### 2. **The Perfect Sear**
```
SEAR = 🍳⁹⁻¹⁰ + ○ + dry surface + fat layer
```

Example:
```
steak (dry, room temp) → [🍳⁹ 2T oil ○ 3m] → ▓ crust → ◐◑ → [○ 2m]
```

### 3. **Sweating (Not Browning)**
```
SWEAT = 🍳²⁻³ + ↻ + covered + salt
```

Example:
```
onion + pinch salt → [🍳² ↻ 8m 🗘] → ◓ translucent ¬▓
```
(🗘 = covered, ¬▓ = specifically NOT browned)

### 4. **Deglazing**
```
DEGLAZE = fond + liquid + heat + ↻scrape
```

Example:
```
[🍳⁹ meat] → ▓fond → +wine → [🍳⁸ ↻scrape 2m] → sauce base
```

### 5. **Reducing**
```
REDUCE = 🍳⁶⁻⁸ + ⟲occasional + evaporation → ⅓ volume
```

Example:
```
sauce → [🍳⁷ ⟲ 15m] → ⅔ volume → thickened, concentrated
```

### 6. **Blooming Spices**
```
BLOOM = 🍳⁴⁻⁵ + ↻ + dry spices + oil + →fragrant (30-60s)
```

Example:
```
cumin+coriander → [🍳⁴ 2T oil ↻ 45s] → fragrant, toasted ⚠¬▒
```
(⚠ = warning, ¬▒ = don't let char)

### 7. **Maillard Reaction** (Browning)
```
MAILLARD = 🍳⁸⁺ + ○initially + dry surface + time
conditions: protein + sugar, >285°F
```

Example:
```
mushroom (dry) → [🍳⁸ ○ 3m] → ◑ release water → [🍳⁹ ○ 5m] → ▓ browned
```

### 8. **Emulsification**
```
EMULSIFY = fat + water + agitation + emulsifier
```

Example:
```
egg yolk → [+ oil 1T at a time ↻↻fast] → emulsion (mayo)
OR
pan fond → [+ butter off heat ⟲⟲] → emulsion (pan sauce)
```

---

## Complete Technique Examples

### Example 1: Classic French Omelet
```
=== FRENCH OMELET ===

eggs → [↻⤴ bowl 30s] → homogeneous, no streaks

🍳⁵ [butter] → foaming → +eggs → [↻↻↻ fast continuous 30s]

[⟲ agitate pan] → [⤴ fold thirds] → ░◑ (crispy outside, creamy inside)
```

### Example 2: Caramelized Onions (Proper Technique)
```
=== CARAMELIZED ONIONS ===

onion (thin slice) → [🍳⁴ 2T oil + pinch salt ↻ 10m] → ◓ softened

→ [🍳³ ⟲ every 5m, 40-60m total] → ◑→▓ golden→deep brown

⚠ If sticking: +2T water, scrape, continue

Result: ▓ sweet, jammy, concentrated (⅕ original volume)
```

### Example 3: Stir-Fry Technique
```
=== STIR-FRY MASTERY ===

Prep: all ingredients cut, sauces mixed, ◐ ready

wok → [🍳^empty 2m] → smoking hot

+1T oil [≋ 10s] → shimmering → +protein → [🍳^ ○ 90s] → ▓ sear

→ remove protein

+aromatics → [🍳⁹ ↻ 30s] → fragrant

+vegetables (hard→soft order) → [🍳⁹ ⟲⟲ 3m] → ◓ tender-crisp

+protein back + sauce → [↻↻ 1m] → ▓ glazed, emulsified
```

---

## Advanced Notation

### Conditional Branching
```
IF visual_cue THEN action ELSE alternative
```

Example:
```
garlic → [🍳⁴ ↻ →fragrant ⚠ NOT →▓]
IF →▓ THEN ⚠overcooked/bitter → discard, restart
```

### Parallel Processes
```
{Process A} ∥ {Process B}
```

Example:
```
{🍳⁹ steak [○ 3m]} ∥ {sauce → [🍳⁵ ↻ reduce]}
```
**Reads**: Sear steak and reduce sauce simultaneously

### Timing Precision vs. Sensory Cues
```
⏱ = clock time (precision matters)
👁 = visual cue (watch, not time)
👃 = aromatic cue
🖐 = touch/texture cue
```

Example:
```
bread → [🔲⁴⁵⁰°F ⏱ 35m] vs. [🔲⁴⁵⁰°F 👁 golden & 🖐 sounds hollow]
```
**Second is more reliable**

---

## Practice Exercises

### Reading Practice
Decode these techniques:

1. `🍳⁹ [butter → foaming] → +fish → [○ 3m] → ▓ crust → ◐◑ → [○ 2m]`

2. `garlic → [🍳³ ↻ 30s → fragrant] → +tomatoes → [🍳⁵ ⟲ 10m → ▓ jammy]`

3. `🌊⁹ [salted water] → +pasta → [↻ occasional ⏱ -2m from package] → ◑ al dente`

4. `{🍳⁹ bacon → ▓ crispy} → remove → same pan → +onions [🍳⁴ ↻ 8m] in fat`

### Writing Practice
Encode these techniques into CTN:

1. "Sear scallops: Pat dry, heat pan until very hot (9/10), add oil, place scallops, don't move for 2 minutes until golden crust forms, flip once, cook 1 minute more"

2. "Make roux: Melt butter over medium heat (5/10), add equal amount flour, stir constantly for 3-5 minutes until desired color (blonde, brown, or dark)"

3. "Blanch vegetables: Boil heavily salted water, add vegetables, cook 2-3 minutes until bright green and tender-crisp, immediately shock in ice water to stop cooking"

4. "Build pan sauce: After searing meat, remove excess fat but leave fond, add wine to deglaze while scraping bottom, reduce by half, add stock, reduce to sauce consistency, finish with cold butter off heat while swirling"

### Design Challenge
**Extend CTN to encode:**
1. Knife techniques (julienne, brunoise, chiffonade with motion and precision)
2. Tasting/seasoning decisions (when and how much)
3. Mise en place organization (what to prep in what order)
4. Temperature carry-over (residual cooking after heat removal)

---

## What You Learn From This Notation

1. **Process Primitives**: Cooking decomposes into heat method, level, time, motion, and transformation
2. **Sensory vs. Clock Time**: Great cooking relies on visual/aromatic/tactile cues, not just timers
3. **State Transitions**: Ingredients move through states (raw → softened → cooked → caramelized → burnt)
4. **Technique Patterns**: "Sauté" is actually a precise pattern: heat level + motion + cut size + fat
5. **Conditional Logic**: Cooking has IF/THEN branches based on sensory cues

### Key Insight
**Recipes are instances; techniques are patterns.**

Before CTN:
- "I can make this specific chicken dish"

After CTN:
- "I understand the searing pattern"
- "I can apply MAILLARD to any protein"
- "I recognize DEGLAZE→REDUCE→EMULSIFY in any pan sauce"

**CTN makes implicit culinary knowledge explicit and transferable.**

---

## Real-World Application

With CTN mastery, you can:
- **Decode any recipe** into underlying techniques
- **Improvise dishes** by combining technique patterns
- **Diagnose failures** (was heat too low? didn't let sear undisturbed?)
- **Transfer techniques** across cuisines (stir-fry motion ≈ sauté motion)
- **Teach cooking** by teaching patterns, not recipes

**Next**: Study `decision-notation.md` to see how cognitive processes (not physical actions) can be encoded.
