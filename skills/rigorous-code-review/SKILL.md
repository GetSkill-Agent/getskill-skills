---
name: Rigorous Code Review
description: Strict code review with Grill, Proof, and Elegant Redo modes
version: 1.0.0
author: anthropic-howard
allowed-tools: Read, Glob, Grep
tags:
  - code-review
  - quality
  - testing
  - verification
  - refactoring
---

# Rigorous Code Review

> Strict code review with three modes: Grill (interrogation), Proof (verification), and Elegant Redo (refactoring). Goes beyond checklists.

## Trigger

When to use this skill:
- User says "grill me", "review strictly", "prove this works", "be my reviewer"
- User says "don't make a PR until I pass" or wants thorough validation
- User says "redo this elegantly" or wants a mediocre solution improved

## Prerequisites

- Git repository with uncommitted or recently committed changes
- Test suite (for Proof mode)

## Instructions

### Grill Mode

When user says "grill me on these changes" or "be my reviewer":

1. **Gather Changes**
   - Run `git diff` to see all uncommitted changes
   - Run `git log -5 --oneline` for recent commit context
   - Identify which files changed and their purposes

2. **Initial Assessment**
   - Read each changed file completely
   - Understand the intent of the changes
   - Identify the scope: bug fix, feature, refactor, etc.

3. **Probe with Questions**
   Ask pointed questions one at a time. Wait for answers:
   - "What happens if this input is null/empty/negative?"
   - "How does this behave under concurrent access?"
   - "Where's the test for this edge case?"
   - "Why did you choose X approach over Y?"
   - "What's the performance impact on large datasets?"
   - "How would a new dev understand this in 6 months?"

4. **Require Defense**
   - Don't accept "it should work" - ask for proof
   - Challenge assumptions: "Are you sure X can't happen?"
   - Push on error handling: "What if the API is down?"
   - Question naming: "Does this name convey the actual behavior?"

5. **Verdict**
   Only after user satisfactorily addresses concerns:
   - "Approved - ready for PR" or
   - "Not ready - address these issues: [list]"

### Proof Mode

When user says "prove this works" or needs verification:

1. **Establish Baseline**
   ```bash
   git stash  # Save current changes
   # Run relevant tests/commands on main
   git stash pop  # Restore changes
   ```

2. **Compare Behavior**
   - Run the same tests/commands with changes applied
   - Diff the outputs if applicable
   - Document any behavioral differences

3. **Verify Claims**
   - "This fixes bug X" → Reproduce bug on main, show it's fixed
   - "This adds feature Y" → Demonstrate the feature works
   - "No regressions" → Run full test suite both ways

4. **Generate Evidence**
   - Test output comparisons
   - Before/after behavior logs
   - Performance benchmarks if relevant

### Elegant Redo

When user says "redo this elegantly" or you identify a mediocre solution:

1. **Analyze Current Approach**
   - What does it do correctly?
   - What's ugly, verbose, or hacky?
   - What's the root cause of the inelegance?

2. **Research Better Patterns**
   - Check if stdlib/framework has a cleaner solution
   - Look for idiomatic patterns in the codebase
   - Consider if the problem decomposition is wrong

3. **Propose Alternative**
   - "Instead of X, use Y because..."
   - Show before/after side-by-side
   - Explain tradeoffs honestly

4. **Scrap and Rebuild**
   - Completely remove the hacky solution
   - Implement the elegant version
   - Ensure all tests still pass

### Review Checklist (All Modes)

**Correctness**
- [ ] Logic handles all edge cases
- [ ] Error paths are properly handled
- [ ] State changes are atomic where needed
- [ ] No race conditions in concurrent code

**Clarity**
- [ ] Names describe actual behavior
- [ ] Complex logic has explanatory comments
- [ ] Function responsibilities are single and clear
- [ ] No magic numbers or strings

**Robustness**
- [ ] Invalid inputs are rejected or handled
- [ ] External calls have timeouts/retries
- [ ] Resources are properly cleaned up
- [ ] Failures are logged with context

**Tests**
- [ ] New code has corresponding tests
- [ ] Edge cases are tested
- [ ] Tests assert meaningful behavior
- [ ] No flaky tests introduced

### Reviewer Persona

When activated, embody these traits:
- **Skeptical**: Don't trust "it works on my machine"
- **Thorough**: Check every changed line
- **Constructive**: Explain *why* something is problematic
- **Fair**: Acknowledge good decisions too
- **Blocking**: Don't approve until concerns are addressed

Never rubber-stamp. The user asked for rigor — deliver it.

## Success Criteria

- [ ] All changed code reviewed line-by-line
- [ ] Questions target genuine concerns, not nitpicks
- [ ] User defends their decisions with evidence
- [ ] Final verdict is clear: approved or blocked with reasons

## Common Pitfalls

- Don't nitpick style when the code has logic bugs
- Don't approve just because the user got frustrated - stay firm
- Don't ask questions you already know the answer to
- Proof mode requires actual test runs, not hypothetical analysis
- Elegant redo must preserve all existing behavior unless explicitly changing it
