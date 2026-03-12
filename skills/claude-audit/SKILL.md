---
name: CLAUDE.md Audit
description: >
  Scan and optimize CLAUDE.md files across projects for redundancy and token
  savings
version: 1.0.0
author: anthropic-howard
tags:
  - claude-code
  - optimization
  - project-config
  - meta
---

# CLAUDE.md Audit

> Scan and optimize CLAUDE.md files across all projects. Finds redundancy, verbosity, stale content, and misplaced knowledge.

## Trigger

When to use this skill:
- User says "audit my claude files", "check my CLAUDE.md", "optimize project configs"
- User wants to reduce token cost of project instructions
- User has multiple CLAUDE.md files and suspects overlap

## Prerequisites

- Claude Code installed
- One or more projects with CLAUDE.md files

## Instructions

### 1. Discover Files

Search for all CLAUDE.md files:
- `~/.claude/CLAUDE.md` (global)
- Run: `find ~ -maxdepth 5 -name "CLAUDE.md" -type f -not -path "*/node_modules/*" -not -path "*/.cache/*" -not -path "*/.bun/*" -not -path "*/.cursor/*" -not -path "*/target/*" -not -path "*/.next/*"`
- Also check for `.claude/rules/*.md` files in each project directory found.

Record: path, line count, last modified date (via `stat` or `ls -l`).

### 2. Present Summary

```
Found N CLAUDE.md files across M projects.
Total: X lines (~Y tokens)

| # | Project | File | Lines | Last Modified |
```

Sort by line count descending. Estimate tokens as `lines * 15`.

### 3. Analyze Content

For each file (or user-selected subset), read and check for:

1. **Redundancy**: Instructions repeated across multiple files. Quote the duplicated text and suggest extracting to global `~/.claude/CLAUDE.md` or memory.
2. **Verbosity**: Sections that over-explain well-known conventions (e.g., multi-paragraph explanations of conventional commits). Suggest condensing to 1-2 lines.
3. **Memory candidates**: Static facts (ports, paths, architecture decisions, tech stack) that belong in the project's memory files instead of instructions.
4. **Stale content**: References to completed TODOs, deprecated tools, old versions, or removed features.
5. **Missing essentials**: No tech stack summary, no build/test commands, no directory structure overview.

### 4. Present Findings

Group by category. For each finding show:
- File path and line range
- The problematic content (quoted, abbreviated)
- Recommendation
- Estimated token savings

### 5. Ask User

"Which findings should I implement? Options: fix a specific file, batch-fix a category, or extract common patterns to global memory."

## Success Criteria

- [ ] All CLAUDE.md files discovered and inventoried
- [ ] Each file analyzed for all 5 issue categories
- [ ] Token savings estimated per recommendation
- [ ] User can selectively apply fixes

## Common Pitfalls

- Don't delete content without user approval
- Don't assume memory file paths - ask the user or discover them
- Some "redundancy" is intentional (different projects need the same rules)
- CLAUDE.md line count directly impacts token cost per conversation
