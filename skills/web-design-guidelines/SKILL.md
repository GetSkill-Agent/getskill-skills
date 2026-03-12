---
name: Web Design Guidelines Review
description: Review UI code for Web Interface Guidelines compliance and accessibility
version: 1.0.0
author: anthropic-howard
allowed-tools: Read, Glob, Grep
tags:
  - ui
  - accessibility
  - design
  - web
  - review
---

# Web Design Guidelines Review

> Review UI code for compliance with Web Interface Guidelines. Fetches latest rules from source and checks files.

## Trigger

When to use this skill:
- User says "review my UI", "check accessibility", "audit design", "review UX"
- User says "check my site against best practices"
- User wants a design quality review of their web interface

## Prerequisites

- Web project with UI code (HTML, React, Vue, Svelte, etc.)
- Internet access to fetch latest guidelines

## Instructions

### 1. Fetch Latest Guidelines

Fetch fresh guidelines before each review from:

```
https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md
```

Use WebFetch to retrieve the latest rules. The fetched content contains all the rules and output format instructions.

### 2. Identify Files to Review

If user provides a file or pattern argument, use that. Otherwise, ask which files to review.

Common targets:
- React components: `src/components/**/*.tsx`
- Pages: `src/app/**/*.tsx` or `pages/**/*.tsx`
- CSS/styles: `**/*.css`, `**/*.module.css`
- Layout files: `**/layout.tsx`, `**/template.tsx`

### 3. Apply Rules

Read the specified files and check against all rules from the fetched guidelines. Common categories include:

- **Accessibility**: ARIA labels, keyboard navigation, focus management, color contrast
- **Performance**: Image optimization, lazy loading, bundle size
- **Responsiveness**: Mobile-first, breakpoints, touch targets
- **Semantics**: Proper HTML elements, heading hierarchy
- **Interaction**: Loading states, error states, empty states
- **Typography**: Readable font sizes, line heights, contrast

### 4. Output Findings

Use the terse `file:line` format for each finding:

```
src/components/Button.tsx:12 - Missing aria-label on icon-only button
src/app/page.tsx:45 - Image missing width/height attributes
src/components/Nav.tsx:8 - No keyboard navigation for dropdown
```

Group by severity: critical (accessibility/security), warning, suggestion.

## Success Criteria

- [ ] Latest guidelines fetched from source
- [ ] All specified files reviewed
- [ ] Findings grouped by severity
- [ ] Each finding includes file path, line number, and description

## Common Pitfalls

- Don't review node_modules or generated files
- Don't assume a specific framework - check what's actually used
- Some guidelines may not apply to all projects (e.g., SSR-specific rules)
- Accessibility issues should always be flagged as critical
