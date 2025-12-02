# /notation-lab:practice

Generate practice exercises for an existing notation system.

## User Input
The user will specify: `/notation-lab:practice <notation-name> [difficulty]`

Examples:
- `/notation-lab:practice workout`
- `/notation-lab:practice emotion hard`
- `/notation-lab:practice cooking medium`

## Your Task

1. **Read the Notation System**
   - Load the notation file from `notation-lab/notations/examples/<notation-name>-notation.md` or `notation-lab/notations/custom/<notation-name>-notation.md`
   - Understand all primitives, rules, and patterns

2. **Determine Difficulty**
   - `easy`: 1-2 primitives, simple compositions
   - `medium` (default): 3-4 primitives, standard patterns
   - `hard`: All primitives, complex compositions, edge cases

3. **Generate Exercise Set**
   Create a new file: `notation-lab/exercises/reading/<notation-name>-practice-<timestamp>.md`

### Exercise Structure

```markdown
# Practice Exercises: [Notation Name]
Generated: [timestamp]
Difficulty: [easy/medium/hard]

---

## Reading Exercises (Decode → Meaning)

### Exercise 1
**Notation:**
```
[encoded notation here]
```

**Your answer:**
[Space for user to write]

<details>
<summary>Solution (click to reveal)</summary>

[Plain language explanation]

**Key concepts tested:**
- [concept 1]
- [concept 2]
</details>

---

## Writing Exercises (Meaning → Notation)

### Exercise 1
**Scenario:**
[Detailed description of what to encode]

**Your notation:**
[Space for user to write]

<details>
<summary>Solution (click to reveal)</summary>

```
[correct notation]
```

**Alternative valid solutions:**
[If multiple encodings are possible]

**Common mistakes:**
- [mistake 1]
- [mistake 2]
</details>

---

## Challenge Exercises (Design)

[For medium/hard only]

**Extend the notation to handle:**
[Describe a case the current notation doesn't cover well]

**Your proposed extension:**
[Space for design work]
```

4. **Exercise Parameters**
   - **Easy**: 3 reading + 2 writing
   - **Medium**: 4 reading + 3 writing + 1 challenge
   - **Hard**: 5 reading + 4 writing + 2 challenges

5. **Content Guidelines**
   - **Progressive Difficulty**: Start simple within each section
   - **Real Scenarios**: Use realistic, practical examples
   - **Cover All Primitives**: Ensure each primitive appears at least once
   - **Test Edge Cases**: Include ambiguous situations (for hard mode)
   - **Provide Feedback**: Solutions should explain WHY, not just WHAT

6. **Domain-Specific Examples**

   **Workout Notation:**
   - Easy: Single exercise, basic sets/reps
   - Medium: Supersets, tempo variations
   - Hard: Pyramids, dropsets, conditional branching

   **Emotion Notation:**
   - Easy: Single emotion with intensity and duration
   - Medium: Mixed emotions, transitions
   - Hard: Spirals, underlying/surface layers, cognitive components

   **Cooking Notation:**
   - Easy: Single technique (sauté, boil)
   - Medium: Combined techniques (sear→oven finish)
   - Hard: Parallel processes, conditional branches

   **Decision Notation:**
   - Easy: Binary decision with 2-3 criteria
   - Medium: Multi-option with weighted scoring
   - Hard: Sequential decisions, group decision processes

7. **After Generating**
   - Display the file path
   - Encourage the user to work through it
   - Offer to check their answers if they share them

## Example Output

```
Created practice exercises: notation-lab/exercises/reading/workout-practice-20251202.md

This exercise set includes:
- 4 reading exercises (decode workout notation)
- 3 writing exercises (encode workout routines)
- 1 challenge (design notation for cluster sets)

Difficulty: medium

Work through the exercises, then share your answers and I'll provide feedback on:
- Accuracy
- Alternative valid encodings
- Common notation patterns you might have missed
- Suggestions for improvement
```

## Feedback Mode

If the user shares their answers, provide:
1. **Correctness Check**: Which are right, which need adjustment
2. **Alternative Encodings**: Other valid ways to encode the same thing
3. **Pattern Recognition**: Point out notation patterns they used well (or missed)
4. **Next Steps**: Suggest advancing to harder exercises or exploring edge cases

## Important Notes

- Exercises should feel like **real use cases**, not artificial academic problems
- Solutions should be **educational**, explaining the reasoning
- For subjective domains (emotion, decision), acknowledge multiple valid interpretations
- Encourage **experimentation** with notation—notation design is iterative
