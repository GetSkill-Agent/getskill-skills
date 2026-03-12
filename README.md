# GetSkill Community Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-159-blue.svg)](skills/)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-blueviolet.svg)](https://claude.ai)
[![Cursor](https://img.shields.io/badge/Cursor-Compatible-orange.svg)](https://cursor.sh)

**159 ready-to-use skills for AI coding assistants. Copy, paste, done.**

Skip the trial-and-error. Use community-tested skills that actually work.

---

## Table of Contents

- [New Here?](#new-here)
- [Popular Skills](#popular-skills)
- [Compatibility](#compatibility)
- [Quick Start](#quick-start)
- [All Skills](#all-skills)
  - [Core Skills (39)](#core-skills-39)
  - [Agent Personas (120)](#agent-personas-120)
- [Contributing](#contributing)
- [FAQ](#faq)
- [References](#references)
- [License](#license)

---

## New Here?

**What are skills?** Skills are markdown files that teach AI assistants how to do specific tasks perfectly. Instead of explaining what you want every time, install a skill and get consistent, high-quality results.

**Example:** Instead of "create a landing page with Next.js, use Tailwind, make it responsive..." just install the `nextjs-landing-page` skill and say "create a landing page".

---

## Popular Skills

| Skill | What it does |
|-------|-------------|
| [nextjs-landing-page](skills/nextjs-landing-page) | Generate modern landing pages with Next.js 14 + Tailwind |
| [code-review](skills/code-review) | Structured code review with security checklist |
| [brainstorming](skills/brainstorming) | Design thinking before implementation |
| [clean-code](skills/clean-code) | Pragmatic coding standards |
| [agency-frontend-developer](skills/agency-frontend-developer) | Frontend expert persona with React/Vue/Angular |
| [agency-backend-architect](skills/agency-backend-architect) | Backend architecture persona |
| [agency-sales-coach](skills/agency-sales-coach) | Sales coaching persona |

[Browse all 159 skills →](skills/)

---

## Compatibility

These skills work with any AI coding assistant that supports SKILL.md files:

| Tool | Install Path | How to Use |
|------|--------------|------------|
| **Claude Code** | `~/.claude/skills/<name>/SKILL.md` | Auto-discovered, use `/skill-name` |
| **Cursor** | `.cursor/skills/<name>/SKILL.md` | Reference `@skill-name` in chat |
| **Gemini CLI** | `.gemini/skills/<name>/SKILL.md` | Reference in prompt |
| **Other agents** | Check tool docs | Follow tool's skill format |

---

## Quick Start

### Claude Code

```bash
# Install a single skill (preserve directory structure)
mkdir -p ~/.claude/skills/nextjs-landing-page
curl -o ~/.claude/skills/nextjs-landing-page/SKILL.md \
  https://raw.githubusercontent.com/GetSkill-Agent/getskill-skills/main/skills/nextjs-landing-page/SKILL.md

# Install all skills
git clone https://github.com/GetSkill-Agent/getskill-skills.git
cp -r getskill-skills/skills/* ~/.claude/skills/
```

### Cursor

```bash
# Install to your project
git clone https://github.com/GetSkill-Agent/getskill-skills.git
cp -r getskill-skills/skills/* .cursor/skills/
```

### Done! Now use them:

```
"create a landing page"            → triggers nextjs-landing-page
"review this code"                 → triggers code-review
/agency-frontend-developer         → activates frontend expert persona
```

---

## All Skills

### Core Skills (39)

#### Frontend (3)
- [nextjs-landing-page](skills/nextjs-landing-page) - Landing pages with Next.js 14
- [react-component](skills/react-component) - React components with TypeScript
- [react-form-validation](skills/react-form-validation) - Form validation patterns

#### Backend (6)
- [nextjs-api-route](skills/nextjs-api-route) - Next.js API routes
- [nextjs-server-actions](skills/nextjs-server-actions) - Server actions patterns
- [api-integration](skills/api-integration) - Third-party API integration
- [prisma-crud](skills/prisma-crud) - Prisma models + CRUD
- [database-schema](skills/database-schema) - Database schema design
- [zod-validation](skills/zod-validation) - Zod schemas for validation

#### Testing (4)
- [jest-unit-test](skills/jest-unit-test) - Unit tests with Jest
- [react-testing-library](skills/react-testing-library) - React component tests
- [playwright-e2e](skills/playwright-e2e) - End-to-end tests
- [test-strategy](skills/test-strategy) - Test planning and strategy

#### Productivity (7)
- [readme-generator](skills/readme-generator) - Professional READMEs
- [code-review](skills/code-review) - Structured code reviews
- [git-commit-message](skills/git-commit-message) - Commit message guidelines
- [error-debugging](skills/error-debugging) - Debug errors systematically
- [typescript-refactor](skills/typescript-refactor) - Refactoring patterns
- [copywriting](skills/copywriting) - Marketing copy and content
- [tanstack-query](skills/tanstack-query) - TanStack Query patterns

#### Planning & Workflow (9)
- [brainstorming](skills/brainstorming) - Design thinking before implementation
- [concise-planning](skills/concise-planning) - Turn requests into atomic checklists
- [plan-writing](skills/plan-writing) - Multi-step task planning with dependencies
- [lint-and-validate](skills/lint-and-validate) - Quality control after code changes
- [verification-before-completion](skills/verification-before-completion) - Pre-merge verification checklist
- [clean-code](skills/clean-code) - Pragmatic coding standards
- [architecture-decision-records](skills/architecture-decision-records) - Document technical decisions
- [receiving-code-review](skills/receiving-code-review) - Handle review feedback effectively
- [requesting-code-review](skills/requesting-code-review) - Ask for code review at the right time

#### Other (10)
- [claude-audit](skills/claude-audit) - Audit Claude Code usage
- [marketing-principles](skills/marketing-principles) - Marketing fundamentals
- [reflect](skills/reflect) - Self-reflection and retrospective
- [remotion](skills/remotion) - Video creation with Remotion
- [rigorous-code-review](skills/rigorous-code-review) - In-depth code review
- [skills-audit](skills/skills-audit) - Audit installed skills
- [typefully-publish](skills/typefully-publish) - Publish to Typefully
- [web-design-guidelines](skills/web-design-guidelines) - Web design standards
- [weekly-status-report](skills/weekly-status-report) - Weekly status reports
- [explaining-code](skills/explaining-code) - Code explanation

---

### Agent Personas (120)

Specialized AI agent personas from [agency-agents](https://github.com/msitarzewski/agency-agents). Each skill defines a complete agent identity with role, personality, workflow, and deliverables. Prefixed with `agency-`.

#### Engineering (16)
- [agency-ai-engineer](skills/agency-ai-engineer) - AI/ML engineering specialist
- [agency-backend-architect](skills/agency-backend-architect) - Backend architecture expert
- [agency-frontend-developer](skills/agency-frontend-developer) - Modern web UI specialist
- [agency-senior-developer](skills/agency-senior-developer) - Senior full-stack developer
- [agency-devops-automator](skills/agency-devops-automator) - DevOps and CI/CD
- [agency-security-engineer](skills/agency-security-engineer) - Security engineering
- [agency-data-engineer](skills/agency-data-engineer) - Data pipeline specialist
- [agency-mobile-app-builder](skills/agency-mobile-app-builder) - Mobile development
- [agency-rapid-prototyper](skills/agency-rapid-prototyper) - Fast prototyping
- [agency-technical-writer](skills/agency-technical-writer) - Technical documentation
- [agency-embedded-firmware-engineer](skills/agency-embedded-firmware-engineer) - Firmware development
- [agency-incident-response-commander](skills/agency-incident-response-commander) - Incident management
- [agency-threat-detection-engineer](skills/agency-threat-detection-engineer) - Threat detection
- [agency-solidity-smart-contract-engineer](skills/agency-solidity-smart-contract-engineer) - Solidity/Web3
- [agency-wechat-mini-program-developer](skills/agency-wechat-mini-program-developer) - WeChat Mini Programs
- [agency-autonomous-optimization-architect](skills/agency-autonomous-optimization-architect) - Optimization systems

#### Design (8)
- [agency-ui-designer](skills/agency-ui-designer) - UI design
- [agency-ux-architect](skills/agency-ux-architect) - UX architecture
- [agency-ux-researcher](skills/agency-ux-researcher) - UX research
- [agency-brand-guardian](skills/agency-brand-guardian) - Brand consistency
- [agency-visual-storyteller](skills/agency-visual-storyteller) - Visual narratives
- [agency-image-prompt-engineer](skills/agency-image-prompt-engineer) - Image prompt crafting
- [agency-inclusive-visuals-specialist](skills/agency-inclusive-visuals-specialist) - Inclusive design
- [agency-whimsy-injector](skills/agency-whimsy-injector) - Playful design elements

#### Game Development (18)
- [agency-game-designer](skills/agency-game-designer) - Game design
- [agency-level-designer](skills/agency-level-designer) - Level design
- [agency-narrative-designer](skills/agency-narrative-designer) - Narrative design
- [agency-game-audio-engineer](skills/agency-game-audio-engineer) - Game audio
- [agency-technical-artist](skills/agency-technical-artist) - Technical art
- [agency-unity-architect](skills/agency-unity-architect) - Unity architecture
- [agency-unity-multiplayer-engineer](skills/agency-unity-multiplayer-engineer) - Unity multiplayer
- [agency-unity-editor-tool-developer](skills/agency-unity-editor-tool-developer) - Unity editor tools
- [agency-unity-shader-graph-artist](skills/agency-unity-shader-graph-artist) - Unity shaders
- [agency-unreal-systems-engineer](skills/agency-unreal-systems-engineer) - Unreal systems
- [agency-unreal-world-builder](skills/agency-unreal-world-builder) - Unreal world building
- [agency-unreal-multiplayer-architect](skills/agency-unreal-multiplayer-architect) - Unreal multiplayer
- [agency-unreal-technical-artist](skills/agency-unreal-technical-artist) - Unreal tech art
- [agency-godot-gameplay-scripter](skills/agency-godot-gameplay-scripter) - Godot gameplay
- [agency-godot-multiplayer-engineer](skills/agency-godot-multiplayer-engineer) - Godot multiplayer
- [agency-godot-shader-developer](skills/agency-godot-shader-developer) - Godot shaders
- [agency-roblox-experience-designer](skills/agency-roblox-experience-designer) - Roblox experiences
- [agency-roblox-systems-scripter](skills/agency-roblox-systems-scripter) - Roblox scripting

#### Marketing (18)
- [agency-content-creator](skills/agency-content-creator) - Content creation
- [agency-seo-specialist](skills/agency-seo-specialist) - SEO optimization
- [agency-social-media-strategist](skills/agency-social-media-strategist) - Social media strategy
- [agency-growth-hacker](skills/agency-growth-hacker) - Growth hacking
- [agency-twitter-engager](skills/agency-twitter-engager) - Twitter/X engagement
- [agency-linkedin-content-creator](skills/agency-linkedin-content-creator) - LinkedIn content
- [agency-instagram-curator](skills/agency-instagram-curator) - Instagram curation
- [agency-reddit-community-builder](skills/agency-reddit-community-builder) - Reddit communities
- [agency-tiktok-strategist](skills/agency-tiktok-strategist) - TikTok strategy
- [agency-app-store-optimizer](skills/agency-app-store-optimizer) - ASO
- [agency-carousel-growth-engine](skills/agency-carousel-growth-engine) - Carousel content
- [agency-xiaohongshu-specialist](skills/agency-xiaohongshu-specialist) - Xiaohongshu/RED
- [agency-wechat-official-account-manager](skills/agency-wechat-official-account-manager) - WeChat OA
- [agency-bilibili-content-strategist](skills/agency-bilibili-content-strategist) - Bilibili
- [agency-baidu-seo-specialist](skills/agency-baidu-seo-specialist) - Baidu SEO
- [agency-zhihu-strategist](skills/agency-zhihu-strategist) - Zhihu strategy
- [agency-kuaishou-strategist](skills/agency-kuaishou-strategist) - Kuaishou
- [agency-china-e-commerce-operator](skills/agency-china-e-commerce-operator) - China e-commerce

#### Sales (8)
- [agency-sales-coach](skills/agency-sales-coach) - Sales coaching
- [agency-deal-strategist](skills/agency-deal-strategist) - Deal strategy
- [agency-discovery-coach](skills/agency-discovery-coach) - Discovery process
- [agency-outbound-strategist](skills/agency-outbound-strategist) - Outbound sales
- [agency-pipeline-analyst](skills/agency-pipeline-analyst) - Pipeline analysis
- [agency-account-strategist](skills/agency-account-strategist) - Account strategy
- [agency-proposal-strategist](skills/agency-proposal-strategist) - Proposal writing
- [agency-sales-engineer](skills/agency-sales-engineer) - Technical sales

#### Paid Media (7)
- [agency-ppc-campaign-strategist](skills/agency-ppc-campaign-strategist) - PPC campaigns
- [agency-paid-social-strategist](skills/agency-paid-social-strategist) - Paid social
- [agency-ad-creative-strategist](skills/agency-ad-creative-strategist) - Ad creative
- [agency-programmatic-display-buyer](skills/agency-programmatic-display-buyer) - Programmatic buying
- [agency-search-query-analyst](skills/agency-search-query-analyst) - Search query analysis
- [agency-tracking-measurement-specialist](skills/agency-tracking-measurement-specialist) - Tracking/measurement
- [agency-paid-media-auditor](skills/agency-paid-media-auditor) - Media auditing

#### Product (4)
- [agency-trend-researcher](skills/agency-trend-researcher) - Trend research
- [agency-feedback-synthesizer](skills/agency-feedback-synthesizer) - Feedback synthesis
- [agency-sprint-prioritizer](skills/agency-sprint-prioritizer) - Sprint prioritization
- [agency-behavioral-nudge-engine](skills/agency-behavioral-nudge-engine) - Behavioral nudges

#### Project Management (6)
- [agency-senior-project-manager](skills/agency-senior-project-manager) - Senior PM
- [agency-project-shepherd](skills/agency-project-shepherd) - Project shepherding
- [agency-experiment-tracker](skills/agency-experiment-tracker) - Experiment tracking
- [agency-jira-workflow-steward](skills/agency-jira-workflow-steward) - Jira workflows
- [agency-studio-producer](skills/agency-studio-producer) - Studio production
- [agency-studio-operations](skills/agency-studio-operations) - Studio operations

#### Spatial Computing (6)
- [agency-visionos-spatial-engineer](skills/agency-visionos-spatial-engineer) - visionOS development
- [agency-xr-immersive-developer](skills/agency-xr-immersive-developer) - XR immersive
- [agency-xr-interface-architect](skills/agency-xr-interface-architect) - XR interfaces
- [agency-xr-cockpit-interaction-specialist](skills/agency-xr-cockpit-interaction-specialist) - XR cockpit
- [agency-macos-spatialmetal-engineer](skills/agency-macos-spatialmetal-engineer) - macOS Metal
- [agency-terminal-integration-specialist](skills/agency-terminal-integration-specialist) - Terminal integration

#### Specialized (14)
- [agency-blockchain-security-auditor](skills/agency-blockchain-security-auditor) - Blockchain security
- [agency-compliance-auditor](skills/agency-compliance-auditor) - Compliance auditing
- [agency-developer-advocate](skills/agency-developer-advocate) - Developer advocacy
- [agency-agents-orchestrator](skills/agency-agents-orchestrator) - Agent orchestration
- [agency-zk-steward](skills/agency-zk-steward) - Zero-knowledge proofs
- [agency-model-qa-specialist](skills/agency-model-qa-specialist) - Model QA
- [agency-lspindex-engineer](skills/agency-lspindex-engineer) - LSP indexing
- [agency-cultural-intelligence-strategist](skills/agency-cultural-intelligence-strategist) - Cultural intelligence
- [agency-agentic-identity-trust-architect](skills/agency-agentic-identity-trust-architect) - Identity/trust
- [agency-identity-graph-operator](skills/agency-identity-graph-operator) - Identity graphs
- [agency-data-consolidation-agent](skills/agency-data-consolidation-agent) - Data consolidation
- [agency-sales-data-extraction-agent](skills/agency-sales-data-extraction-agent) - Sales data extraction
- [agency-accounts-payable-agent](skills/agency-accounts-payable-agent) - Accounts payable
- [agency-report-distribution-agent](skills/agency-report-distribution-agent) - Report distribution

#### Support (6)
- [agency-support-responder](skills/agency-support-responder) - Support response
- [agency-analytics-reporter](skills/agency-analytics-reporter) - Analytics reporting
- [agency-infrastructure-maintainer](skills/agency-infrastructure-maintainer) - Infrastructure ops
- [agency-finance-tracker](skills/agency-finance-tracker) - Finance tracking
- [agency-legal-compliance-checker](skills/agency-legal-compliance-checker) - Legal compliance
- [agency-executive-summary-generator](skills/agency-executive-summary-generator) - Executive summaries

#### Testing (8)
- [agency-accessibility-auditor](skills/agency-accessibility-auditor) - Accessibility auditing
- [agency-api-tester](skills/agency-api-tester) - API testing
- [agency-performance-benchmarker](skills/agency-performance-benchmarker) - Performance benchmarks
- [agency-reality-checker](skills/agency-reality-checker) - Reality checks
- [agency-evidence-collector](skills/agency-evidence-collector) - Evidence collection
- [agency-test-results-analyzer](skills/agency-test-results-analyzer) - Test result analysis
- [agency-tool-evaluator](skills/agency-tool-evaluator) - Tool evaluation
- [agency-workflow-optimizer](skills/agency-workflow-optimizer) - Workflow optimization

---

## Contributing

Have a skill that works? Share it.

1. Fork this repo
2. Add your skill to `skills/your-skill-name/`
3. Include `SKILL.md` with frontmatter (see [Contributing Guide](CONTRIBUTING.md))
4. Open a Pull Request

### What Makes a Good Skill?

- **Actionable** - Step-by-step instructions, not just information
- **Tested** - Works with Claude Code in real projects
- **Focused** - Does one thing well
- **Complete** - Includes success criteria and common pitfalls

## FAQ

### What is SKILL.md?

SKILL.md is a markdown file that teaches AI coding agents (like Claude Code, Cursor, Windsurf) how to complete specific tasks. It's like a recipe: the agent reads the instructions and follows them step-by-step.

### Where do I put SKILL.md files?

For **Claude Code**: `~/.claude/skills/skill-name/SKILL.md` (global) or `.claude/skills/skill-name/SKILL.md` (per-project)

For **Cursor**: `.cursor/skills/skill-name/SKILL.md`

### How is SKILL.md different from CLAUDE.md?

- **CLAUDE.md** = Project-wide context and rules (always active)
- **SKILL.md** = Task-specific instructions (triggered on-demand via `/skill-name`)

Think of CLAUDE.md as "background knowledge" and SKILL.md as "recipes to follow".

### What frontmatter fields are supported?

```yaml
---
name: my-skill                       # Slash command name
description: What this skill does    # Used for auto-discovery
allowed-tools: Read, Grep, Bash      # Tools the skill can use
argument-hint: [file-or-url]         # Autocomplete hint
version: 1.0.0
author: your-username
tags: [frontend, react]
---
```

See [Contributing Guide](CONTRIBUTING.md) for the full list.

### Which AI agents support SKILL.md?

Any agent that reads markdown instructions:
- Claude Code (Anthropic)
- Cursor
- Windsurf (Codeium)
- Cline
- Aider
- Continue

### How do I create my own skill?

1. Create a folder: `skills/my-skill-name/`
2. Add `SKILL.md` with frontmatter + instructions
3. Test it in your project
4. Share via PR or [skill-share](https://github.com/GetSkill-Agent/skill-share)

### Can I use skills offline?

Yes! Once downloaded, skills work without internet (the AI agent may still need connectivity).

---

## References

This repository includes skills adapted from:
- [agency-agents](https://github.com/msitarzewski/agency-agents) - 120 specialized AI agent personas
- [antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) - A large catalog of 550+ agentic skills for AI coding assistants

---

## License

MIT - All skills are open for everyone to use.
