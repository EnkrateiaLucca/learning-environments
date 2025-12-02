# Emotion Notation System (ENS)

*A symbolic language for precisely encoding emotional states and transitions*

## Problem This Notation Solves

Emotional descriptions are vague and culture-dependent:
- "I feel anxious" - What kind? About what? How intense?
- "Feeling mixed emotions" - Which ones? In what relationship?
- "My mood shifted" - From what to what? Why? How quickly?

**ENS makes emotional experiences analyzable and trackable.**

---

## Core Primitives

### Base Emotion Symbols (Modified Circumplex Model)
```
Core emotions positioned by valence (+ positive, - negative) and arousal (↑ high, ↓ low):

+↑ (Positive High-Arousal)
  ◉ = Joy/Excitement
  ⚡ = Surprise/Wonder
  ★ = Pride/Triumph

+↓ (Positive Low-Arousal)
  ≈ = Calm/Peace
  ◐ = Contentment
  ☁ = Relaxation

-↑ (Negative High-Arousal)
  ⚠ = Anxiety/Worry
  ⚔ = Anger/Frustration
  ✕ = Panic/Fear

-↓ (Negative Low-Arousal)
  ● = Sadness/Grief
  ○ = Emptiness/Numbness
  ▽ = Disappointment
```

### Intensity Modifiers (1-5 scale)
- `◉¹` = Slight joy
- `◉³` = Moderate joy
- `◉⁵` = Intense joy

### Duration Notation
- `[5m]` = Lasted 5 minutes
- `[2h]` = Lasted 2 hours
- `[~]` = Ongoing/persistent
- `[!]` = Brief flash (< 30 seconds)

### Cognitive Layer (Thoughts)
- `{thought content}` = Associated cognition
- `{?}` = Uncertainty/confusion
- `{→}` = Forward-looking thought
- `{←}` = Past-focused thought

### Somatic Markers (Body Sensations)
- `@head` = Felt in head
- `@chest` = Felt in chest
- `@stomach` = Felt in stomach/gut
- `@throat` = Felt in throat
- `@whole` = Full-body sensation

---

## Combination Rules

### Basic Emotion State
```
◉³ [10m] @chest
```
**Reads**: Moderate joy, lasted 10 minutes, felt in chest

### Emotion with Cognition
```
⚠⁴ [30m] {presentation tomorrow} @stomach
```
**Reads**: High anxiety, 30 minutes, thinking about presentation, felt in stomach

### Mixed Emotions (Simultaneous)
Use `&` for simultaneous emotions:
```
◉² & ●³ [~] {graduation}
```
**Reads**: Slight joy AND moderate sadness simultaneously (bittersweet), ongoing, about graduation

### Emotional Transitions
Use `→` for sequences:
```
⚔⁴ [15m] → ●² [1h] → ≈³ [~]
```
**Reads**: Intense anger (15 min) → moderate sadness (1 hour) → moderate calm (ongoing)

### Oscillating Emotions
Use `↔` for back-and-forth:
```
◉³ ↔ ⚠² [2h] {waiting for news}
```
**Reads**: Moderate excitement alternating with slight anxiety for 2 hours while waiting for news

### Underlying/Surface Emotions
Use `(base | surface)` for what's beneath vs. what's shown:
```
(●⁴ | ◐²) [meeting]
```
**Reads**: Deep sadness underneath, showing contentment on surface, during meeting

---

## Contextual Notation

### Triggers: `← trigger`
```
⚠⁴ [30m] @chest ← {email from boss}
```
**Reads**: High anxiety, 30 min, felt in chest, triggered by email from boss

### Responses: `→ response`
```
⚔³ [5m] → [deep breathing] → ≈³
```
**Reads**: Moderate anger (5 min), responded with deep breathing, resulted in calm

### Social Context: `@ person/situation`
```
◉⁴ @ friend [2h]
```
**Reads**: Intense joy when with friend for 2 hours

---

## Advanced Patterns

### Emotional Spirals (Amplifying Loops)
```
⚠² → {worry about worrying} → ⚠³ → {why can't I stop?} → ⚠⁴
```
**Reads**: Anxiety spiral - worry leads to meta-worry, amplifying intensity

### Emotional Suppression
Use `⊗` to show suppression:
```
⚔⁴ ⊗ → ○³ [~]
```
**Reads**: Intense anger suppressed, resulting in persistent numbness

### Complex State (Multiple Layers)
```
(●³ | ◐²) & ⚠² [work] @chest @stomach
← {project failure} {what will they think?}
```
**Reads**:
- Moderate sadness beneath, mild contentment shown
- With slight anxiety
- At work, felt in chest and stomach
- Triggered by project failure
- Thinking "what will they think?"

