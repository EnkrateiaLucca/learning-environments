# /notation-lab:extend

Extend an existing notation system to handle new concepts or edge cases while maintaining consistency.

## User Input
The user will specify: `/notation-lab:extend <notation-name> <new-concept>`

Examples:
- `/notation-lab:extend workout cluster-sets`
- `/notation-lab:extend emotion anticipatory-emotions`
- `/notation-lab:extend cooking fermentation`

## Your Task

Guide the user through extending an existing notation system without breaking its design principles.

## Extension Process

### 1. **Load and Analyze Current System**
Read the notation file and document:
- Existing primitives
- Composition rules
- Visual/symbolic patterns
- Design philosophy

### 2. **Understand the New Concept**
Ask the user:
- What is [new-concept]?
- Why can't it be expressed with current notation?
- What are some examples of it in practice?
- What edge cases or variations exist?

### 3. **Exploration: Try Existing Notation First**
Before adding new symbols, attempt to encode the new concept with existing notation:

```
Attempt 1: [encoding with current symbols]
Problems: [What breaks or feels awkward]

Attempt 2: [different encoding approach]
Problems: [What still doesn't work]
```

**Analysis**: [Is extension truly needed, or is this a composition we hadn't considered?]

### 4. **Design Principles Check**
If extension is needed, it must:

✓ **Consistency**: Follow existing naming/symbol conventions
✓ **Orthogonality**: Not overlap with existing primitives
✓ **Composability**: Combine naturally with existing symbols
✓ **Economy**: Use symbol length appropriate to frequency
✓ **Visual Logic**: Symbol shape should relate to meaning
✓ **Backward Compatible**: Don't break existing encodings

### 5. **Propose Extension**

#### Option A: New Primitive Symbol
```
Symbol: [new symbol]
Meaning: [what it represents]
Rationale: [why this symbol makes sense]
Examples:
  1. [simple usage]
  2. [combined with existing primitives]
  3. [complex usage]
```

#### Option B: New Composition Pattern
```
Pattern: [how existing symbols combine in new way]
Meaning: [what the combination represents]
Rationale: [why this composition is natural]
Examples:
  1. [simple usage]
  2. [combined with other patterns]
  3. [complex usage]
```

#### Option C: New Modifier
```
Modifier: [subscript/superscript/bracket/etc.]
Applies to: [which existing symbols]
Meaning: [what it modifies]
Rationale: [why this level is appropriate]
Examples:
  1. [applied to primitive A]
  2. [applied to primitive B]
  3. [combined with other modifiers]
```

### 6. **Test for Breakage**
Check if the extension causes problems:

**Ambiguity Test**: Could this be confused with existing notation?
- [Test case 1]
- [Test case 2]

**Composition Test**: Does it combine well with all existing primitives?
- [Combination 1]
- [Combination 2]

**Readability Test**: Is it still decodable at a glance?
- [Example 1]
- [Example 2]

### 7. **Document the Extension**
Create an extension document:

```markdown
# Extension: [New Concept] for [Notation Name]

## Motivation
[Why this extension was needed]

## Extension Design

### New Symbols/Patterns
[What was added]

### Rationale
[Why this design was chosen]

### Examples
[Multiple examples showing the extension in use]

### Updated Composition Rules
[Any changes to how symbols combine]

## Backward Compatibility
[Confirm: All existing encodings remain valid]
[List: What changed, if anything]

## Practice Exercises
[3-5 exercises using the new extension]
```

Save to: `notation-lab/notations/[examples or custom]/<name>-notation.md` (update existing file)

Or create: `notation-lab/notations/extensions/<name>-<concept>-extension.md` (if experimental)

### 8. **Integration Strategy**

**If the extension is stable:**
1. Update the main notation file
2. Add examples to the examples section
3. Update practice exercises to include new concept
4. Add to "What You Learn" section

**If the extension is experimental:**
1. Keep as separate extension file
2. Mark as "Experimental Extension"
3. Gather feedback through practice
4. Integrate later if successful

### 9. **Generate Updated Practice Set**
Create new exercises that:
- Test the extension in isolation
- Test the extension combined with existing notation
- Test edge cases the extension was designed to handle

### 10. **Meta-Lesson**
Conclude by explaining what this extension teaches about notation design:
- Why was this concept hard to encode originally?
- What does this reveal about the domain structure?
- What principles governed the extension design?
- What would you do differently next time?

---

## Extension Anti-Patterns

### ⚠ Anti-Pattern 1: Kitchen Sink
**Problem**: Adding every conceivable feature
**Better**: Only extend when truly needed

### ⚠ Anti-Pattern 2: Inconsistent Style
**Problem**: New symbols don't match existing design language
**Better**: Follow established patterns

### ⚠ Anti-Pattern 3: Breaking Changes
**Problem**: Extension invalidates previous encodings
**Better**: Ensure backward compatibility

### ⚠ Anti-Pattern 4: Over-Specification
**Problem**: Adding detail that's rarely needed
**Better**: Keep extensions economical

### ⚠ Anti-Pattern 5: Ambiguous Overloading
**Problem**: Reusing existing symbols in incompatible ways
**Better**: Create new symbols for genuinely new concepts

---

## Example Extension Walkthrough

```
User: /notation-lab:extend workout cluster-sets