---
name: Skills Audit
description: Inventory all Claude Code skills and find overlap, verbosity, and token waste
version: 1.0.0
author: anthropic-howard
tags:
  - claude-code
  - optimization
  - meta
  - skills
---

# Skills Audit

> Inventory and optimize all installed Claude Code skills. Finds overlap, verbosity, and token waste.

## Trigger

When to use this skill:
- User says "audit my skills", "list all skills", "skill inventory", "optimize my skills"
- User suspects they have redundant or bloated skills
- User wants to understand their total skill token budget

## Prerequisites

- Claude Code installed with one or more skills

## Instructions

### 1. Discover All Skills

Scan these locations for skill files:

1. **Global skills**: `~/.claude/skills/*/SKILL.md`
2. **Global commands**: `~/.claude/commands/*.md`
3. **Project skills**: `.claude/skills/*/SKILL.md` (current working directory)
4. **Project commands**: `.claude/commands/*.md` (current working directory)

For each, record: path, name (from frontmatter `name:` field or first heading), line count, and description (from frontmatter `description:` field).

### 2. Present Inventory

Display as a markdown table sorted by line count descending:

```
| # | Skill Name | Location | Lines | ~Tokens | Description (first 60 chars) |
```

Estimate tokens as `lines * 15`. Flag any skill over 150 lines with a warning marker.

Show totals: total skills, total lines, estimated total tokens.

### 3. Analyze for Issues

Check for:
- **Overlap**: Skills with similar descriptions or trigger phrases (compare frontmatter descriptions pairwise)
- **Verbosity**: Skills over 150 lines that could be condensed
- **Token cost**: Total token budget consumed by all skills when loaded
- **Weak triggers**: Missing or vague `description` in frontmatter (hurts skill discovery)
- **Dead skills**: Skills that haven't been used or don't match any realistic trigger

### 4. Present Findings and Recommendations

Show findings grouped by issue type. For each, include the skill name, the issue, and a specific recommendation.

Ask: "Which skills would you like me to review in detail for improvement?"

For selected skills, provide line-by-line recommendations: what to cut, condense, or restructure.

## Success Criteria

- [ ] All skill locations scanned
- [ ] Complete inventory table generated
- [ ] Token cost estimated
- [ ] Overlap and verbosity issues identified
- [ ] Actionable recommendations provided

## Common Pitfalls

- Don't delete skills without user approval
- Some overlap is intentional (project skill overrides global)
- Token estimates are rough - actual depends on frontmatter parsing
- Skills in project `.claude/` may be checked into git - coordinate with team
