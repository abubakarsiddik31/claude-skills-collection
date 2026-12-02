# 📦 Claude Skills Collection

**A curated collection of official and community-built Claude Skills.**  
Anthropic Skills are modular tools that extend Claude with practical workflows for coding, debugging, planning, writing, research, design, and automation.

This repository gathers and organizes all publicly available Claude Skills, including both built-in tools by Anthropic and creative contributions from the community. Browse by category, explore capabilities, and kickstart your own Skill creation.

> 💡 **Note**: Skills require Claude Pro, Max, Team, or Enterprise access with code execution enabled.

## 🧰 Featured Tool: Skill Manager

If you use skills across more than one coding agent, [Skill Manager](https://abubakarsiddik31.github.io/skill-manager/) gives you one dashboard to discover, enable, disable, edit, and delete them across Claude Code, Codex, Cursor, and OpenCode. [Download it here](https://abubakarsiddik31.github.io/skill-manager/); view the [source on GitHub](https://github.com/abubakarsiddik31/skill-manager).

<a href="https://abubakarsiddik31.github.io/skill-manager/">
  <img src="https://raw.githubusercontent.com/abubakarsiddik31/skill-manager/main/docs/assets/social-card.png" alt="Skill Manager — every skill, every agent, one dashboard" width="100%" />
</a>

---

## 📈 Overview

**317 skills** across **13 categories**:

| Category | Skills |
|----------|--------|
| 💻 Development & Code Tools | 115 |
| 📣 Marketing & SEO | 27 |
| 📝 Writing & Research | 24 |
| 🤝 Collaboration & Project Management | 25 |
| ⚙️ Utility & Automation | 41 |
| 🔐 Security & Testing | 17 |
| 📚 Learning & Knowledge | 16 |
| 🎨 Creative & Design | 15 |
| 💼 Career & Job Search | 7 |
| 🎥 Media & Content | 10 |
| 🔬 Scientific & Research Tools | 6 |
| 📊 Data & Analysis | 9 |
| 📄 Document Skills | 5 |

---

## 🔥 Popular Picks

These are commonly requested, high-impact skills to start with:

- `grill-me` - pressure-test plans and assumptions before execution
- `grill-with-docs` - structured planning with `CONTEXT.md` and ADR updates
- `tdd` - red/green/refactor workflow for safer implementation
- `diagnosing-bugs` - disciplined root-cause debugging loop
- `handoff` - compact transfer notes between sessions/agents

---

## 📚 Table of Contents

- [What Are Claude Skills?](#what-are-claude-skills)
- [🧰 Featured Tool: Skill Manager](#-featured-tool-skill-manager)
- [🔥 Popular Picks](#-popular-picks)
- **Categories**
  - [📄 Document Skills](#-document-skills)
  - [🎨 Creative & Design](#-creative--design)
  - [💻 Development & Code Tools](#-development--code-tools)
  - [📊 Data & Analysis](#-data--analysis)
  - [🔬 Scientific & Research Tools](#-scientific--research-tools)
  - [📝 Writing & Research](#-writing--research)
  - [📚 Learning & Knowledge](#-learning--knowledge)
  - [🎥 Media & Content](#-media--content)
  - [🤝 Collaboration & Project Management](#-collaboration--project-management)
  - [📣 Marketing & SEO](#-marketing--seo)
  - [💼 Career & Job Search](#-career--job-search)
  - [🔐 Security & Testing](#-security--testing)
  - [⚙️ Utility & Automation](#️-utility--automation)
- [Getting Started](#getting-started)
- [Skill Quality Standards & Template](#skill-quality-standards--template)
- [Contributing](#contributing)
- [License](#license)

---

## What Are Claude Skills?

Claude **Skills** are specialized modules that Claude can use to perform structured, multi-step tasks. Each skill is a lightweight folder with a clear instruction interface, and optionally includes Python code, templates, and assets.

Skills allow Claude to:
- Create and edit documents (Word, Excel, PPT)
- Parse and analyze structured data
- Write and debug code
- Generate creative visual assets
- Automate research, testing, or collaboration tasks

Official Skills are created by Anthropic and auto-invoked when needed. You can also install or build custom skills to meet your unique workflow needs.

---

## 📄 Document Skills

| Name | Description | Link |
|------|-------------|------|
| **docx** | Create and edit Microsoft Word documents with formatting, comments, and tracked changes | [Source](https://github.com/anthropics/skills/tree/main/skills/docx) |
| **pdf** | Extract content from PDFs, split/merge documents, or create new ones | [Source](https://github.com/anthropics/skills/tree/main/skills/pdf) |
| **pptx** | Generate and edit PowerPoint presentations | [Source](https://github.com/anthropics/skills/tree/main/skills/pptx) |
| **xlsx** | Manipulate Excel files, formulas, tables, and charts | [Source](https://github.com/anthropics/skills/tree/main/skills/xlsx) |
| **revealjs-skill** | Generate polished, professional presentations using the Reveal.js HTML presentation framework | [Source](https://github.com/ryanbbrown/revealjs-skill/tree/main) |

---

## 🎨 Creative & Design

| Name | Description | Link |
|------|-------------|------|
| **algorithmic-art** | Create generative art using p5.js | [Source](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) |
| **canvas-design** | Render layout-based visual designs in PNG/PDF | [Source](https://github.com/anthropics/skills/tree/main/skills/canvas-design) |
| **slack-gif-creator** | Generate Slack-optimized animated GIFs | [Source](https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator) |
| **brand-guidelines** | Apply company branding to outputs | [Source](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines) |
| **theme-factory** | Create and apply visual themes for documents | [Source](https://github.com/anthropics/skills/tree/main/skills/theme-factory) |
| **nano-banana-image-generation** | Create images using Nano Banana Pro | [Source](https://github.com/livelabs-ventures/nano-skills/tree/main/skills/nano-image-generator) |
| **frontend-slides** | Create animation-rich single-file HTML presentations with 12 visual styles and zero dependencies | [Source](https://github.com/zarazhangrui/frontend-slides) |
| **web-asset-generator** | Generate favicons, app icons, PWA manifests, and Open Graph images with WCAG contrast validation | [Source](https://github.com/alonw0/web-asset-generator) |
| **color-expert** | Color science and accessibility expertise covering APCA/WCAG, palette systems, and color-space decisions | [Source](https://github.com/meodai/skill.color-expert) |
| **design-mobile-apps** | Design mobile app UI screens and implement Sleek designs in HTML, React Native, or SwiftUI | [Source](https://github.com/designed-by-ai/skills/tree/main/skills/design-mobile-apps) |
| **frontend-design** | Official Anthropic guidance for distinctive, intentional visual design — aesthetic direction, typography, and avoiding templated defaults | [Source](https://github.com/anthropics/skills/tree/main/skills/frontend-design) |
| **web-design-guidelines** | Official Vercel skill that reviews UI code against Web Interface Guidelines for accessibility, interaction, and UX best practices | [Source](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) |
| **emil-design-eng** | Emil Kowalski's design-engineering philosophy: UI polish, component design, animation decisions, and the invisible details that make software feel great | [Source](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) |
| **design** | Official Anthropic plugin for design critique, design handoff, design systems, accessibility review, user research, and UX copy | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) |
| **design-reference** | Answer type scale, spacing and palette questions with values measured off real websites in the A1 gallery, through the A1 MCP server (free account) | [Source](https://github.com/a1-gallery/a1-mcp/tree/main/skills/design-reference) |

---

## 💻 Development & Code Tools

| Name | Description | Link |
|------|-------------|------|
| **code-review** | Two-axis review of changes since a fixed point — Standards (coding standards) and Spec (originating issue/PRD) — run in parallel sub-agents | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review) |
| **claude-api** | Official Anthropic guidance for building, debugging, and optimizing Claude API applications, including tool use, prompt caching, batches, files, citations, and memory | [Source](https://github.com/anthropics/skills/tree/main/skills/claude-api) |
| **claude-skills-pro** | 15 engineering-workflow skills (7-dimension code review, root-cause bug hunting, test generation with mutation check, zero-downtime DB migrations, security audit) — 7 free under MIT, CN handbook included | [Source](https://github.com/Hahaknight/claude-skills-pro) |
| **codebase-design** | Shared vocabulary for designing deep modules — lots of behaviour behind a small interface at a clean seam | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design) |
| **diagnosing-bugs** | Disciplined diagnosis loop for hard bugs and performance regressions: reproduce, minimize, hypothesize, instrument, fix, and regression-test | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs) |
| **domain-modeling** | Build and sharpen a project's domain model with ubiquitous language, glossary entries, and architectural decision records | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling) |
| **grill-with-docs** | Grilling workflow that pressure-tests plans against domain language and updates CONTEXT.md and ADRs | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) |
| **implement** | Implement a piece of work based on a spec or set of tickets, driving TDD internally per issue | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement) |
| **improve-codebase-architecture** | Find deepening opportunities in a codebase using shared domain language and architectural decisions | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture) |
| **prototype** | Build throwaway prototypes for logic or UI exploration before production implementation | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype) |
| **research** | Delegate reading legwork to a background agent that investigates against primary sources and leaves a cited Markdown file | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/research) |
| **resolving-merge-conflicts** | Resolve in-progress git merge/rebase conflicts by understanding both changes' intent and preserving it | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/resolving-merge-conflicts) |
| **setup-matt-pocock-skills** | One-time repository setup for issue tracker, triage labels, and docs layout used by the engineering skill suite | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills) |
| **tdd** | Test-driven development workflow using a red-green-refactor loop and vertical slices | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd) |
| **to-spec** | Turn the current conversation into a spec and publish it to the project issue tracker — synthesis, no interview | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec) |
| **to-tickets** | Break a plan, spec, or conversation into tracer-bullet tickets, each declaring its blocking edges | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) |
| **triage** | Triage work through a structured issue-state workflow with explicit roles | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/triage) |
| **wayfinder** | Plan huge multi-session work as a shared map of investigation tickets, resolving them one at a time until the route is clear | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/wayfinder) |
| **interview-me** | Interactive requirements interview loop to uncover hidden assumptions before implementation | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/interview-me) |
| **source-driven-development** | Ground implementation in primary sources and existing code reality before writing changes | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/source-driven-development) |
| **performance-optimization** | Diagnose and improve runtime, render, and bundle performance with systematic profiling | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/performance-optimization) |
| **code-review-and-quality** | Enforce production-grade review criteria, maintainability, and quality gates | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/code-review-and-quality) |
| **incremental-implementation** | Ship complex features as small validated slices to reduce risk and regressions | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/incremental-implementation) |
| **planning-and-task-breakdown** | Convert broad goals into sequenced, executable engineering tasks | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/planning-and-task-breakdown) |
| **swiftui-pro** | Advanced SwiftUI development patterns and implementation guidance for Apple platforms | [Source](https://github.com/twostraws/SwiftUI-Agent-Skill/tree/main/swiftui-pro) |
| **swift-concurrency-pro** | Practical Swift Concurrency patterns for structured async code and correctness | [Source](https://github.com/twostraws/Swift-Concurrency-Agent-Skill/tree/main/swift-concurrency-pro) |
| **react-components-stitch** | Generate robust React components using Stitch-oriented implementation patterns | [Source](https://github.com/google-labs-code/stitch-skills/tree/main/skills/react-components) |
| **MCP Server** | Build Claude-compatible API connectors | [Source](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) |
| **Changelog Generator** | Create changelogs from commit history | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/changelog-generator) |
| **using-git-worktrees** | Manage feature branches safely in isolated Git worktrees | [Source](https://github.com/obra/superpowers/tree/main/skills/using-git-worktrees) |
| **test-driven-development** | Write tests before implementation to drive development | [Source](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) |
| **subagent-driven-development** | Use multiple Claude subagents to coordinate complex implementations | [Source](https://github.com/obra/superpowers/tree/main/skills/subagent-driven-development) |
| **executing-plans** | Execute structured plans with checkpoints and verification steps | [Source](https://github.com/obra/superpowers/tree/main/skills/executing-plans) |
| **finishing-a-development-branch** | Complete development branches with testing and review flow | [Source](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) |
| **preserving-productive-tensions** | Manage architectural decisions by preserving competing viewpoints to balance innovation and stability | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/architecture/preserving-productive-tensions) |
| **web-artifacts-builder** | Create elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS, shadcn/ui) | [Source](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) |
| **pypict-claude-skill** | Design comprehensive test cases using PICT (Pairwise Independent Combinatorial Testing) for optimized test suites | [Source](https://github.com/omkamal/pypict-claude-skill) |
| **aws-skills** | AWS development with CDK best practices, cost optimization, and serverless/event-driven architecture patterns | [Source](https://github.com/zxkane/aws-skills) |
| **move-code-quality-skill** | Analyzes Move language packages against the official Move Book Code Quality Checklist | [Source](https://github.com/1NickPappas/move-code-quality-skill) |
| **audit-website** | Cli website auditing tool for seo, performance, security and 140+ other rules | [Source](https://github.com/squirrelscan/skills/tree/main) |
| **stripe-best-practices** | Official Stripe skill for building correct integrations with payments, subscriptions, and webhooks | [Source](https://github.com/stripe/ai/tree/main/skills/stripe-best-practices) |
| **upgrade-stripe** | Official Stripe skill for safely upgrading SDK and API versions | [Source](https://github.com/stripe/ai/tree/main/skills/upgrade-stripe) |
| **expo-app-design** | Official Expo skill for designing and building Expo/React Native apps with best practices | [Source](https://github.com/expo/skills) |
| **supabase-postgres** | Official Supabase skill for PostgreSQL best practices in Supabase projects | [Source](https://github.com/supabase/agent-skills) |
| **terraform-code-generation** | Official HashiCorp skill for generating and validating Terraform HCL code | [Source](https://github.com/hashicorp/agent-skills/tree/main/terraform/code-generation) |
| **terraform-module-generation** | Official HashiCorp skill for creating and refactoring Terraform modules | [Source](https://github.com/hashicorp/agent-skills/tree/main/terraform/module-generation) |
| **terraform-provider-development** | Official HashiCorp skill for developing custom Terraform providers | [Source](https://github.com/hashicorp/agent-skills/tree/main/terraform/provider-development) |
| **terraform-skill** | Comprehensive Terraform/OpenTofu best practices covering testing, modules, CI/CD, and 100+ patterns | [Source](https://github.com/antonbabenko/terraform-skill) |
| **cloudflare-agents-sdk** | Official Cloudflare skill for building stateful AI agents with scheduling, RPC, and MCP on Workers | [Source](https://github.com/cloudflare/skills/tree/main/skills/agents-sdk) |
| **cloudflare-wrangler** | Official Cloudflare skill for deploying and managing Workers, KV, R2, D1, and Queues | [Source](https://github.com/cloudflare/skills/tree/main/skills/wrangler) |
| **cloudflare-web-perf** | Official Cloudflare skill for auditing Core Web Vitals and render-blocking resources | [Source](https://github.com/cloudflare/skills/tree/main/skills/web-perf) |
| **cloudflare-building-ai-agent** | Official Cloudflare skill for building full AI agents on Cloudflare's infrastructure | [Source](https://github.com/cloudflare/skills/blob/main/commands/build-agent.md) |
| **cloudflare-building-mcp-server** | Official Cloudflare skill for building and deploying MCP servers on Cloudflare Workers | [Source](https://github.com/cloudflare/skills/blob/main/commands/build-mcp.md) |
| **cloudflare-durable-objects** | Official Cloudflare skill for building stateful, globally consistent applications with Durable Objects | [Source](https://github.com/cloudflare/skills/tree/main/skills/durable-objects) |
| **cloudflare-sandbox-sdk** | Official Cloudflare skill for running untrusted code safely using Cloudflare's sandbox environment | [Source](https://github.com/cloudflare/skills/tree/main/skills/sandbox-sdk) |
| **cloudflare-workers-best-practices** | Official Cloudflare skill for Workers best practices covering performance, security, and deployment patterns | [Source](https://github.com/cloudflare/skills/tree/main/skills/workers-best-practices) |
| **netlify-functions** | Official Netlify skill for building serverless API endpoints and background tasks | [Source](https://github.com/netlify/context-and-tools) |
| **netlify-db** | Official Netlify skill for managed Postgres with deploy preview branching | [Source](https://github.com/netlify/context-and-tools) |
| **neon-postgres** | Official Neon skill for best practices with Neon Serverless Postgres | [Source](https://github.com/neondatabase/agent-skills) |
| **vercel-react** | Official Vercel skill for React best practices and patterns | [Source](https://github.com/vercel-labs/agent-skills) |
| **next-best-practices** | Official Vercel skill for Next.js recommended patterns and best practices | [Source](https://github.com/vercel-labs/next-skills) |
| **next-upgrade** | Official Vercel skill for upgrading Next.js projects to newer versions | [Source](https://github.com/vercel-labs/next-skills) |
| **react-native-best-practices** | Official Callstack skill for React Native performance optimization patterns | [Source](https://github.com/callstackincubator/agent-skills) |
| **better-auth** | Official Better Auth skill for authentication integration including OAuth, 2FA, and passkeys | [Source](https://github.com/better-auth/skills) |
| **tinybird** | Official Tinybird skill for project guidelines covering datasources, pipes, endpoints, and SQL | [Source](https://github.com/tinybirdco/tinybird-agent-skills) |
| **sanity** | Official Sanity skill for Sanity Studio, GROQ queries, and content workflows | [Source](https://github.com/sanity-io/agent-toolkit) |
| **clickhouse** | Official ClickHouse skill for analytics query best practices | [Source](https://github.com/ClickHouse/agent-skills) |
| **remotion-skill** | Official Remotion skill for programmatic video creation with React | [Source](https://github.com/remotion-dev/skills) |
| **ios-simulator-skill** | 21-script toolkit for iOS simulator automation with accessibility APIs and 96% token reduction | [Source](https://github.com/conorluddy/ios-simulator-skill) |
| **claude-d3js-skill** | Interactive data visualizations using D3.js with reference materials and patterns | [Source](https://github.com/chrisvoncsefalvay/claude-d3js-skill) |
| **playwright-skill** | General-purpose browser automation with Playwright for testing and web interaction | [Source](https://github.com/lackeyjb/playwright-skill) |
| **claude-a11y-skill** | Comprehensive accessibility audits combining axe-core and eslint-plugin-jsx-a11y against WCAG 2.1 | [Source](https://github.com/airowe/claude-a11y-skill) |
| **context-engineering-kit** | Advanced context engineering with multi-agent patterns, reflexion loops, and domain-driven development | [Source](https://github.com/NeoLabHQ/context-engineering-kit) |
| **compound-engineering-plugin** | Pragmatic engineering plugin with ideation, planning, execution, multi-agent review, and knowledge compounding | [Source](https://github.com/EveryInc/compound-engineering-plugin) |
| **vscode-extension-builder** | Scaffolds, compiles, packages, and installs a working VS Code extension end-to-end from a single request — command extensions, color themes, and snippet packs | [Source](https://github.com/SuryaPrakashPandurangi/vscode-extension-builder) |
| **ponytail** | Forces the laziest solution that actually works — YAGNI, standard library before custom code, one line before fifty, with lite/full/ultra intensity levels | [Source](https://github.com/DietrichGebert/ponytail/tree/main/skills/ponytail) |
| **agent-browser** | Official Vercel browser automation CLI for AI agents — navigate pages, fill forms, click, screenshot, extract data, and test web apps | [Source](https://github.com/vercel-labs/agent-browser/tree/main/skills/agent-browser) |
| **prisma-client-api** | Official Prisma reference for Client API queries, filters, operators, transactions, and client configuration | [Source](https://github.com/prisma/skills/tree/main/prisma-client-api) |
| **google-agents-cli-deploy** | Official Google skill for deploying ADK agents to Agent Runtime, Cloud Run, or GKE, with CI/CD, secrets, and Agent Gateway setup | [Source](https://github.com/google/agents-cli/tree/main/skills/google-agents-cli-deploy) |
| **microsoft-foundry** | Official Microsoft skill for building, deploying, evaluating, and managing Foundry agents, models, and resources end to end | [Source](https://github.com/microsoft/azure-skills/tree/main/skills/microsoft-foundry) |
| **implement-spec** | Implement the result of to-spec and to-tickets in code | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement-spec) |
| **pr** | Write a clear pull request body that helps reviewers understand the change | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr) |
| **retro** | Conduct a retrospective on a coding session to capture what worked and what to change | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/retro) |
| **wizard** | Generate an interactive bash wizard that walks a human through steps only they can perform, such as provisioning infrastructure or setting up credentials | [Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/wizard) |
| **spec-driven-development** | Write a spec or PRD with objectives and scope before coding when requirements are unclear | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/spec-driven-development) |
| **api-and-interface-design** | Design stable REST/GraphQL APIs, type contracts, and module boundaries | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/api-and-interface-design) |
| **frontend-ui-engineering** | Build production-quality, accessible, responsive UIs with sound state management and WCAG compliance | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/frontend-ui-engineering) |
| **browser-testing-with-devtools** | Test and debug in real browsers via Chrome DevTools MCP: DOM, console errors, network, and performance | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/browser-testing-with-devtools) |
| **debugging-and-error-recovery** | Systematic root-cause debugging for failing tests, broken builds, and unexpected behavior | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/debugging-and-error-recovery) |
| **code-simplification** | Refactor for clarity without changing behavior by removing accumulated unnecessary complexity | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/code-simplification) |
| **ci-cd-and-automation** | Set up CI/CD pipelines with automated quality gates, test runners, and deployment strategies | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/ci-cd-and-automation) |
| **git-workflow-and-versioning** | Git practices for branching, atomic commits, cleaning up messy working trees, and pull requests | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/git-workflow-and-versioning) |
| **security-and-hardening** | Harden code against vulnerabilities across input handling, auth, data storage, and the OWASP Top Ten | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/security-and-hardening) |
| **observability-and-instrumentation** | Add logging, metrics, tracing, and alerting so production behavior is visible and diagnosable | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/observability-and-instrumentation) |
| **deprecation-and-migration** | Plan safe removal of old systems and APIs and zero-downtime migrations such as production schema changes | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/deprecation-and-migration) |
| **documentation-and-adrs** | Record architecture decisions (ADRs) and documentation for public APIs and shipped features | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/documentation-and-adrs) |
| **shipping-and-launch** | Pre-launch checklists, monitoring setup, and staged rollout planning for production deploys | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/shipping-and-launch) |
| **constraint-driven-development** | Establish the quality bar as a written CONSTRAINTS.md contract and stop agents quietly lowering it | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/constraint-driven-development) |
| **doubt-driven-development** | Subject non-trivial decisions to fresh-context adversarial review before they stand | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/doubt-driven-development) |
| **idea-refine** | Refine vague ideas into sharp, actionable concepts through divergent and convergent thinking | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/idea-refine) |
| **using-agent-skills** | Meta-skill governing how agent skills are discovered and invoked at the start of a session | [Source](https://github.com/addyosmani/agent-skills/tree/main/skills/using-agent-skills) |
| **prompt-engineer** | Turns a request into a production-ready prompt with test cases and success criteria, and routes to a hook, skill, or subagent when a prompt is the wrong artifact | [Source](https://github.com/AdrianAdem/prompt-engineer-skill) |
| **orca-replay** | Answers questions about a past agent run from its recording rather than from memory — what it sent, ran and changed — and replays or forks that run. Reads traces over MCP; needs the `orcareplay` npm package | [Source](https://github.com/Continuum-AI-Corp/OrcaReplay/tree/main/skills/orca-replay) |
| **ui-ux-pro-max** | Design intelligence database of styles, palettes, font pairings, and stack guidance for building professional UI/UX across frameworks | [Source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| **engineering** | Official Anthropic plugin for architecture, system design, debugging, code review, testing strategy, deploy checklists, and incident response | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering) |
| **find-bugs** | Sentry team skill that finds bugs, security vulnerabilities, and quality issues in local branch changes | [Source](https://github.com/getsentry/skills/tree/main/skills/find-bugs) |
| **iterate-pr** | Sentry team skill that iterates on a PR until actionable CI passes and high/medium review feedback is addressed | [Source](https://github.com/getsentry/skills/tree/main/skills/iterate-pr) |
| **skill-writer** | Sentry team skill for creating, synthesizing, and improving agent skills following the Agent Skills specification | [Source](https://github.com/getsentry/skills/tree/main/skills/skill-writer) |
| **huggingface-skills** | Official Hugging Face skills for the CLI, datasets, model training (TRL, LoRA), Gradio apps, Spaces, Transformers.js, and papers | [Source](https://github.com/huggingface/skills) |
| **qdrant-skills** | Official Qdrant skills for vector search scaling, performance tuning, search quality, monitoring, deployment, and version upgrades | [Source](https://github.com/qdrant/skills) |
| **elastic-agent-skills** | Official Elastic skills for Elasticsearch, Kibana, observability, security, and Elastic Cloud | [Source](https://github.com/elastic/agent-skills) |
| **mongodb-agent-skills** | Official MongoDB skills for building faster with MongoDB across coding agents | [Source](https://github.com/mongodb/agent-skills) |
| **redis-agent-skills** | Official Redis collection of agent skills for building with Redis | [Source](https://github.com/redis/agent-skills) |
| **datadog-agent-skills** | Official Datadog skills for APM, logs, monitors, RUM, agent installs, cloud integrations, and security | [Source](https://github.com/datadog-labs/agent-skills) |

| **skillkeel-starter** | Eight repo-chore skills (commit-message, pr-description, changelog, readme-refresh, claude-md-init, dependency-audit, secret-audit, test-gap-finder), each shipped with an eval fixture, graders and the transcript of a real run, rerun on every Claude Code release; the same plugin carries the guard-bash and secret-scan hooks. MIT | [Source](https://github.com/skillkeel/skillkeel-starter/tree/main/skills) |
---

## 📊 Data & Analysis

| Name | Description | Link |
|------|-------------|------|
| **csv-data-summarizer** | Generate statistics and charts from CSVs | [Source](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) |
| **root-cause-tracing** | Trace and diagnose the source of data or logic errors | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/debugging/root-cause-tracing) |
| **postgres** | Execute safe read-only SQL queries against PostgreSQL databases with multi-connection support | [Source](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) |
| **read-only-postgres** | Safe read-only PostgreSQL queries with multi-connection support and defense-in-depth security | [Source](https://github.com/jawwadfirdousi/agent-skills) |
| **prompt-template-wizard** | Converts incomplete feature/bug requests into complete structured prompt templates | [Source](https://github.com/jawwadfirdousi/agent-skills) |
| **monte-carlo-agent-toolkit** | Official data and agent observability skills for monitoring, triage, troubleshooting, and health checks | [Source](https://github.com/monte-carlo-data/mc-agent-toolkit) |
| **data** | Official Anthropic plugin for exploring data, writing SQL, statistical analysis, validation, and building dashboards and visualizations | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/data) |
| **finance** | Official Anthropic plugin for journal entries, reconciliation, variance analysis, financial statements, close management, and SOX testing | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/finance) |
| **fxmacrodata** | Official macro releases, central bank decisions, release calendars and FX rates for 22 currencies through the FXMacroData MCP server, with publication times and source links; USD data works without an API key | [Source](https://github.com/fxmacrodata/claude-plugin-fxmacrodata/tree/main/skills/fxmacrodata) |

---

## 🔬 Scientific & Research Tools

| Name | Description | Link |
|------|-------------|------|
| **claude-scientific-skills** | 125+ scientific skills for bioinformatics, cheminformatics, clinical research, and machine learning | [Source](https://github.com/K-Dense-AI/claude-scientific-skills) |
| **materials-simulation-skills** | Agent skills for computational materials science: numerical stability, time-stepping, linear solvers, and simulation validation | [Source](https://github.com/HeshamFS/materials-simulation-skills) |
| **extract-from-pdfs** | Extract structured data from scientific PDFs using Claude's vision with external validation against GBIF/WFO databases | [Source](https://github.com/brunoasm/my_claude_skills) |
| **phylo-from-buscos** | Phylogenomic workflows from genome assemblies using BUSCO single-copy orthologs | [Source](https://github.com/brunoasm/my_claude_skills) |
| **claude-mountaineering-skills** | Mountain route research aggregating 10+ sources including weather, avalanche forecasts, and hazard analysis | [Source](https://github.com/dreamiurg/claude-mountaineering-skills) |
| **bio-research** | Official Anthropic plugin for life-science research: single-cell RNA QC, scvi-tools, Nextflow pipelines, and instrument data conversion | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/bio-research) |

---

## 📝 Writing & Research

| Name | Description | Link |
|------|-------------|------|
| **article-extractor** | Extract full content from web articles | [Source](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) |
| **Content Research Writer** | Research and refine written content with feedback | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) |
| **internal-comms** | Draft formal internal comms and reports | [Source](https://github.com/anthropics/skills/tree/main/skills/internal-comms) |
| **writing-plans** | Create structured written plans with clear milestones | [Source](https://github.com/obra/superpowers/tree/main/skills/writing-plans) |
| **writing-skills** | Enhance instructional and technical writing quality | [Source](https://github.com/obra/superpowers/tree/main/skills/writing-skills) |
| **brainstorming** | Facilitate creative idea generation sessions | [Source](https://github.com/obra/superpowers/tree/main/skills/brainstorming) |
| **family-history-research** | Provides assistance with planning family history and genealogy research projects | [Source](https://github.com/emaynard/claude-family-history-research-skill) |
| **avoid-ai-writing** | Audit and rewrite content to remove 21 categories of AI writing patterns with a 43-entry replacement table | [Source](https://github.com/conorbronsdon/avoid-ai-writing) |
| **non-fiction-book-factory** | Complete nonfiction book creation pipeline replicating traditional publishing infrastructure | [Source](https://github.com/robertguss/claude-skills) |
| **ebook-factory** | Focused ebook creation pipeline for producing publication-ready digital books | [Source](https://github.com/robertguss/claude-skills) |
| **academic-research-skills** | 13-agent pipeline for rigorous academic research with Socratic guided mode and systematic review/PRISMA support | [Source](https://github.com/Imbad0202/academic-research-skills) |
| **academic-paper** | 12-agent paper writing system with LaTeX output, visualization generation, revision coaching, and multi-format citation conversion | [Source](https://github.com/Imbad0202/academic-research-skills/tree/main/academic-paper) |
| **academic-paper-reviewer** | Multi-perspective peer review with 0-100 quality rubrics, Editor-in-Chief, 3 dynamic reviewers, and Devil's Advocate roles | [Source](https://github.com/Imbad0202/academic-research-skills/tree/main/academic-paper-reviewer) |
| **claude-scientific-writer** | Publication-ready scientific document generation with real-time research lookup, citation management, and 8-dimension ScholarEval review | [Source](https://github.com/K-Dense-AI/claude-scientific-writer) |
| **claude-blog** | Blog content creation ecosystem with 12 commands for writing, rewriting, SEO, schema markup, content repurposing, and editorial calendars | [Source](https://github.com/AgriciDaniel/claude-blog) |
| **claude-email** | AI-powered email management with inbox triage, composition using copywriting frameworks (PAS, AIDA, BAB), deliverability audits, and automation sequences | [Source](https://github.com/AgriciDaniel/claude-email) |
| **autoresearch** | Autonomous research orchestration using a two-loop architecture managing the full lifecycle from literature survey to paper writing | [Source](https://github.com/Orchestra-Research/AI-research-SKILLs) |
| **writing-fragments** | Mine raw fragments through relentless grilling — pure explore mode with no structure imposed | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-fragments) |
| **writing-beats** | Assemble raw material into a journey of beats, grounding each term before a beat leans on it | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-beats) |
| **writing-shape** | Shape raw material into an article, paragraph by paragraph, from a pile of notes or fragments | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-shape) |
| **humanizer** | Rewrites AI-sounding text so it reads like a person wrote it, without changing what it says — based on Wikipedia's "Signs of AI writing" | [Source](https://github.com/blader/humanizer) |
| **no-ai-slop** | Edits drafts into sharper, more human writing while preserving the writer's personal voice, removing 20+ patterns of AI slop | [Source](https://github.com/petergyang/no-ai-slop/tree/main/skills/no-ai-slop) |
| **doc-coauthoring** | Official Anthropic workflow for co-authoring docs, proposals, and specs by transferring context, refining, and testing with fresh readers | [Source](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) |
| **SearchPlus** | Deep web research through refutation searches and primary-source checks, with unverified points labeled | [Source](https://github.com/Explor3Universe/SearchPlus) |

---

## 📚 Learning & Knowledge

| Name | Description | Link |
|------|-------------|------|
| **tapestry** | Build a linked knowledge graph from documents | [Source](https://github.com/michalparkola/tapestry-skills-for-claude-code) |
| **ship-learn-next** | Recommend next steps based on feedback loops | [Source](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) |
| **using-superpowers** | Learn and apply best practices for Superpowers workflows | [Source](https://github.com/obra/superpowers/tree/main/skills/using-superpowers) |
| **sharing-skills** | Learn how to contribute new skills via pull requests | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/meta/sharing-skills) |
| **collision-zone-thinking** | Combine unrelated concepts to find new creative or problem-solving connections | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/problem-solving/collision-zone-thinking) |
| **inversion-exercise** | Flip assumptions to uncover hidden insights and constraints | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/problem-solving/inversion-exercise) |
| **meta-pattern-recognition** | Identify patterns across domains to uncover universal principles | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/problem-solving/meta-pattern-recognition) |
| **scale-game** | Stress-test ideas at extreme scales to expose hidden weaknesses or truths | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/problem-solving/scale-game) |
| **simplification-cascades** | Reduce complexity by discovering insights that simplify multiple elements at once | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/problem-solving/simplification-cascades) |
| **tracing-knowledge-lineages** | Track how ideas evolve across iterations and influences | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/research/tracing-knowledge-lineages) |
| **think-deeply** | Prevents confirmatory answers by encouraging nuanced multi-perspective analysis for complex questions | [Source](https://github.com/brunoasm/my_claude_skills) |
| **obsidian-markdown** | Structured markdown authoring and knowledge workflows optimized for Obsidian vaults | [Source](https://github.com/kepano/obsidian-skills/tree/main/skills/obsidian-markdown) |
| **json-canvas** | Work with Obsidian JSON Canvas for visual knowledge mapping and linking | [Source](https://github.com/kepano/obsidian-skills/tree/main/skills/json-canvas) |
| **teach** | Learn a concept over multiple sessions using the current directory as a stateful workspace with glossary, missions, and resources | [Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) |

| **teaching-skills** | University teaching-lifecycle suite for professors: course design, lessons, assessment, grading, and reflection (15 skills) | [Source](https://github.com/YujxZJCN/teaching-skills) |
| **academy-guide** | Official Anthropic skill that recommends matching Claude Academy courses and tutorials when users ask how to use Claude | [Source](https://github.com/anthropics/skills/tree/main/skills/academy-guide) |
---

## 🎥 Media & Content

| Name | Description | Link |
|------|-------------|------|
| **youtube-transcript** | Summarize YouTube transcripts | [Source](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) |
| **claude-epub-skill** | Parse and analyze EPUB eBooks | [Source](https://github.com/smerchek/claude-epub-skill) |
| **Image Enhancer** | Improve resolution and clarity of screenshots | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) |
| **Video Downloader** | Download YouTube videos for use in Claude | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) |
| **imagen** | Generate images using Google Gemini's image generation API for UI mockups, icons, and visual assets | [Source](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) |
| **typefully** | Official Typefully skill for creating and scheduling social media content across X, LinkedIn, Threads, Bluesky, and Mastodon | [Source](https://github.com/typefully/agent-skills) |
| **video-edit** | Smart router that matches video-editing intent to the right model in the RunComfy catalog — restyle, background swap, and packaging with identity and motion preservation | [Source](https://github.com/genmedia-labs/skills/tree/main/video-edit) |
| **hyperframes** | HeyGen's agent-native HTML-to-video framework: CLI development loop with keyframes, capture, render, composition, and publishing skills | [Source](https://github.com/heygen-com/hyperframes) |

| **ruxi-skill** | Turn any book into a playable visual novel where you play an overlooked side character, every branch cited back to the source text, output as a single playable HTML file | [Source](https://github.com/swaylq/ruxi-skill) |
| **socialclaw** | Social media scheduling and publishing for AI agents across X, LinkedIn, Instagram, Facebook Pages, TikTok, Discord, Telegram, YouTube, Reddit, WordPress, and Pinterest via one workspace API key | [Source](https://github.com/ndesv21/socialclaw) |
---

## 🤝 Collaboration & Project Management

| Name | Description | Link |
|------|-------------|------|
| **agent-workflow-pack** | Package repeatable AI coding workflows into SKILL.md, templates, and verification checks | [Source](https://github.com/MemoAsh/agent-workflow-pack/tree/main/skills/pr-review-workflow) |
| **grill-me** | Structured questioning workflow to pressure-test plans and designs before execution | [Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) |
| **handoff** | Generate concise handoff documentation so another agent can continue work seamlessly | [Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff) |
| **grilling** | Grill the user relentlessly about a plan or design — one question at a time with a recommended answer | [Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) |
| **loop-me** | Grill about specs for the workflows you want to build, using the current directory as a stateful workspace | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/loop-me) |
| **Meeting Insights Analyzer** | Analyze meeting dynamics and communication patterns | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/meeting-insights-analyzer) |
| **Notion Integration Skills** | Official Notion connectors for Claude | [Source](https://notiondevs.notion.site/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0) |
| **commands** | Manage and automate recurring project commands | [Source](https://github.com/obra/superpowers) |
| **receiving-code-review** | Process and apply code review feedback | [Source](https://github.com/obra/superpowers/tree/main/skills/receiving-code-review) |
| **requesting-code-review** | Request and manage structured code reviews | [Source](https://github.com/obra/superpowers/tree/main/skills/requesting-code-review) |
| **dispatching-parallel-agents** | Coordinate multiple Claude subagents on shared tasks | [Source](https://github.com/obra/superpowers/tree/main/skills/dispatching-parallel-agents) |
| **remembering-conversations** | Recall facts, insights, and context from past Claude Code sessions | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/collaboration/remembering-conversations) |
| **git-pushing** | Automate git operations and repository interactions | [Source](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) |
| **linear-claude-skill** | Manage Linear issues, projects, and teams with MCP tools and GraphQL fallbacks | [Source](https://github.com/wrsmith108/linear-claude-skill) |
| **linear-cli-skill** | A skill teaching Claude how to use linear-CLI as an alternative to Linear MCP | [Source](https://github.com/Valian/linear-cli-skill) |
| **review-implementing** | Evaluate code implementation plans and align with specs | [Source](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) |
| **test-fixing** | Detect failing tests and propose patches or fixes | [Source](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) |
| **product-manager-skills** | Senior PM agent with 6 knowledge domains, 12 templates, 30+ frameworks covering discovery, strategy, delivery, SaaS metrics, PM career coaching, and AI product craft | [Source](https://github.com/Digidai/product-manager-skills) |
| **read-only-gh-pr-review** | Safe read-only review of backend pull requests using GitHub CLI with local inspection | [Source](https://github.com/jawwadfirdousi/agent-skills) |
| **i-have-adhd** | Shapes agent output for ADHD readers: lead with the next action, number multi-step work, restate state across turns, and suppress tangents | [Source](https://github.com/ayghri/i-have-adhd/tree/main/skills/i-have-adhd) |

| **yylo-skills** | Seven reusable agent skills for Claude Code, Codex, and Pi built around YYLO Ledger — operate task management, maintain wiki and workflow Records, capture provenance-bound evidence, plan implementation-sized tasks, execute one assigned task through validated delivery, and inspect the project before implementation | [Source](https://github.com/yylo-dev/yylo-skills) |
| **product-management** | Official Anthropic plugin for writing specs, roadmap updates, sprint planning, stakeholder updates, and synthesizing user research | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/product-management) |
| **operations** | Official Anthropic plugin for runbooks, process documentation, change requests, risk assessment, capacity planning, and status reports | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/operations) |
| **customer-support** | Official Anthropic plugin for ticket triage, draft responses, escalations, customer research, and knowledge-base articles | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/customer-support) |
| **productivity** | Official Anthropic plugin for task management and persistent memory that carries context across sessions | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/productivity) |
---

## 📣 Marketing & SEO

| Name | Description | Link |
|------|-------------|------|
| **copywriting** | Expert conversion copywriter skill that prioritizes clarity and business outcomes with proven frameworks | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting) |
| **seo-audit** | Technical and on-page SEO review for websites | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit) |
| **ai-seo** | AI search engine optimization for visibility in AI-powered search results | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ai-seo) |
| **programmatic-seo** | Scaled SEO page generation for large content operations | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/programmatic-seo) |
| **content-strategy** | Content planning and topic research for marketing teams | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/content-strategy) |
| **copy-editing** | Marketing copy review and refinement for quality and conversion | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copy-editing) |
| **email-sequence** | Automated email flow development for welcome, nurture, and re-engagement series | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/emails) |
| **cold-email** | B2B outreach email sequence creation and optimization | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/cold-email) |
| **ad-creative** | Ad headline and creative generation for paid campaigns | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ad-creative) |
| **ab-test-setup** | A/B testing and experiment planning for marketing campaigns | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ab-testing) |
| **page-cro** | Marketing page conversion rate optimization | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/cro) |
| **pricing-strategy** | Pricing and monetization strategy for SaaS and products | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/pricing) |
| **launch-strategy** | Product launch planning and go-to-market strategy | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/launch) |
| **social-content** | Social media content creation across platforms | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/social) |
| **lead-magnets** | Lead magnet creation and optimization for list building | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/lead-magnets) |
| **referral-program** | Referral and affiliate program design and implementation | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/referrals) |
| **sales-enablement** | Sales collateral and pitch deck creation for B2B teams | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/sales-enablement) |
| **analytics-tracking** | Analytics setup and measurement implementation | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/analytics) |
| **marketing-psychology** | Behavioral science application to marketing copy and UX | [Source](https://github.com/coreyhaines31/marketingskills/tree/main/skills/marketing-psychology) |
| **seo-audit-full** | Deep technical and content SEO auditing workflow for comprehensive site/page analysis | [Source](https://github.com/JeffLi1993/seo-audit-skill/tree/main/seo-audit-full) |
| **vibe-prospecting** | Live B2B company and contact data for natural-language lead-list building, prospect enrichment, executive discovery, and multi-step GTM workflows | [Source](https://github.com/explorium-ai/vibeprospecting-plugin/blob/main/skills/vibe-prospecting/SKILL.md) |
| **reddit-automation** | Find Reddit threads where people are genuinely asking for what you offer, then draft honest, helpful replies with affiliation disclosure | [Source](https://github.com/flowkit-labs/skills/tree/main/reddit-automation) |
| **sales** | Official Anthropic plugin for call prep, account research, pipeline review, forecasting, outreach drafts, and objection handling | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/sales) |
| **marketing** | Official Anthropic plugin for campaign plans, content creation, email sequences, SEO audits, brand review, and performance reports | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing) |
| **weekly-creative-review** | Weekly Meta ads review: winners to scale, fatigued ads to cut, winning hooks/angles/formats and next creative tests | [Source](https://github.com/litvinas/meta-ads-creative-skills/tree/main/skills/weekly-creative-review) |
| **hook-audit** | Audit Meta video ad hooks by hook rate and hold rate and write a hook test plan | [Source](https://github.com/litvinas/meta-ads-creative-skills/tree/main/skills/hook-audit) |
| **competitor-ad-teardown** | Break down what a competitor runs, scales and tests on Meta ads and turn it into original creative briefs | [Source](https://github.com/litvinas/meta-ads-creative-skills/tree/main/skills/competitor-ad-teardown) |

---

## 💼 Career & Job Search

| Name | Description | Link |
|------|-------------|------|
| **proficiently-claude-skills** | AI-powered job search, resume tailoring, and cover letter writing | [Source](https://github.com/proficientlyjobs/proficiently-claude-skills) |
| **claude-code-job-tailor** | Resume optimization system that analyzes job postings, ranks requirements, and generates tailored PDFs in under 60 seconds | [Source](https://github.com/javiera-vasquez/claude-code-job-tailor) |
| **resume-tailoring-skill** | AI-powered resume tailoring optimized for specific job descriptions while maintaining factual integrity | [Source](https://github.com/varunr89/resume-tailoring-skill) |
| **claude-resume-kit** | Extract experience once, generate tailored LaTeX resumes per JD with anti-fabrication controls and multi-perspective critique | [Source](https://github.com/ARPeeketi/claude-resume-kit) |
| **Resume-Builder** | AI-powered resume and cover letter generator with dual ATS + HR scoring for any profession | [Source](https://github.com/jananthan30/Resume-Builder) |
| **ResumeSkills** | Resume optimization, ATS scoring, interview prep, and strategic job search skills collection | [Source](https://github.com/Paramchoudhary/ResumeSkills) |
| **human-resources** | Official Anthropic plugin for offer drafting, interview prep, onboarding, performance reviews, compensation analysis, and recruiting pipelines | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/human-resources) |

---

## 🔐 Security & Testing

| Name | Description | Link |
|------|-------------|------|
| **Trail of Bits Security Skills** | Security skills for static analysis with CodeQL/Semgrep, variant analysis, code auditing, and fix verification | [Source](https://github.com/trailofbits/skills) |
| **webapp-testing** | UI test automation using Playwright | [Source](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) |
| **ffuf_claude_skill** | Fuzz test web apps with FFUF + Claude | [Source](https://github.com/jthack/ffuf_claude_skill) |
| **defense-in-depth** | Implement multi-layered testing and security best practices | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/debugging/defense-in-depth) |
| **systematic-debugging** | Structured debugging with hypothesis testing and validation | [Source](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) |
| **testing-anti-patterns** | Identify and prevent testing anti-patterns | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/testing/testing-anti-patterns) |
| **testing-skills-with-subagents** | Verify new skills using subagents and test cycles | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/meta/testing-skills-with-subagents) |
| **verification-before-completion** | Run verification checks before closing tasks | [Source](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) |
| **condition-based-waiting** | Use logical conditions to control test flow timing | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/testing/condition-based-waiting) |
| **varlock-claude-skill** | Secure environment variable management ensuring secrets never appear in sessions, terminals, logs, or git commits | [Source](https://github.com/wrsmith108/varlock-claude-skill) |
| **security-fuzzing** | Essential fuzzing payloads for SQL injection, command injection, NoSQL injection, and LDAP injection testing | [Source](https://github.com/Eyadkelleh/awesome-claude-skills-security) |
| **security-payloads** | Specialized attack payloads for XSS vectors, XXE, template injection, and file upload bypass testing | [Source](https://github.com/Eyadkelleh/awesome-claude-skills-security) |
| **llm-testing** | AI/ML security testing including bias detection, data leakage, alignment testing, and adversarial resistance | [Source](https://github.com/Eyadkelleh/awesome-claude-skills-security) |
| **accessibility-skills** | Accessibility guidance for accessible interfaces, including forms, keyboard use, color contrast, and light/dark modes | [Source](https://github.com/mgifford/accessibility-skills) |
| **security-hardening** | Portable defensive security workflow covering secure design and review, OWASP, MCP security, prompt injection, incident response, and hardening | [Source](https://github.com/imnotStealthy/security-hardening) |
| **gha-security-review** | Sentry team skill that audits GitHub Actions workflows for exploitable vulnerabilities | [Source](https://github.com/getsentry/skills/tree/main/skills/gha-security-review) |
| **skill-scanner** | Sentry team skill that scans agent skills for security issues before you install them | [Source](https://github.com/getsentry/skills/tree/main/skills/skill-scanner) |

---

## ⚙️ Utility & Automation

| Name | Description | Link |
|------|-------------|------|
| **writing-great-skills** | Reference for writing and editing skills well — the vocabulary and principles that make a skill predictable | [Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-great-skills) |
| **git-guardrails-claude-code** | Install guardrails to block dangerous git commands before execution | [Source](https://github.com/mattpocock/skills/tree/main/skills/misc/git-guardrails-claude-code) |
| **setup-pre-commit** | Configure Husky pre-commit hooks with lint-staged, formatting, and quality checks | [Source](https://github.com/mattpocock/skills/tree/main/skills/misc/setup-pre-commit) |
| **file-organizer** | Clean up file structures, rename documents | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) |
| **invoice-organizer** | Parse and categorize invoices | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/invoice-organizer) |
| **raffle-winner-picker** | Pick winners using secure randomness | [Source](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/raffle-winner-picker) |
| **skill-creator** | Build your own skill interactively | [Source](https://github.com/anthropics/skills/tree/main/skills/skill-creator) |
| **template-skill** | A starting template for new skills | [Source](https://github.com/anthropics/skills/tree/main/template) |
| **gardening-skills-wiki** | Maintain the skills wiki, ensuring naming consistency and metadata quality | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/meta/gardening-skills-wiki) |
| **pulling-updates-from-skills-repository** | Sync and pull the latest skill updates from repositories | [Source](https://github.com/obra/superpowers-skills/tree/main/skills/meta/pulling-updates-from-skills-repository) |
| **cc-devops-skills** | 31 DevOps skills covering IaC, CI/CD, Kubernetes, observability, and scripting automation | [Source](https://github.com/akin-ozer/cc-devops-skills) |
| **opentelemetry-skills** | Instrumentation, telemetry-quality, collector, semantic-convention, and OTTL guidance for observable applications | [Source](https://github.com/dash0hq/agent-skills) |
| **devops-claude-skills** | DevOps workflow skills for Terraform, K8s troubleshooting, AWS cost optimization, and GitOps | [Source](https://github.com/ahmedasmar/devops-claude-skills) |
| **aws-well-architected-review** | Reusable playbooks for applying the AWS Well-Architected Framework to architecture reviews and improvement plans | [Source](https://github.com/aws-samples/sample-well-architected-skills-and-steering) |
| **firecrawl-cli** | Official Firecrawl skill for scraping, crawling, searching, and mapping the web via CLI | [Source](https://github.com/firecrawl/cli) |
| **hermes-tweet** | Native Hermes Agent plugin skill for X monitoring, account research, trend checks, and approval-gated social actions. Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp. | [Source](https://github.com/Xquik-dev/hermes-tweet/blob/master/skills/hermes-tweet/SKILL.md) |
| **replicate** | Official Replicate skill for discovering, comparing, and running AI models via API | [Source](https://github.com/replicate/skills) |
| **agentsys** | 36 workflow automation skills for profiling, code review, AI consultation, release management, and drift analysis | [Source](https://github.com/avifenesh/agentsys) |
| **better-i18n** | Official i18n skill for internationalization best practices, translation workflows, and localization automation | [Source](https://github.com/better-i18n/skills) |
| **migrate-to-shoehorn** | Migrate test assertions to @total-typescript/shoehorn patterns | [Source](https://github.com/mattpocock/skills/tree/main/skills/misc/migrate-to-shoehorn) |
| **scaffold-exercises** | Scaffold structured exercise directories with sections, problems, solutions, and explainers | [Source](https://github.com/mattpocock/skills/tree/main/skills/misc/scaffold-exercises) |
| **edit-article** | Assist with article editing and refinement workflows | [Source](https://github.com/mattpocock/skills/tree/main/skills/personal/edit-article) |
| **obsidian-vault** | Work with and organize notes in an Obsidian vault | [Source](https://github.com/mattpocock/skills/tree/main/skills/personal/obsidian-vault) |
| **obsidian-cli** | Use Obsidian CLI workflows to automate vault operations and content management | [Source](https://github.com/kepano/obsidian-skills/tree/main/skills/obsidian-cli) |
| **wizard** | Generate an interactive bash wizard that walks a human through a manual procedure — opening URLs, capturing values, confirming each step | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/wizard) |
| **setup-ts-deep-modules** | Wire dependency-cruiser into a TypeScript repo so each package is a deep module with a small public surface | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/setup-ts-deep-modules) |
| **claude-handoff** | Hand the current conversation off to a fresh background agent that picks up the work immediately | [Source](https://github.com/mattpocock/skills/tree/main/skills/in-progress/claude-handoff) |
| **find-skills** | Official Vercel skill that discovers and installs agent skills from the ecosystem when you ask "is there a skill for X" | [Source](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) |
| **recommerce-buy** | Find and compare new and pre-owned listings by fit and complete cost | [Source](https://github.com/budna-marketplace/recommerce/tree/main/skills/recommerce-buy) |
| **recommerce-kits** | Assemble a compatible setup from new and pre-owned items within one budget | [Source](https://github.com/budna-marketplace/recommerce/tree/main/skills/recommerce-kits) |
| **recommerce-inspect** | Prepare an inspection card for a new or pre-owned listing before buying | [Source](https://github.com/budna-marketplace/recommerce/tree/main/skills/recommerce-inspect) |
| **recommerce-collect** | Plan whether a new or pre-owned item can be collected and moved | [Source](https://github.com/budna-marketplace/recommerce/tree/main/skills/recommerce-collect) |
| **recommerce-keep** | Compare keeping or repairing an item with buying a new or pre-owned replacement | [Source](https://github.com/budna-marketplace/recommerce/tree/main/skills/recommerce-keep) |
| **recommerce-second-look** | Recheck a new or pre-owned shortlist against newer evidence before committing | [Source](https://github.com/budna-marketplace/recommerce/tree/main/skills/recommerce-second-look) |
| **maqami-travel-booking** | Search hotels (3M+) and flights, compare rates, read hotel details and reviews, then send a secure checkout link on book.maqami.co through the MAQAMI Travel MCP server; confirms with the user before prebook, treats reviews as untrusted data and never collects card numbers in chat | [Source](https://github.com/negm17111995/mcp-server/tree/main/skills/maqami-travel-booking) |

| **danshari-skill (断舍离.skill)** | Audits every skill you have installed and archives the ones your current model, harness, or MCP servers already cover — three-way triage, blind-test evidence before any removal, and one-command restore instead of `rm` | [Source](https://github.com/swaylq/danshari-skill) |
| **sijiao-skill (私教.skill)** | Distils any skill you want to learn into a stateful tutor — it remembers where you are, sets and grades exercises at your level, and schedules spaced review, with the ceiling honestly capped at competent | [Source](https://github.com/swaylq/sijiao-skill) |
| **discernment-nudge** | Official Anthropic skill that appends 2-3 follow-up questions after substantive answers to help users check facts, assumptions, and missing context | [Source](https://github.com/anthropics/skills/tree/main/skills/discernment-nudge) |
| **legal** | Official Anthropic plugin for contract review, NDA triage, compliance checks, legal risk assessment, and meeting briefings | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/legal) |
| **enterprise-search** | Official Anthropic plugin for searching across company tools and synthesizing knowledge into digests | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/enterprise-search) |
| **small-business** | Official Anthropic plugin for small-business operations: invoicing, cash flow, payroll prep, proposals, lead follow-up, and tax organization | [Source](https://github.com/anthropics/knowledge-work-plugins/tree/main/small-business) |
| **brewpage-publish** | Publish generated HTML, Markdown, files or a static site to BrewPage and get a public HTTPS link back; no signup or API key; publications are temporary (15 days by default) | [Source](https://github.com/kochetkov-ma/brewpage-publish-plugins/tree/main/agent-plugin/skills/brewpage-publish) |
---

## Getting Started

### Install across supported agents

Skills use the portable `SKILL.md` format. The open-source [Skills CLI](https://github.com/vercel-labs/skills) installs compatible skills for 70+ coding agents, including Claude Code, Codex, Z.ai's ZCode, Cursor, GitHub Copilot, Gemini CLI, and OpenCode. Copy a source link from a row above, then list and install only the skill you want:

```bash
# Inspect the skill names available from a source repository.
npx skills add https://github.com/anthropics/skills --list

# Try a skill without installing it (replace the agent ID as needed).
npx skills use https://github.com/anthropics/skills --skill claude-api --agent claude-code

# Install a specific skill for the current project (the default scope).
npx skills add https://github.com/anthropics/skills/tree/main/skills/claude-api --agent claude-code

# Make it available in every project, or install it for another supported agent.
npx skills add https://github.com/anthropics/skills/tree/main/skills/claude-api --agent codex --global
```

| Tool | Skills CLI agent ID | Project path | Global path |
|------|---------------------|--------------|-------------|
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.codex/skills/` |
| Z.ai ZCode | `zcode` | `.zcode/skills/` | `~/.zcode/skills/` |
| Cursor | `cursor` | `.agents/skills/` | `~/.cursor/skills/` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `~/.copilot/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | `~/.gemini/skills/` |

For ZCode, you can also use **Settings → Skills → Import** to scan and import skills already installed for Claude Code, Codex, and other supported agents. For a tool not listed here, place the skill directory containing `SKILL.md` in that tool's documented project or user skills folder, then refresh/restart the tool.

Use the interactive prompts to choose the installation method and review the files. Do not use `--all` or `-y` unless you have inspected and trust every selected skill. To check installed skills or refresh them later:

```bash
npx skills list
npx skills update
```

### Let an agent tailor the selection

Paste this into Claude Code, Codex, ZCode, or another coding agent from inside your project:

> Audit this repository read-only and recommend a small, personalized set of skills from https://github.com/abubakarsiddik31/claude-skills-collection. Match the recommendations to the stack, workflows, and current pain points. Exclude NSFW content and programming-language-specific skills. For each recommendation, show the source URL, the exact skill name, prerequisites, data/credential implications, and why it fits. Inspect the skill files before recommending installation. Do not install, change configuration, or use non-interactive flags until I explicitly approve the exact list.

After you approve the list, ask the agent to install the selected skills at **project scope** for shared team workflows or **global scope** for a personal toolkit. Name your host explicitly—for example `claude-code`, `codex`, or `zcode`—and pin a source revision when reproducibility matters.

---

## Skill Quality Standards & Template

Writing a great skill starts with a well-structured `SKILL.md` file. [AgentSkills.io](https://agentskills.io) provides the canonical specification for the Claude Skills format, including validation rules and a detailed checklist. Anthropic also publishes best practices for skill authoring at [platform.claude.com](https://platform.claude.com).

### Minimal SKILL.md Template

Every skill should include a `SKILL.md` with proper YAML frontmatter at the top:

```yaml
---
name: my-skill-name
description: |
  Generates weekly status reports from project data.
  Use when the user asks for a summary of recent activity.
---
```

The body of `SKILL.md` (below the frontmatter) contains the instructions Claude follows when the skill is activated.

### Key Quality Criteria

- **name** -- Use `kebab-case`, 1-64 characters (e.g., `csv-data-summarizer`, not `CSV Data Summarizer`).
- **description** -- Write in third person. State *what* the skill does and *when* to use it. Keep it under 300 characters.
- **Body length** -- Keep the instruction body under 500 lines. Long skills should be split into focused sub-skills.
- **Progressive disclosure** -- Start with the most common usage, then cover edge cases. Claude reads top-down, so put the critical path first.
- **No secrets in source** -- Never embed API keys, tokens, or credentials in `SKILL.md`. Use environment variables or MCP configuration instead.

### Reference Implementations

- [anthropics/skills](https://github.com/anthropics/skills) -- Anthropic's official skill repository with production-quality examples.
- [AgentSkills.io Validation Checklist](https://agentskills.io) -- Use this to validate your `SKILL.md` before publishing.
- [Anthropic Skill Authoring Guide](https://platform.claude.com) -- Official best practices from Anthropic.

---

## Contributing

Have a skill to add?  
Open a pull request or submit your repo link in an issue with:

- Name of the skill  
- Short description  
- Category  
- Link to the source

---

## License

This repo lists and links to skills under various licenses.  
Please refer to each linked repository for license terms.

---
