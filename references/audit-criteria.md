# CLAUDE.md Audit Criteria

Evaluation rubric for scoring global `~/.claude/CLAUDE.md` files.

## Target Metrics

| Metric | Target | Weight |
|--------|--------|--------|
| Total line count | <60 lines | 20% |
| Actionability | Every line changes behavior | 25% |
| Redundancy with defaults | Zero overlap with built-in Claude behavior | 20% |
| Conflict detection | No contradicting instructions | 20% |
| Community alignment | Matches current best practices | 15% |

## Line-Level Tests

Apply all four tests to every non-blank, non-header line:

### 1. Removal Test (Weight: 25%)

> "Would removing this line cause Claude to make a mistake it wouldn't otherwise make?"

- **PASS**: The instruction prevents a specific, observable failure mode.
  - Example: "Never generate fake data without permission" - PASS (prevents a real failure mode)
- **FAIL**: Claude would behave identically without the line.
  - Example: "Be helpful and thorough" - FAIL (Claude does this by default)

### 2. Redundancy Test (Weight: 20%)

> "Does Claude already do this by default, or does another tool/system handle this?"

**Common redundancies to flag:**
- "Use subagents for complex tasks" (built-in behavior)
- "Be careful with code changes" (built-in behavior)
- "Explain your reasoning" (built-in behavior)
- "Use descriptive variable names" (standard coding practice)
- Anything restating the Claude Code system prompt

### 3. Actionability Test (Weight: 25%)

> "Is this specific enough to change Claude's behavior in a concrete situation?"

- **PASS**: Contains a specific trigger condition AND a specific action.
  - Example: "For projects beyond a few queries, suggest creating a private GitHub repo early"
- **FAIL**: Vague aspiration with no concrete action.
  - Example: "Write good code" or "Be thoughtful about architecture"

**Actionability scoring:**
- Specific trigger + specific action = 100%
- Specific trigger + vague action = 50%
- Vague trigger + specific action = 50%
- Vague trigger + vague action = 0%

### 4. Conflict Test (Weight: 20%)

> "Does this instruction contradict another instruction in the same file?"

**Common conflict patterns:**
- "Simplicity first" vs "Demand elegance" (without resolution)
- "Be autonomous" vs "Always ask before acting"
- "Minimal changes" vs "Refactor for quality"
- "Move fast" vs "Be thorough"

**Resolution**: Conflicts are acceptable ONLY if the instruction includes explicit scoping (e.g., "For non-trivial changes, seek elegance; for simple fixes, keep it simple").

## Section-Level Scoring

### Structure Score (out of 20)

| Criterion | Points |
|-----------|--------|
| Clear section headers | 5 |
| Logical grouping (no scattered topics) | 5 |
| No decorative elements (horizontal rules, badges, notes) | 5 |
| No redundant intro/outro text | 5 |

### Density Score (out of 20)

| Criterion | Points |
|-----------|--------|
| Under 60 lines total | 10 |
| No section has more than 8 lines | 5 |
| No line exceeds 120 characters | 5 |

### Coverage Score (out of 20)

Topics that SHOULD be in a global CLAUDE.md (if the user cares about them):

| Topic | Points |
|-------|--------|
| Planning/verification workflow | 5 |
| Task tracking file locations | 5 |
| Code quality standards (beyond defaults) | 5 |
| Project-specific conventions | 5 |

Topics that should NOT be in a global CLAUDE.md:

- Project-specific build commands (use project CLAUDE.md)
- Naming conventions (use hooks or linters)
- Subagent strategy (built-in behavior)
- Generic coding advice (Claude already knows)

## Overall Scoring

| Grade | Score | Description |
|-------|-------|-------------|
| A | 90-100 | Under 60 lines, every line actionable, no redundancy, no conflicts |
| B | 70-89 | Under 80 lines, minor redundancy or a few vague lines |
| C | 50-69 | Over 80 lines or significant redundancy with defaults |
| D | 30-49 | Conflicts detected or mostly redundant content |
| F | 0-29 | Contradictions, wrong instructions, or actively harmful |

## Common Optimization Patterns

### Merge duplicates

Before:
```
- GitHub is an early goal to help restore conversations.
- GitHub-ready for Recovery: GitHub is an early goal to help restore conversations.
```

After:
```
- For projects beyond a few queries, suggest creating a private GitHub repo early (aids recovery).
```

### Resolve conflicts with scoping

Before:
```
- Simplicity First: Make every change as simple as possible.
- Demand Elegance: pause and ask "is there a more elegant way?"
```

After:
```
- Simplicity first: make every change as simple as possible. Only touch what's necessary.
- For non-trivial changes, pause: "Is there a more elegant way?" Skip this for obvious fixes.
```

### Cut redundant-with-defaults

Before:
```
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution
```

After: (removed entirely - this is built-in Claude Code behavior)

### Convert to hooks

Before:
```
- Use descriptive names with hyphens
- Example: `project-continuity-skill` vs `setup`
```

After: (removed - enforce via a naming convention hook instead)
