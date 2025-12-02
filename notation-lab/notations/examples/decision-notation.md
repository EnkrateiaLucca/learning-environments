# Decision Notation System (DNS)

*A symbolic language for encoding decision-making processes and reasoning structures*

## Problem This Notation Solves

Decision descriptions are opaque:
- "I decided to take the job" - What factors? What trade-offs? What was the actual process?
- "Made a gut call" - Was it really intuition, or pattern-matching? Based on what?
- "Analyzed the options" - What framework? What did you optimize for?

**DNS makes decision processes explicit, reviewable, and improvable.**

---

## Core Primitives

### Decision Points
```
◇ = Binary decision (yes/no, A or B)
◆ = Multi-option choice (A or B or C or...)
⊕ = Optimization decision (maximize/minimize something)
⊗ = Constraint-based decision (satisfy requirements)
```

### Information States
```
✓ = Known fact
? = Unknown/uncertain
~ = Approximate/estimated
※ = Assumption
⚡ = New information (changes decision)
```

### Values/Criteria (What you optimize for)
```
$ = Financial value
⌚ = Time value
❤ = Emotional/relationship value
🎯 = Goal alignment
⚖ = Fairness/ethics
🔒 = Risk/safety
📈 = Growth/learning
✨ = Quality/excellence
```

### Reasoning Patterns
```
→ = Deductive reasoning (if A then B)
⇒ = Inductive reasoning (pattern suggests)
≋ = Analogical reasoning (like X, therefore)
⟳ = Iterative refinement
⚠ = Red flag/warning sign
✱ = Key insight/realization
```

### Confidence Levels (0-100%)
```
○₀ = 0% confidence (pure guess)
◔₂₅ = 25% confidence (low)
◑₅₀ = 50% confidence (uncertain)
◕₇₅ = 75% confidence (fairly sure)
●₁₀₀ = 100% confidence (certain)
```

---

## Combination Rules

### Basic Decision
```
◇ [job_offer] {$✓ ❤? 📈✓} → ◕₈₀ YES
```
**Reads**: Binary decision about job offer, considering salary (known), relationships (uncertain), growth (known), 80% confident, decided yes

### Multi-Criteria Decision
```
◆ [apartment] optimize($ + location + space)
  A: $1200, ⌚₃₀m, 650sqft → score: 7/10
  B: $1500, ⌚₁₀m, 500sqft → score: 8/10
  C: $1000, ⌚₄₅m, 700sqft → score: 7.5/10
  → ◕₇₅ B
```
**Reads**: Multi-option decision about apartment, optimizing price, commute time, and space. B scored highest (8/10), chose B with 75% confidence.

### Decision with Uncertainty
```
◇ [launch_now_vs_wait]
  ✓ product is 80% ready
  ? market conditions
  ※ competitors won't launch soon ⚠
  → ◔₃₀ WAIT → gather_info(market) → ⟳
```
**Reads**: Binary decision, product readiness known (80%), market unknown, assuming competitors won't launch (warning: risky assumption), low confidence (30%), decided to wait and gather market info, then reassess

---

## Decision Frameworks (Patterns)

### 1. **Expected Value**
```
EV = Σ(outcome_value × probability)
```

Example:
```
◇ [invest_in_startup]
  scenario A: ◑₅₀ lose $10k → -$5k
  scenario B: ◔₃₀ break even → $0
  scenario C: ◔₂₀ return $50k → +$10k
  EV = -5k + 0 + 10k = +$5k
  BUT ⚠ risk_tolerance? $ allocated_portfolio?
  → ◑₆₀ YES (if risk-tolerant)
```

### 2. **Regret Minimization**
```
MIN(future_regret)
```

Example:
```
◇ [quit_job_for_startup]
  path A (stay): ◕₇₅ {safe, regret: "what if?"} → ❤⚖ regret_score: 7/10
  path B (quit): ◑₅₀ {risky, regret if fail: "tried and failed"} → regret_score: 3/10
  → Bezos_framework: which regret can I live with?
  → ◕₈₀ QUIT (minimize regret)
```

### 3. **Satisficing** (Good Enough)
```
⊗ [meet_constraints] → first_acceptable
```

Example:
```
◆ [hire_candidate]
  constraints:
    - technical_skills ≥ 7/10 ✓
    - culture_fit ≥ 8/10 ✓
    - available_start ≤ 1month ✓
  candidate A: meets all → ●₁₀₀ HIRE
  (don't keep searching for "perfect")
```

### 4. **Reversibility Test**
```
IF reversible_easily THEN ◔₃₀ sufficient
IF irreversible THEN ◕₉₀ required
```