### Mood Baseline Shifts
Use `___` for baseline mood:
```
Day baseline: ___≈²___

09:00: ⚠³ [1h] ← {deadline}
11:00: ≈² [return to baseline]
14:00: ◉³ [30m] ← {positive feedback}
16:00: ≈² [return to baseline]
```

---

## Complete Daily Examples

### Example 1: Anxiety Pattern
```
=== EMOTION LOG: 2025-12-02 ===

07:00: ≈³ [waking]

08:30: ⚠² [!] @stomach ← {remembered presentation}

09:00-12:00: ⚠³ ↔ ◉² [3h] @chest @head
  → {oscillating between worry and excitement}
  → [preparation work] → ⚠²

14:00: ⚔² [5m] ← {tech issues during presentation}
  → [problem solving] → ◉¹

14:30: ◉⁴ & ★³ [2h] ← {presentation went well}
  @ colleagues @whole

Evening: ≈⁴ [~] {relief}
```

### Example 2: Grief Process
```
=== EMOTION LOG: Processing Loss ===

Morning: (●⁴ | ○³) [~] @chest @throat
  {waves of sadness beneath numbness}

Afternoon:
  ●⁵ [15m] [!] @whole ← {saw photo}
  → [crying] → ●³ [1h]
  → ≈² [brief]

Evening: ●² & ◉¹ [~] {memories}
  {sadness and gratitude coexisting}
```

---

## Notation Patterns (What Makes This Work)

### 1. Spatial Metaphor
Emotions aren't just labeled—they're positioned in valence-arousal space:
- `+↑` quadrant = energized positive
- `-↓` quadrant = low, negative
- This makes relationships between emotions visible

### 2. Layered Architecture
ENS captures multiple dimensions simultaneously:
- **Core emotion**: ⚠³
- **Duration**: [30m]
- **Cognition**: {presentation}
- **Somatic**: @stomach
- **Trigger**: ← {event}

Each layer is optional but compositional.

### 3. Temporal Dynamics
Unlike simple "mood tracking," ENS captures:
- Transitions: `→`
- Oscillations: `↔`
- Spirals: `→ → →` with amplification
- Returns to baseline: `___`

**Emotion is a process, not a state.**

### 4. Hidden vs. Visible
`(inner | outer)` notation captures social-emotional complexity:
- What you feel vs. what you show
- Unconscious vs. conscious layers
- This makes emotional labor visible

---

## Practice Exercises

### Reading Practice
Decode these into plain language:

1. `◉⁴ & ⚠² [2h] @chest {?}`
2. `⚔³ [5m] → [counted to 10] → ≈³ [~]`
3. `(●⁴ | ◉²) [family dinner] @throat`
4. `⚠² → {worry about worrying} → ⚠⁴ [spiral]`

### Writing Practice
Encode these into ENS:

1. "Felt moderate anxiety for about an hour this morning, thinking about an upcoming deadline, felt it mostly in my stomach"
2. "Experienced intense joy when seeing my friend, lasted about 3 hours, felt throughout my whole body"
3. "Brief flash of anger (about 30 seconds) after someone interrupted me, then returned to calm state"
4. "Feeling both excited and anxious about the interview tomorrow, oscillating between the two all afternoon"

### Design Challenge
**Extend ENS to encode:**
1. Seasonal/cyclical mood patterns (e.g., winter depression, menstrual cycle moods)
2. Contagious emotions (catching someone else's mood)
3. Emotional "hangovers" (residual feelings from previous intense emotions)
4. Anticipatory emotions vs. experienced emotions

---

## What You Learn From This Notation

1. **Abstract Domain Primitives**: Unlike workouts (concrete), emotions require spatial models (valence-arousal)
2. **Temporal Complexity**: Emotions exist in time—transitions matter as much as states
3. **Multi-Layer Systems**: Cognition, soma, trigger, response all interact
4. **Hidden Structure**: `(inner|outer)` reveals that notation can encode meta-levels
5. **Pattern Recognition**: Once encoded, emotional spirals, oscillations, and baselines become visible

### Key Insight
**Before ENS, emotions feel chaotic. After ENS, you see patterns:**
- "I always spiral from worry to meta-worry"
- "Anger suppression leads to numbness for me"
- "My baseline is calm, anxiety is always triggered by X"

**Notation transforms subjective experience into analyzable data.**

---

**Next**: Study `cooking-technique-notation.md` to see how procedural knowledge (not just states) can be encoded.
