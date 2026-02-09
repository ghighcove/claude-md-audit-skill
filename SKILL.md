---
name: claude-md-audit
description: This skill should be used when the user asks to "audit my CLAUDE.md", "optimize CLAUDE.md", "review my global instructions", "review my project instructions", "check CLAUDE.md best practices", "score my CLAUDE.md", "audit project CLAUDE.md", "audit global CLAUDE.md", or needs to evaluate and improve their project-level or global ~/.claude/CLAUDE.md against current community standards.
version: 0.2.0
---

# CLAUDE.md Audit & Optimization

Audit a project-level or global `~/.claude/CLAUDE.md` file against community best practices, score each section, and propose an optimized replacement.

## When to Use

- Periodic review of global or project CLAUDE.md quality
- After the file has grown organically and may contain bloat
- When Claude Code behavior drifts from expectations (possible instruction conflict)
- When community best practices evolve

## Workflow

### Phase 1: Ask Target & Read File

Prompt the user:

> Which CLAUDE.md should I audit?
> 1. **Project-level** (`./CLAUDE.md` in the current working directory)
> 2. **Global** (`~/.claude/CLAUDE.md`)

Wait for the user's choice, then read the selected file. Count total lines and note the file's current structure and sections.

### Phase 2: Evaluate Using Built-In Knowledge

Score the file using the rubric in `references/audit-criteria.md` combined with Claude's own knowledge of CLAUDE.md best practices. **Do not perform web searches.** Apply these tests to every line:

1. **Removal test**: "Would removing this line cause Claude to make mistakes?"
2. **Redundancy test**: "Does Claude already do this by default?"
3. **Actionability test**: "Is this specific enough to change behavior?"
4. **Conflict test**: "Does this contradict another instruction?"

After scoring, ask the user:

> Would you like me to also search the web for the latest community best practices and re-evaluate?

- **If yes** → Run these 3 web searches, incorporate findings, and rescore:
  - "CLAUDE.md best practices 2026"
  - "Claude Code global instructions optimization"
  - "claude code CLAUDE.md tips"
- **If no** → Proceed to the report with the existing evaluation.

### Phase 3: Output Report

Format the audit report:

```
## CLAUDE.md Audit Report

**File:** [path to audited file]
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

### Phase 4: Apply Changes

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
