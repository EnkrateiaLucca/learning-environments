# Bounded Rationality Extensions to DNS

**Source:** [Bounded Rationality - Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/bounded-rationality/#ExpeUtilTheo)

---

## Core Insight

**Classical rationality assumes:** You have unlimited time, infinite computational power, and complete information to make optimal decisions.

**Bounded rationality recognizes:** Real decision-makers have cognitive limits, time constraints, and computation costs. **The cost of deciding is part of the decision.**

Herbert Simon won the Nobel Prize (1978) for proving that "satisficing" (good enough) often beats "optimizing" (perfect) when you account for real-world constraints.

---

## Key Concepts from Bounded Rationality

### 1. Computational Cost Is Real

**The Problem with Expected Utility Theory:**
Classical Expected Value (DNS framework #1) assumes you can compute `EV = Σ(outcome × probability)` for free. In reality:
- Gathering information costs time and money
- Weighing options consumes cognitive energy
- Complex analysis introduces new errors

**Example:**
Spending 10 hours to find an apartment that's 5% better than the one you found in 3 hours is **irrational** if your time is worth more than the improvement.

**DNS Implication:** Track computation costs, not just outcome values.

---

### 2. Satisficing Is Optimal (Not Lazy)

**Simon's Insight:** For sequential decisions where:
- Options arrive one at a time (can't see all upfront)
- Evaluating each option costs resources
- Information is incomplete

Setting an "acceptable threshold" and taking the first option that meets it **mathematically outperforms** exhaustive search.

**Real-world applications:**
- Job hunting (you can't interview at every company)
- Apartment searching (can't view every listing)
- Hiring (can't interview every candidate)

**DNS already includes this (framework #3)**, but bounded rationality shows it's not a fallback—it's often the optimal strategy.

---

### 3. Simple Heuristics Beat Complex Models (Small Data)

**Improper Linear Models Finding:**
When you have limited historical data, **equal-weight voting** often predicts better than sophisticated weighted optimization.

**Why:** Complex models overfit to noise when sample size is small.

**Example:**
First career change? You have NO calibration data for how to weight:
- $ (financial value)
- ❤ (happiness)
- 📈 (growth)
- ⌚ (time commitment)

Equal-weight tally (+1 or -1 for each criterion) will likely outperform carefully "optimized" weights you pulled from intuition.

**Implication:** For novel decisions, use simple heuristics. Build weighted models only after you have historical data.

---

### 4. Reference Points Change Everything (Prospect Theory)

**Key findings:**
- You evaluate outcomes **relative to a reference point**, not absolutely
- **Loss aversion:** Losses hurt ~2x more than equivalent gains feel good
- People overweight low probabilities and underweight high probabilities

**Example:**
- Losing $100 from wallet: pain = -20 units
- Finding $100 in coat: joy = +10 units
- Net utility of cycling these = -10 (even though money is same)

**DNS Limitation:**
Current notation doesn't make reference points explicit. You might encode:
```
$ → -$40k (career change salary cut)
```

But **what's your reference?**
- Reference = current salary → feels like loss (2x pain)
- Reference = peer salaries in new field → feels neutral
- Reference = 5-year projection → feels like delayed gain

Different reference points lead to different decisions for the SAME objective facts.

---

### 5. Ecological Rationality: Context Determines Rationality

**Core idea:** The same decision rule can be brilliant in one environment and terrible in another. Rationality = rule-environment fit.

**Examples:**
- **Tit-for-tat** (copy opponent's last move) dominates in repeated games but fails in one-shot games
- **Satisficing** wins in sequential search but loses when you can see all options simultaneously
- **Recognition heuristic** (choose what you recognize) works for inferring city populations but fails for evaluating products (ads create false recognition)

**DNS already has this:** The Reversibility Test (framework #4) adjusts confidence thresholds based on environmental structure.

**Implication:** Before choosing a decision framework, encode the environment.

---

### 6. Working Memory Limits Are a Feature

**Surprising finding:** The ~4 item working memory limit actually **helps** pattern detection in small samples by forcing you to chunk information.

**Implication for DNS:**
When encoding multi-criteria decisions with 7+ criteria, you're exceeding working memory. Instead of trying to juggle everything:
1. Chunk criteria into primary/secondary/tertiary
2. Decide based on primary criteria
3. Use secondary as tiebreakers

This isn't laziness—it's **adaptive** given cognitive constraints.

---

## New DNS Primitives for Bounded Rationality

### Computation Cost
```
⏱ = Decision computation cost (time/effort invested)
```

Example:
```
◆ [apartment] ⏱₃ₕ → found 3 options, satisfice
◆ [apartment] ⏱₂₀ₕ → found 15 options → ⚠ marginal return not worth effort
```

### Reference Points
```
⚓ = Reference point
⇓ = Loss from reference (2x psychological weight)
⇑ = Gain from reference (1x psychological weight)
```

Example:
```
◇ [career_change]
  ⚓ current_salary
    $ → ⇓$40k (loss_aversion: feels like -$80k equivalent ⚠)

  ⚓ peer_salaries_in_new_field
    $ → ⇑$20k_upside (gain-framed, feels positive)

  → deliberately reframe: ⚓ 5yr_trajectory → ◕₇₅ SWITCH
```

### Environmental Context
```
ENV = Environment characteristics that determine optimal strategy
  freq{one-shot, repeated, sequential}
  info{complete, incomplete, evolving}
  search_cost{high, low}
  reversal{easy, hard, impossible}
  sample_size{small, medium, large}
```

Example:
```
◇ [hire_candidate]
  ENV{sequential, info: incomplete, search_cost: high}
  → optimal_strategy: satisficing ✓

◇ [choose_health_insurance]
  ENV{one-shot: annual, info: complete, reversal: hard}
  → optimal_strategy: exhaustive_comparison ✓
```

### Strategy Selection
```
STRAT = Decision strategy (meta-decision about how to decide)
  optimize = Find global optimum (requires complete info + low cost)
  satisfice = First acceptable option (sequential + search costs)
  simple_heuristic = Equal-weight tally (novel decision + small data)
  lexicographic = Primary criterion dominates (clear priority)
```

---

## Extended Decision Frameworks

### Framework: Environment-Matched Strategy Selection

```
=== META-DECISION: HOW TO DECIDE ===

◇ [choose_decision_strategy]

ENV assessment:
  ✓ novel decision (no historical data)
  ✓ time pressure (⏱ ≤ 2h)
  ✓ reversible (can change later)
  ? incomplete information
  ✓ sequential options (can't see all)

STRATEGY selection:
  optimize → ✗ (requires complete info + time)
  satisfice → ✓ (matches sequential + time pressure)
  exhaustive_search → ✗ (exceeds time budget)
  simple_heuristic → ✓ (matches novel + small data)

→ ●₉₀ STRAT: satisficing + simple_tally
```

### Framework: Reference Point Reframing

```
◇ [job_offer_lower_salary]

DEFAULT framing:
  ⚓ current_salary ($120k)
  new_offer ($95k) → ⇓$25k
  loss_aversion → ⚠ feels like -$50k equivalent
  → ◔₂₀ DECLINE (emotionally aversive)

REFRAME:
  ⚓ market_rate_for_role ($90k)
  new_offer ($95k) → ⇑$5k above market

  ⚓ total_compensation (including growth potential)
  new_offer → ⇑ equity_upside + 📈 learning + ❤ mission_alignment

→ ✱ realization: reference point choice determines emotional response
→ deliberately choose: ⚓ 3yr_total_compensation
→ ◕₇₅ ACCEPT
```

### Framework: Computation Cost-Benefit Analysis

```
◆ [analyze_investment_opportunity]

OPTION A: Quick heuristic analysis
  ⏱ 30m
  accuracy: ◑₆₀ (rough estimate)

OPTION B: Detailed financial modeling
  ⏱ 8h
  accuracy: ◕₈₀ (high confidence)

DECISION:
  investment_size: $5k
  accuracy_gap: 20% improvement
  potential_impact: 20% × $5k = $1k better decision
  analysis_cost: 8h - 0.5h = 7.5h
  hourly_value: ~$50/h → 7.5h = $375 cost

→ IF 7.5h yields $1k improvement: ✓ worth it
→ IF investment were $500: ✗ not worth it ($100 improvement < $375 cost)

→ ●₉₀ OPTION B (detailed analysis)
⚠ but if investment < $2k, use OPTION A
```

### Framework: Small-Data Simple Heuristics

```
◇ [first_career_change]

APPROACH A: Weighted optimization
  $ (0.3) + ❤ (0.4) + 📈 (0.2) + ⌚ (0.1)
  ⚠ no calibration data (first time)
  ⚠ weights are intuitive guesses, not evidence-based

APPROACH B: Simple equal-weight tally
  $ → -1 (worse)
  ❤ → +1 (better)
  📈 → +1 (better)
  ⌚ → 0 (neutral)
  tally: +1 → ◑₆₀ SWITCH

→ bounded_rationality: choose APPROACH B
→ track_outcome: build dataset for future career decisions
→ after N=3 career changes: revisit weights with data
```

---

## Practical Application: Decision Strategy Selection Matrix

| Environment | Optimal Strategy | Example |
|------------|------------------|---------|
| Sequential search + costs | Satisficing | Apartment hunting, hiring, dating |
| Complete info + low stakes | Quick heuristic | Lunch choice, route selection |
| Novel decision + small data | Equal-weight tally | First career change, new domain |
| Repeated + feedback | Optimize (learn weights) | Daily habits, portfolio allocation |
| Irreversible + high stakes | Exhaustive + pre-mortem | Marriage, house purchase, major health |
| Time pressure + reversible | First plausible option | Crisis response, experiments |
| Multi-stakeholder + political | Satisfice constraints | Team decisions with conflict |

**Key insight:** The "best" decision strategy depends on environmental structure, not the importance of the decision.

---

## Real-World DNS with Bounded Rationality

### Example 1: Apartment Hunting (Satisficing)

```
=== APARTMENT SEARCH ===

ENV{sequential, search_cost: high, time_pressure: 2_weeks}
→ STRAT: satisficing ✓

⏱₀ₕ: Set constraints
  $ ≤ $1500
  ⌚ ≤ 30m commute
  space ≥ 600sqft
  safe_neighborhood ✓

⏱₃ₕ: Option A
  $1400, ⌚₂₅m, 650sqft, safe ✓
  → meets all constraints
  → ◕₇₅ ACCEPT (don't keep searching)

⏱₂₀ₕ alternative: Keep searching for "optimal"
  → marginal_improvement: maybe 5% better
  → search_cost: 17h × $50/h = $850
  → ✗ NOT worth it

POST-DECISION REVIEW:
  Moved in, lived 2 years
  ●₉₀ satisficing was correct strategy
  ✱ learning: 3h search time is sufficient for apartments
```

### Example 2: Career Change with Reference Reframing

```
=== CAREER CHANGE: FINANCE → TECH ===

ENV{novel, irreversible: medium, data: none}
→ STRAT: simple_heuristic + reference_reframing

DEFAULT reference: ⚓ current_state
  $ → ⇓$40k (loss_aversion: -$80k equivalent pain ⚠)
  → emotional_response: fear, resistance
  → ◔₃₀ NO (loss_aversion dominates)

REFRAME: ⚓ 5yr_trajectory
  current_path: $120k → $140k (finance partner track)
    but: ❤ declining, 📈 plateaued, burnout risk

  new_path: $80k → $130k → $180k (tech IC → senior → staff)
    and: ❤ high, 📈 exponential, energy increasing

SIMPLE HEURISTIC (equal weights):
  $ → -1 (short-term), +1 (long-term) = 0
  ❤ → +1 (strong improvement)
  📈 → +1 (career growth vs. plateau)
  ⌚ → 0 (similar hours)
  🎯 → +1 (alignment with interests)
  tally: +3

REVERSIBILITY check:
  can_return_to_finance? ◕₇₅ YES (skills transferable)
  → reduces risk

→ ◕₈₀ SWITCH
→ track: build dataset for future career decisions

POST-DECISION (18 months later):
  ●₉₅ correct decision
  ✱ learning: reference point reframing was critical
  ✱ learning: simple tally beat my "gut weights"
```

### Example 3: Hiring with Computation Cost Constraint

```
=== HIRING DECISION ===

ENV{sequential, time_pressure: 2_weeks, search_cost: $500/interview}
→ STRAT: satisficing with clear constraints

⏱₀ₕ: Define "good enough"
  technical ≥ 7/10 (must-have)
  culture_fit ≥ 8/10 (must-have)
  start_date ≤ 1month (must-have)
  nice-to-have: leadership potential

⏱₄ₕ: Candidate A
  technical: 7.5/10 ✓
  culture: 9/10 ✓
  start: 2_weeks ✓
  leadership: ◑₅₀ (unclear)

TEMPTATION: Keep searching for "perfect 10/10"
  cost: 3 more interviews × $500 = $1500
  risk: ◑₅₀ miss Candidate A (they have other offers)
  upside: ◔₃₀ find slightly better candidate

BOUNDED RATIONALITY analysis:
  ⏱ marginal_search_cost: $1500 + risk_of_loss(Candidate A)
  expected_improvement: ◔₃₀ × 0.5 skill points = 0.15 points
  → NOT worth continued search

→ ●₉₀ HIRE Candidate A immediately

POST-DECISION (6 months later):
  ●₉₅ correct decision
  Candidate A performing excellently
  ✱ learning: "good enough" beats "perfect search" when costs are high
```

---

## Metacognitive Patterns: When to Use Each Strategy

### Use **Satisficing** when:
- ENV{sequential, search_cost: high}
- Options arrive one at a time
- Clear "acceptable" threshold exists
- Examples: hiring, apartments, parking spots

### Use **Simple Heuristics** when:
- ENV{novel, data: small}
- First time making this type of decision
- No historical calibration data
- Examples: first career change, new domain entry

### Use **Optimization** when:
- ENV{complete_info, low_computation_cost, high_stakes}
- You can see all options simultaneously
- Information gathering is cheap
- Examples: choosing health insurance (annual decision, complete info available)

### Use **Quick Recognition** when:
- ENV{time_pressure, reversible, low_stakes}
- Fast decision needed
- Easy to undo if wrong
- Examples: lunch choice, meeting time, experiment approach

---

## Key Takeaways for DNS Practice

1. **Before deciding, assess environment:**
   ```
   ENV{?} → determines optimal STRAT{?}
   ```

2. **Track computation costs:**
   ```
   ⏱ → include in cost-benefit analysis
   ```

3. **Make reference points explicit:**
   ```
   ⚓ current vs. ⚓ peer vs. ⚓ aspiration → different emotional responses
   ```

4. **Match strategy to environment, not importance:**
   - Important decisions can still use satisficing if ENV is sequential
   - Trivial decisions might warrant optimization if ENV has complete info

5. **Build decision datasets:**
   - Track which strategies worked for which environments
   - Calibrate weights only after N>10 similar decisions
   - Start with simple heuristics, graduate to optimization

6. **Embrace "good enough":**
   - Satisficing isn't settling
   - It's mathematically optimal when search costs exceed marginal gains

---

## Further Reading

**Academic Sources:**
- Simon, H. A. (1955). "A Behavioral Model of Rational Choice." *Quarterly Journal of Economics* 69(1): 99-118.
- Gigerenzer, G. & Selten, R. (2001). *Bounded Rationality: The Adaptive Toolbox*. MIT Press.
- Kahneman, D. & Tversky, A. (1979). "Prospect Theory: An Analysis of Decision under Risk." *Econometrica* 47(2): 263-291.

**Practical Applications:**
- Klein, G. (2007). "Performing a Project Premortem." *Harvard Business Review*.
- Dawes, R. M. (1979). "The robust beauty of improper linear models in decision making." *American Psychologist* 34(7): 571-582.

**Stanford Encyclopedia Entry:**
https://plato.stanford.edu/entries/bounded-rationality/

---

**Integration with DNS:**

This document extends the core Decision Notation System by adding:
- New primitives for computation costs, reference points, and environmental context
- Meta-level decision strategies (how to decide how to decide)
- Practical guidance on when to use optimization vs. satisficing vs. simple heuristics
- Real-world examples showing bounded rationality in action

**Next steps:**
1. Practice encoding your next 3 major decisions using these new primitives
2. Track which strategies work best for which environments
3. Build your personal decision dataset for future calibration
