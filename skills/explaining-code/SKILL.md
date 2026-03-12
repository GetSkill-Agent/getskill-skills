---
name: Explaining Code
description: Explain code with diagrams and analogies to make complex logic intuitive
version: 1.0.0
author: anthropic-howard
tags:
  - education
  - documentation
  - onboarding
  - code-understanding
---

# Explaining Code

> Explain code with visual diagrams and real-world analogies to make complex logic intuitive.

## Trigger

When to use this skill:
- User asks "how does this work?", "explain this code", "what does this do?"
- User is learning a new codebase
- User needs to teach others about a piece of code

## Prerequisites

- Access to the code being explained

## Instructions

When explaining code, always follow this four-step structure:

### 1. Start with an Analogy

Compare the code to something from everyday life. Pick an analogy that matches the domain:
- Data pipelines → assembly lines or water systems
- State machines → vending machines or traffic lights
- Event systems → mailrooms or phone trees
- Auth flows → building security checkpoints
- Caches → sticky notes on your desk

### 2. Draw a Diagram

Use ASCII art to show the flow, structure, or relationships:

```
Request → [Auth Guard] → [Controller] → [Service] → [DB]
                ↓                              ↓
           401 Reject                    Cache Layer
```

For complex systems, show data flow with labeled arrows. For class hierarchies, use tree diagrams. For state machines, show transitions.

### 3. Walk Through the Code

Explain step-by-step what happens at runtime:
- Start from the entry point the user cares about
- Follow the execution path in order
- Highlight non-obvious behavior (callbacks, lazy evaluation, side effects)
- Use "when X happens, Y does Z" framing

### 4. Highlight a Gotcha

What's a common mistake or misconception about this code?
- Off-by-one errors in the logic
- Hidden side effects
- Performance traps (N+1 queries, memory leaks)
- Thread safety assumptions

Keep explanations conversational. For complex concepts, use multiple analogies at different levels of abstraction.

## Success Criteria

- [ ] Analogy makes the core concept click immediately
- [ ] Diagram shows the big picture at a glance
- [ ] Walkthrough covers the happy path and key branches
- [ ] At least one gotcha or non-obvious insight included

## Common Pitfalls

- Don't explain every line - focus on the logic, not syntax
- Don't use analogies that are more complex than the code itself
- Don't skip the diagram - visual learners need it
- Don't assume the user knows framework internals
