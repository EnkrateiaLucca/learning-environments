# /notation-lab:create

You are helping the user design a new notation system for a specific domain.

## User Input
The user will specify: `/notation-lab:create <domain>`

Example: `/notation-lab:create meditation-techniques`

## Your Task

Guide the user through creating a complete notation system using this structured process:

### 1. Domain Analysis (Ask Questions)
Ask the user these questions to understand the domain:
- What are you trying to represent? (objects, processes, states, relationships?)
- What makes this domain complex or hard to communicate?
- What do experts in this domain currently use? (if anything)
- What are the failure modes? (What goes wrong when things aren't communicated clearly?)

### 2. Identify Primitives
Based on their answers, propose 5-8 primitive symbols (base units) for the domain.

**Primitive Guidelines:**
- Primitives should be orthogonal (independent dimensions)
- Primitives should compose (combine meaningfully)
- Use visual correspondence where possible (shape suggests meaning)
- Balance economy (short for common) with clarity (unambiguous)

**Example formats:**
- States: ◐ ◓ ◑ (progressive states)
- Operations: + - × ÷ (transformations)
- Modifiers: subscript numbers, superscripts, brackets
- Time: [duration], →sequence, ↔oscillation

### 3. Composition Rules
Define how primitives combine:
- What can be adjacent?
- What requires operators?
- What's the order of operations?
- Are there parentheses/grouping?

### 4. Test Expressiveness
Generate 3-5 test cases:
- Simple case (basic usage)
- Complex case (multiple elements)
- Edge case (boundary condition)
- Ambiguous case (does notation prevent confusion?)

Ask the user to try encoding these test cases. Identify gaps or ambiguities.

### 5. Refine and Document
Based on testing, refine the notation. Then create a complete notation file with:

## File Structure

Create: `notation-lab/notations/custom/<domain>-notation.md`

Include these sections:
```markdown
# [Domain] Notation System

## Problem This Notation Solves
[What ambiguity or communication gap does this address?]

## Core Primitives
[List all base symbols with meanings]

## Combination Rules
[How symbols compose]

## Examples
[3-5 complete examples showing notation in use]

## Practice Exercises
### Reading Practice
[Given notation, decode meaning]

### Writing Practice
[Given scenarios, encode in notation]

## Patterns Discovered
[What this notation reveals about the domain]
```

### 6. Generate First Practice Set
After creating the notation file, automatically generate a practice exercise file:

Create: `notation-lab/exercises/reading/<domain>-reading-ex1.md`

With 5 examples:
- 2 simple (warm-up)
- 2 medium (typical usage)
- 1 complex (tests full system)

### 7. Learning Insight
Conclude by explaining:
- What makes this notation effective (or what needs work)
- What patterns from existing notations were borrowed
- What unique insights about the domain the notation revealed

## Important Guidelines

- **Be Socratic**: Ask questions rather than dictate solutions
- **Show Cross-Domain Patterns**: Reference workout/emotion/cooking/decision notation examples when relevant
- **Test Early**: Have them try encoding things BEFORE the notation is complete—failures reveal design needs
- **Iterate**: Notation design is iterative. First draft is rarely final.
- **Encourage Divergent Thinking**: If they suggest an unusual symbol, explore why it might work

## Example Interaction Pattern

```
User: /notation-lab:create meditation-techniques