Example:
```
◇ [change_hairstyle] → reversible (grows back) → ◔₄₀ YES, low_stakes
◇ [buy_house] → irreversible (years commitment) → ◕₉₅ required
```

### 5. **Opportunity Cost**
```
real_cost = $ + opportunity_cost(next_best_alternative)
```

Example:
```
◇ [accept_consulting_gig]
  direct: $5k, ⌚₂₀h
  opportunity_cost: could_do own_project (※ $3k value, 📈 high)
  → real_benefit = $5k - $3k - 📈penalty = marginal
  → ◑₆₀ DECLINE
```

### 6. **Pre-Mortem**
```
ASSUME(failure) → backtrace(causes) → mitigate
```

Example:
```
◇ [launch_product]
  ※ FAILED (future perfect)
  → backtrace:
    ⚠ didn't validate market
    ⚠ underestimated competition
    ⚠ ran out of runway
  → mitigate_now: market_research, competitor_analysis, extend_runway
  → ◕₇₅ LAUNCH (with mitigations)
```

### 7. **Eisenhower Matrix**
```
⊕ [prioritize_tasks]
  urgent & important → DO NOW
  important & ¬urgent → SCHEDULE
  urgent & ¬important → DELEGATE
  ¬urgent & ¬important → ELIMINATE
```

---

## Complex Decision Examples

### Example 1: Career Change Decision
```
=== CAREER CHANGE ANALYSIS ===

◇ [switch_to_tech_from_finance]

VALUES (weighted):
  $ (0.3): current $120k ✓, expected $80k ✓ → -$40k/year ⚠
  📈 (0.4): current_growth limited ✓, new_growth high ◕₈₀ → +3 points
  ❤ (0.2): current_satisfaction 4/10 ✓, new_expected 8/10 ◑₆₀ → +4 points
  ⌚ (0.1): work_hours similar ~ → neutral

WEIGHTED SCORE:
  $ penalty: -40k × 0.3 = -12k equivalent
  📈 gain: +3 × 0.4 = +1.2
  ❤ gain: +4 × 0.2 = +0.8

REASONING:
  → ✱ realization: optimizing $ alone (past strategy) led to ❤ decline
  → ≋ analogy: like_friend who switched, now thriving
  → ⚠ risk: financial_runway? ✓ 6_month_emergency_fund

REVERSIBILITY TEST:
  can_return_to_finance? ◕₇₅ YES (skills transferable)
  → Bezos_regret_test: regret NOT trying > regret trying and failing

DECISION:
  → ●₉₀ SWITCH

POST-DECISION COMMITMENTS:
  - Build runway to 12 months
  - Network in tech for 3 months before quitting
  - Set 18-month checkpoint: if not working, reassess
```

### Example 2: Real-Time Decision Under Pressure
```
=== INCIDENT RESPONSE ===

⚡ [production_down] {customers affected: 50k}

◆ [response_strategy]
  A: quick_fix (patches symptom, ⌚ 10m, ? stable)
  B: root_cause (fixes properly, ⌚ 2h, ●₁₀₀ stable)
  C: rollback (safe, ⌚ 5m, ●₉₅ stable, loses new features)

CONSTRAINTS:
  - ⌚ uptime critical
  - ✨ quality matters long-term
  - $ reputation_damage = f(downtime)

REASONING:
  → quick_fix: ⚠ might fail, creates technical_debt
  → root_cause: ⌚ too long, customers bleeding
  → rollback: ●₉₅ safe, buys time

DECISION TREE:
  ◇ → rollback NOW (◑₅₀ 5m)
    → THEN investigate root_cause
    → THEN proper fix
    → THEN gradual rollout

EXECUTION:
  T+0: ●₁₀₀ ROLLBACK
  T+5m: ✓ systems stable
  T+5m-2h: investigate + fix
  T+2h: test fix
  T+3h: gradual rollout (10% → 50% → 100%)
```

### Example 3: Multi-Person Decision
```
=== TEAM DECISION: PROJECT DIRECTION ===

◆ [feature_prioritization]

STAKEHOLDERS:
  PM: optimize(🎯 business_value)
  Eng: optimize(⌚ technical_debt_reduction)
  Design: optimize(✨ user_experience)
  CEO: optimize($ revenue)

OPTIONS:
  A: new_feature (🎯+++ $++ ✨+ ⌚--)
  B: refactor (🎯- $- ✨○ ⌚+++)
  C: UX_polish (🎯+ $+ ✨+++ ⌚○)

CONFLICTS:
  PM & CEO: → A or C
  Eng: → B
  Design: → C

RESOLUTION FRAMEWORK:
  ⊗ constraints:
    - technical_debt ≤ threshold ✓ (barely)
    - revenue_growth ≥ 15% ⚠ (at risk)

  → prioritize: $ & 🎯 (company stage: growth critical)
  → decision: ●₈₅ A (new feature)
  → compromise: allocate 20% eng_time to B (incremental debt reduction)

DISSENT CAPTURED:
  Eng: ⚠ "technical_debt compounding, will regret"
  → checkpoint: 3 months, if debt blocks velocity → ⟳ reprioritize
```

