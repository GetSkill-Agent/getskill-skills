---
name: Weekly Status Report
description: Generate weekly dev status reports from git history and project artifacts
version: 1.0.0
author: anthropic-howard
allowed-tools: Read, Glob, Grep
tags:
  - reporting
  - git
  - project-management
  - team
---

# Weekly Status Report

> Generate weekly development status reports from git history and project artifacts.

## Trigger

When to use this skill:
- User says "weekly report", "status update", "what did we do this week"
- User needs to summarize recent development progress
- User is preparing a standup or team update

## Prerequisites

- Git repository with recent commit history
- Optional: CHANGELOG.md or similar tracking file

## Instructions

### 1. Gather Data

Collect recent development activity:

```bash
# Recent commits (last 7 days)
git log --oneline --since="1 week ago"

# Recent commits by author
git shortlog --since="1 week ago" -n

# Files changed
git diff --stat HEAD~20..HEAD  # or appropriate range
```

Also check:
- CHANGELOG.md for recent entries
- Open PRs: `gh pr list --state open` (if gh available)
- Recent merges: `git log --merges --since="1 week ago"`

### 2. Categorize Work

Sort commits and changes into:
- **Features**: New functionality added
- **Bug fixes**: Issues resolved
- **Improvements**: Refactoring, performance, DX
- **Infrastructure**: CI/CD, dependencies, tooling

### 3. Identify Blockers

Check for:
- Failing tests or build issues
- Open issues labeled as blocking
- TODO/FIXME comments in recently changed files
- Pending decisions or unresolved discussions

### 4. Determine Next Steps

Look at:
- Open PRs that need review
- TODO comments in code
- Upcoming deadlines or milestones
- Patterns in recent work suggesting next priorities

### 5. Generate Report

Format:

```markdown
## Weekly Status Report - [Date Range]

### Wins
- [Feature/Fix]: Brief description of impact
- ...

### Blockers
- [Issue]: Description and what's needed to unblock
- ...

### Next Steps
- [Priority] Task description
- ...
```

Keep the tone professional but conversational. Focus on impact, not just activity. Lead with the most important items.

## Success Criteria

- [ ] Covers the full week of activity
- [ ] Wins section highlights impact, not just commits
- [ ] Blockers include what's needed to resolve them
- [ ] Next steps are prioritized and actionable

## Common Pitfalls

- Don't list every commit - group related changes
- Don't include merge commits or automated commits as "wins"
- Blockers should include resolution path, not just complaints
- Adjust date range if the week was unusual (holidays, sprints)
