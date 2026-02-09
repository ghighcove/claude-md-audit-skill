# claude-md-audit

A Claude Code skill that audits and optimizes your project-level or global `~/.claude/CLAUDE.md` file against community best practices.

## What It Does

- Asks which CLAUDE.md to audit (project-level or global)
- Reads the selected file
- Scores every line against four tests: removal, redundancy, actionability, conflict
- Outputs a detailed report with line-level critique
- Optionally searches the web for latest community best practices and re-evaluates
- Proposes an optimized replacement with diffs
- Applies changes with your approval

## Installation

Copy the `claude-md-audit` directory into your Claude Code skills folder:

```
~/.claude/skills/claude-md-audit/
```

The directory structure should be:

```
~/.claude/skills/claude-md-audit/
├── SKILL.md
├── README.md
└── references/
    └── audit-criteria.md
```

Claude Code will auto-discover the skill on next session start.

## Usage

Invoke the skill by saying any of:

- `/claude-md-audit`
- "Audit my CLAUDE.md"
- "Optimize CLAUDE.md"
- "Score my CLAUDE.md"
- "Audit my project CLAUDE.md"
- "Review my global instructions"

## Scoring

Files are graded A-F based on:

| Criterion | Weight |
|-----------|--------|
| Line count (<60 target) | 20% |
| Actionability | 25% |
| No redundancy with defaults | 20% |
| No conflicting instructions | 20% |
| Community alignment | 15% |

## License

MIT
