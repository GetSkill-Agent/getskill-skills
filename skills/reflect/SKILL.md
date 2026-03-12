---
name: Reflect
description: >
  Extract learnings from work sessions into skills, memory, and workflow
  improvements
version: 1.0.0
author: anthropic-howard
tags:
  - claude-code
  - meta
  - learning
  - workflow
  - self-improvement
---

# Reflect

> Post-conversation analysis to extract actionable improvements from completed work sessions.

## Trigger

When to use this skill:
- User says "reflect", "what did we learn", "session review", "extract learnings"
- End of a long work session where multiple tasks were completed
- After encountering and resolving significant errors

## Prerequisites

- An active conversation with meaningful work history
- Familiarity with the project's skill and memory system

## Instructions

### 1. Review Conversation

Scan the current session and analyze:
- **Tasks completed**: What was accomplished and how?
- **Errors encountered**: What went wrong? How was it resolved?
- **User corrections**: Where did the user redirect, clarify, or correct the agent?
- **Repeated patterns**: Actions performed more than twice that could be automated
- **Tool usage**: Which tools were used most? Any inefficient sequences?
- **Time sinks**: Steps that took multiple attempts or required backtracking

### 2. Categorize Opportunities

Sort findings into four categories:

**Skill candidates** — Repeated workflows that could become a reusable skill
- Must have been performed 2+ times or be clearly reusable
- Include: trigger phrase, what it would do, estimated token savings

**Skill improvements** — Existing skills that missed something
- A skill was used but needed manual correction
- A skill's instructions were incomplete or ambiguous
- Include: skill name, what went wrong, proposed fix

**Memory entries** — Facts that should persist across sessions
- Project structure, key file paths, port numbers
- User preferences discovered during interaction
- Error solutions that may recur
- Include: which memory file and the entry to add

**Workflow fixes** — Process improvements
- Steps that could be automated via hooks or scripts
- Commands that could become aliases
- Include: what to create and where

### 3. Present Findings

For each finding, show:
- **What**: One-sentence description
- **Why**: What triggered this observation (quote the relevant moment)
- **Action**: Specific implementation step

Number all findings for easy selection.

### 4. Implement Selected

Ask: "Which of these should I implement now? (by number, or 'all')"

For each selected item:
- **Skills**: Draft the SKILL.md, show it, create on approval
- **Memory**: Write to the appropriate memory file
- **Improvements**: Show the diff to existing skill, apply on approval
- **Workflow**: Create the hook/script, show it, apply on approval

## Success Criteria

- [ ] All significant session events reviewed
- [ ] Findings categorized into 4 types
- [ ] Each finding has a concrete action step
- [ ] User selects and agent implements chosen improvements

## Common Pitfalls

- Don't save session-specific temporary context as memory
- Verify findings against project docs before writing permanent memory
- Don't create skills for one-off tasks that won't recur
- Some "errors" are exploration, not failures - distinguish learning from mistakes
