# Notation Design Checklist

Use this checklist when creating or refining notation systems.

---

## Phase 1: Domain Analysis

### Understanding the Domain
- [ ] I can describe what I'm trying to represent in 1-2 sentences
- [ ] I've identified 3-5 real-world examples to encode
- [ ] I understand what makes this domain hard to communicate currently
- [ ] I've researched if any existing notation exists for this domain

### Identifying Failure Modes
- [ ] I know what goes wrong when communication is imprecise
- [ ] I can list 2-3 edge cases or unusual situations
- [ ] I understand the range of complexity (simple → complex cases)

---

## Phase 2: Primitive Design

### Choosing Primitives (5-8 recommended)
- [ ] Each primitive represents ONE independent dimension
- [ ] Primitives don't overlap (orthogonal)
- [ ] Primitives cover the essential aspects of the domain
- [ ] I can't easily derive one primitive from others

### Symbol Selection
- [ ] Symbols are visually intuitive (shape suggests meaning)
- [ ] Symbols don't conflict with established meanings
- [ ] Common concepts get short symbols
- [ ] Rare concepts get longer/compound symbols
- [ ] Symbols are distinguishable at a glance

### Primitive Categories
- [ ] I have primitives for: ________ (fill in domain-specific)
  - Example (workout): movement, load, volume, tempo, rest, intensity
  - Example (emotion): core emotions, intensity, duration, cognition, soma
  - Example (cooking): heat method, heat level, time, motion, texture state
  - Example (decision): decision type, values/criteria, confidence, reasoning

---

## Phase 3: Composition Rules

### How Primitives Combine
- [ ] I've defined which symbols can be adjacent
- [ ] I've specified what requires operators (×, +, →, etc.)
- [ ] I've established order of operations (if needed)
- [ ] I've defined grouping mechanisms ({}, [], ())

### Composition Principles
- [ ] Any valid combination has exactly ONE meaning
- [ ] Invalid combinations are obvious or impossible
- [ ] Composition feels natural, not forced
- [ ] Common patterns have ergonomic encodings

---

## Phase 4: Expressiveness Testing

### Test Cases Encoded
- [ ] Simple case (single primitive or basic composition)
- [ ] Typical case (normal, everyday usage)
- [ ] Complex case (multiple primitives, full system)
- [ ] Edge case (boundary conditions, unusual situations)
- [ ] Ambiguous case (potential confusion points)

### Gap Analysis
- [ ] I've identified what CANNOT be expressed
- [ ] I've decided if those gaps matter (or are intentional limits)
- [ ] I've found workarounds for necessary but awkward encodings
- [ ] I've avoided forcing false precision

---

## Phase 5: Design Quality Check

### Economy (7+ is good)
- [ ] Frequent concepts are short ___/10
- [ ] Rare concepts are longer ___/10
- [ ] Standard cases can use defaults (omit details) ___/10
- [ ] Notation is compact without losing clarity ___/10

### Compositionality (7+ is good)
- [ ] Primitives combine freely ___/10
- [ ] Combinations are unambiguous ___/10
- [ ] Composition rules are consistent ___/10
- [ ] No special cases or exceptions ___/10

### Learnability (7+ is good)
- [ ] Patterns are discoverable ___/10
- [ ] Symbols have systematic meanings ___/10
- [ ] Beginners can start with subset ___/10
- [ ] Advanced features are optional ___/10

### Readability (7+ is good)
- [ ] Encoded notation is decodable at a glance ___/10
- [ ] Visual structure matches conceptual structure ___/10
- [ ] Formatting aids comprehension ___/10
- [ ] Similar things look similar ___/10

### Expressiveness (7+ is good)
- [ ] All domain concepts are encodable ___/10
- [ ] Nuance and detail can be captured ___/10
- [ ] Edge cases are handleable ___/10
- [ ] Extensibility is possible ___/10

**Total Score: ___/50**
- 45-50: Excellent
- 40-44: Very Good
- 35-39: Good
- 30-34: Needs Improvement
- Below 30: Significant Redesign Needed

---

## Phase 6: Cross-Domain Pattern Check

### Patterns Borrowed
- [ ] Multiplication (×) for repetition/scaling
- [ ] Arrows (→) for sequences/causation
- [ ] Grouping ({}, [], ()) for combinations
- [ ] Subscripts/superscripts for modifiers
- [ ] Vertical bar (|) for separation/boundaries
- [ ] Plus (+) for addition/combination
- [ ] Tilde (~) for approximation
- [ ] Question mark (?) for uncertainty
- [ ] Exclamation (!) for emphasis/intensity