---

## Practice Exercises

### Reading Practice
Decode these decision processes:

1. `◇ [gym_today] {⌚? ❤+ 🎯+} → ◔₃₀ NO → ⚡{feeling_lazy} → ✱ commitment_not_motivation → ●₉₀ YES`

2. `◆ [lunch_choice] ⊗{vegetarian, <$15, <30m} → first_match → burrito_shop`

3. `⊕ [optimize_morning] → {⌚ × ❤} → wake_5am + meditate + exercise → ◕₈₀ implement`

### Writing Practice
Encode these into DNS:

1. "I need to decide whether to go to grad school. I'm considering the financial cost ($80k in loans), the opportunity cost (2 years not earning ~$60k/year), potential salary increase after (estimated $20k more per year), and personal growth (high value for me). I'm about 70% confident I should go."

2. "The project is behind schedule. I can either: work overtime this week to catch up (will work, but I'm exhausted), cut features (risky for stakeholders), or push the deadline (requires negotiation). After thinking about reversibility, I should try negotiating the deadline first since it's low-cost to ask."

3. "Hiring decision: Candidate A has strong technical skills (9/10) but poor culture fit (5/10). Candidate B has good technical skills (7/10) and excellent culture fit (9/10). For this role, culture fit is weighted 60% and technical is 40% because the team needs cohesion right now. I'm choosing B."

### Design Challenge
**Extend DNS to encode:**
1. Group decision-making processes (voting, consensus, veto power)
2. Sequential decisions (decision trees where each choice leads to new decision points)
3. Information gathering strategies (when to stop researching and decide)
4. Post-decision review and learning (what I'd do differently)

---

## What You Learn From This Notation

1. **Decision Primitives**: Decisions decompose into criteria, values, constraints, confidence, reasoning patterns
2. **Hidden Structure**: Most "gut decisions" actually have structure—DNS reveals it
3. **Explicit Trade-offs**: Writing `$+ ❤-` forces you to acknowledge costs
4. **Confidence Calibration**: Marking ◔₃₀ vs ◕₈₀ makes you track accuracy over time
5. **Repeatable Frameworks**: Once encoded, good decision patterns become reusable

### Key Insight: Decision Debt

Like technical debt, **decision debt** compounds:
- Quick, opaque decisions → can't review or improve
- Encoded decisions → reviewable, learnable, refinable

**DNS transforms decision-making from intuition into systematic skill.**

---

## Real-World Application

### 1. **Decision Journal**
Keep a log of major decisions in DNS:
```
2025-12-02: ◇ [job_offer] {...} → YES
2026-03-02: REVIEW: ◕₈₀ was right, but ⚠ underestimated commute impact
2026-03-02: ✱ learning: add ⌚commute as higher weight in future
```

### 2. **Team Decision Documentation**
Instead of "we decided to do X":
```
=== DECISION RECORD ===
◆ [architecture_choice]
context: {scaling to 1M users}
options: {...}
framework: {...}
decision: microservices ●₉₀
dissent: {...}
checkpoint: 6 months → review
```

### 3. **Pre-Decision Analysis**
Before big decisions, write out in DNS:
- Forces explicit criteria
- Reveals hidden assumptions (※)
- Identifies uncertainty (?)
- Checks reversibility
- Documents reasoning for future review

### 4. **Decision Autopsy**
When decisions go wrong:
```
◇ [X] → ◕₈₀ YES
FAILED because:
  - ※ assumption violated: {...}
  - ? uncertainty resolved wrong: {...}
  - ⚠ ignored red flag: {...}
✱ learning: {...}
```

**DNS makes you better at decisions by making decision-making visible.**

---

**Congratulations!** You've now studied 4 complete notation systems across wildly different domains:
- Physical training (workout)
- Internal states (emotion)
- Physical processes (cooking)
- Cognitive processes (decision)

**Notice the patterns:**
- Every domain has primitives (base symbols)
- Primitives compose via rules
- Time and transformation matter
- Notation reveals hidden structure
- Good notation makes learning systematic

**Next step**: Use `/notation-lab:create <domain>` to design your own notation system!
