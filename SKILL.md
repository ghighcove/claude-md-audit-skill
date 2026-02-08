---
name: claude-md-audit
description: This skill should be used when the user asks to "audit my CLAUDE.md", "optimize CLAUDE.md", "review my global instructions", "check CLAUDE.md best practices", "score my CLAUDE.md", or needs to evaluate and improve their global ~/.claude/CLAUDE.md against current community standards.
version: 0.1.0
---

# CLAUDE.md Audit & Optimization

Audit the global `~/.claude/CLAUDE.md` file against current community best practices, score each section, and propose an optimized replacement.

## When to Use

- Periodic review of global CLAUDE.md quality
- After the file has grown organically and may contain bloat
- When Claude Code behavior drifts from expectations (possible instruction conflict)
- When community best practices evolve

## Workflow

### Phase 1: Read Current File

Read `~/.claude/CLAUDE.md` and count total lines. Note the file's current structure and sections.

### Phase 2: Research Current Best Practices

Search the web for current CLAUDE.md best practices:

- Search for "CLAUDE.md best practices 2026"
- Search for "Claude Code global instructions optimization"
- Search for "claude code CLAUDE.md tips"

Summarize the top 3-5 recommendations from community consensus.

### Phase 3: Score Each Section

For each section in the file, evaluate against the rubric in `references/audit-criteria.md`. Apply these tests to every line:

1. **Removal test**: "Would removing this line cause Claude to make mistakes?"
2. **Redundancy test**: "Does Claude already do this by default?"
3. **Actionability test**: "Is this specific enough to change behavior?"
4. **Conflict test**: "Does this contradict another instruction?"

### Phase 4: Output Report

Format the audit report:

```
## CLAUDE.md Audit Report

**File:** ~/.claude/CLAUDE.md
**Lines:** X (target: <60)
**Date:** YYYY-MM-DD

### Overall Score: X/100

### Section Scores

| Section | Lines | Score | Issues |
|---------|-------|-------|--------|
| Section Name | X | X/100 | Brief note |

### Line-Level Critique

#### Lines to KEEP (pass all tests)
- Line X: "content" - Reason it's valuable

#### Lines to CUT (fail one or more tests)
- Line X: "content" - FAILS: [which test] - Reason

#### Lines to REWRITE (partially valuable)
- Line X: "content" -> "suggested rewrite" - Why

### Proposed Optimized Version

[Full replacement text with inline comments explaining changes]
```

### Phase 5: Apply Changes

After presenting the report, ask for user approval before applying. Use the Edit tool to replace the file contents. Show a before/after line count comparison.

## Scoring Guide

Reference the detailed rubric at `references/audit-criteria.md` for full scoring criteria.

**Quick reference:**
- **A (90-100)**: Under 60 lines, every line actionable, no redundancy, no conflicts
- **B (70-89)**: Under 80 lines, minor redundancy or vague lines
- **C (50-69)**: Over 80 lines or significant redundancy
- **D (30-49)**: Conflicts detected or mostly redundant with defaults
- **F (0-29)**: Actively harmful (contradictions, wrong instructions)

## Additional Resources

### Reference Files

- **`references/audit-criteria.md`** - Detailed evaluation rubric with scoring weights and examples