### Pattern Consistency
- [ ] Borrowed patterns keep their standard meaning
- [ ] New patterns don't conflict with conventions
- [ ] Similar operations use similar symbols

---

## Phase 7: Documentation

### Required Sections
- [ ] Problem statement (what this notation solves)
- [ ] Core primitives (with examples)
- [ ] Combination rules (how symbols compose)
- [ ] Complete examples (3-5 showing full system)
- [ ] Practice exercises (reading + writing)
- [ ] Patterns discovered (meta-insights)

### Documentation Quality
- [ ] Examples progress from simple to complex
- [ ] Edge cases are documented
- [ ] Common mistakes are called out
- [ ] Rationale is explained (not just rules)

---

## Phase 8: Practical Testing

### Real-World Usage
- [ ] I've used the notation for 3-5 real instances
- [ ] I've found awkward encodings (noted for refinement)
- [ ] I've discovered missing primitives (extended system)
- [ ] I've validated that patterns repeat (not one-offs)

### Iteration
- [ ] I've refined based on actual usage
- [ ] I've simplified where possible
- [ ] I've extended where necessary
- [ ] I've maintained backward compatibility

---

## Red Flags (Fix These!)

### ⚠️ Too Many Primitives
- [ ] I have more than 10 primitives → **Simplify**

### ⚠️ Ambiguous Compositions
- [ ] Same notation can mean different things → **Add disambiguators**

### ⚠️ Arbitrary Symbols
- [ ] Symbols have no visual/mnemonic logic → **Choose better symbols**

### ⚠️ Special Cases
- [ ] Many "except when..." rules → **Redesign for consistency**

### ⚠️ Over-Specification
- [ ] Forcing precision where approximation is fine → **Allow defaults**

### ⚠️ Under-Specification
- [ ] Can't distinguish important variations → **Add primitives**

### ⚠️ No Defaults
- [ ] Must specify everything every time → **Make common cases implicit**

### ⚠️ Breaking Changes
- [ ] Extensions invalidate previous encodings → **Ensure backward compatibility**

---

## Green Lights (You're On Track!)

### ✅ Intuitive First Use
- Users can guess meaning of notation without extensive training

### ✅ Fast Encoding
- Experts can encode in seconds, not minutes

### ✅ Unambiguous Decoding
- Anyone can decode to the same meaning

### ✅ Reveals Patterns
- Using the notation makes domain structure visible

### ✅ Teaches the Domain
- Learning notation = learning to think about the domain

### ✅ Enables Analysis
- Encoded data can be searched, sorted, aggregated

### ✅ Supports Extension
- New concepts fit naturally into existing framework

### ✅ Feels Natural
- After a week of use, it's second nature

---

## Meta-Checklist (Am I Thinking Like a Notation Designer?)

- [ ] I think in terms of primitives and composition
- [ ] I look for orthogonal dimensions in domains
- [ ] I notice successful notation patterns in other fields
- [ ] I test expressiveness with edge cases
- [ ] I iterate based on real usage
- [ ] I balance economy with clarity
- [ ] I design for learnability
- [ ] I document rationale, not just rules

---

## When to Stop Iterating

**Stop iterating when:**
1. ✅ You can encode 95% of real cases easily
2. ✅ Edge cases have acceptable workarounds
3. ✅ Further changes would be breaking changes
4. ✅ Users report it's intuitive
5. ✅ Refinements are getting smaller

**Don't stop because:**
- ❌ "It's good enough" (without usage testing)
- ❌ You're tired of working on it
- ❌ It looks complex (complexity is okay if necessary)
- ❌ Someone criticized it (test with real users)

---

## Final Question

**If you teach this notation to someone else, can they:**
1. Understand the primitives in 5 minutes?
2. Encode simple cases in 10 minutes?
3. Read complex notation in 15 minutes?
4. Design extensions after 30 minutes of practice?

**If yes to all → You have successful notation!**
**If no → Keep iterating based on where they struggle.**

---

## Next Steps After This Checklist

1. Save this checklist in your notation design folder
2. Use it for your current notation project
3. Add domain-specific items as you discover them
4. Share with others designing notation
5. Update based on lessons learned

**Remember: Notation design is iterative. Version 1 is never final.**
