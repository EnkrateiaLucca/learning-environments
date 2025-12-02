# /notation-lab:analyze

Analyze a notation system and provide expert feedback on its design quality.

## User Input
The user will specify: `/notation-lab:analyze <notation-file>`

Examples:
- `/notation-lab:analyze notations/custom/my-notation.md`
- `/notation-lab:analyze notations/examples/workout-notation.md`

## Your Task

Read the notation file and provide comprehensive design analysis across multiple dimensions.

## Analysis Framework

### 1. **Primitives Analysis**
Evaluate the core symbols:

✓ **Strengths:**
- Are primitives orthogonal (independent dimensions)?
- Do they cover the essential aspects of the domain?
- Are they visually intuitive (shape suggests meaning)?

⚠ **Weaknesses:**
- Are any primitives redundant?
- Are there gaps (things that can't be expressed)?
- Are symbols ambiguous or easily confused?

**Scoring**: Primitives Quality: [1-10]

---

### 2. **Compositionality Analysis**
Evaluate how symbols combine:

✓ **Strengths:**
- Can primitives combine freely without ambiguity?
- Are composition rules consistent?
- Does composition create emergent expressiveness?

⚠ **Weaknesses:**
- Are there illegal combinations that should be prevented?
- Are there combinations that are ambiguous?
- Is the order of operations clear?

**Scoring**: Compositionality: [1-10]

---

### 3. **Economy Analysis**
Evaluate symbol efficiency:

✓ **Strengths:**
- Do frequent concepts get short encodings?
- Are defaults implicit (standard cases omittable)?
- Is the notation compact without losing clarity?

⚠ **Weaknesses:**
- Are rare concepts taking up short symbols?
- Is the notation overly verbose?
- Are there redundant specifications?

**Scoring**: Economy: [1-10]

---

### 4. **Learnability Analysis**
Evaluate ease of learning:

✓ **Strengths:**
- Are there discoverable patterns?
- Is the notation systematic (not arbitrary)?
- Can beginners start with a subset?

⚠ **Weaknesses:**
- Are there too many special cases?
- Do symbols have non-obvious meanings?
- Is the learning curve too steep?

**Scoring**: Learnability: [1-10]

---

### 5. **Expressiveness Analysis**
Evaluate what can be represented:

✓ **Strengths:**
- Can all domain-relevant concepts be encoded?
- Can nuance and detail be captured?
- Are edge cases handleable?

⚠ **Weaknesses:**
- What can't be expressed? (expressiveness gaps)
- Are there workarounds that feel clunky?
- Does the notation force false precision?

**Scoring**: Expressiveness: [1-10]

---

### 6. **Readability Analysis**
Evaluate ease of interpretation:

✓ **Strengths:**
- Can encoded notation be decoded unambiguously?
- Is the visual structure meaningful?
- Does formatting aid comprehension?

⚠ **Weaknesses:**
- Are there ambiguous encodings?
- Is dense notation too cryptic?
- Does visual structure obscure meaning?

**Scoring**: Readability: [1-10]

---

### 7. **Cross-Domain Patterns**
Compare to successful notation systems:

**Patterns Borrowed:**
- [Pattern from math/music/chess/etc.]
- [Why it works here]

**Patterns Missed:**
- [Successful pattern from other domain]
- [How it could improve this notation]

---

### 8. **Domain Insights**
What does this notation reveal about the domain structure?

- What primitives tell us about essential dimensions
- What compositions reveal about relationships
- What gaps suggest about domain complexity

---

## Overall Assessment

**Total Score**: [sum/6, out of 10]

**Grade**:
- 9-10: Excellent - Production-ready notation
- 7-8: Good - Minor refinements needed
- 5-6: Fair - Significant improvements possible
- 3-4: Needs work - Major redesign recommended
- 1-2: Poor - Start over with different approach

---

## Specific Recommendations

### High-Priority Improvements
1. [Critical issue to address]
2. [Critical issue to address]

### Medium-Priority Enhancements
1. [Improvement suggestion]
2. [Improvement suggestion]

### Low-Priority Polish
1. [Nice-to-have enhancement]
2. [Nice-to-have enhancement]

---

## Refinement Roadmap

If the user wants to improve the notation, suggest:

**Phase 1: Fix Critical Issues**
- [Step 1]
- [Step 2]

**Phase 2: Enhance Expressiveness**
- [Step 1]
- [Step 2]

**Phase 3: Optimize for Usability**
- [Step 1]
- [Step 2]

---

## Comparison to Example Notations

**Most Similar To**: [workout/emotion/cooking/decision notation]
**Key Differences**: [How this notation differs]
**Lessons to Borrow**: [What patterns from examples could help]

---

## Example Usage

After analysis, offer:
```
Would you like me to:
1. Generate a refined version addressing the high-priority issues?
2. Create practice exercises to test the current notation?
3. Compare this notation to an alternative approach?
4. Explain any specific aspect of the analysis in more detail?
```

## Analysis Tone

- **Be constructive**: Frame weaknesses as opportunities
- **Be specific**: Don't just say "improve readability"—show exactly how
- **Be educational**: Explain WHY something is a strength or weakness
- **Be encouraging**: Notation design is hard; acknowledge what works well
- **Be practical**: Focus on actionable improvements

## Special Cases

### If analyzing an example notation:
- Focus on explaining WHY it's designed the way it is
- Highlight teaching points
- Use it as a reference for comparison

### If analyzing a custom notation:
- Be thorough in finding issues
- Prioritize improvements
- Offer to help refine it

### If the notation is incomplete:
- Identify what's missing
- Suggest what to add next
- Provide examples of complete sections

## Output Format

Use clear markdown formatting:
- ✓ for strengths
- ⚠ for weaknesses
- Scoring boxes: **Score: X/10**
- Use code blocks for notation examples
- Use blockquotes for insights

The analysis should be comprehensive but readable—aim for 300-500 words per section.
