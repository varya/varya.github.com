---
title: AI-Driven Frontend Architecture for Best Kept Secret
subTitle: Production-ready interfaces, even from vibe coding
date: 2027-01-31
description: >
  Ongoing engagement (November 2026 – January 2027). Building the frontend
  architecture that lets a small team ship UI with coding agents without
  losing brand consistency or reviewability: agent-facing documentation, a
  tokenized component kit, a shared Storybook catalog, and CI checks that
  catch drift automatically.
---

<BorderedTable bodyFont>

| | |
| --- | --- |
| **Company** | [Best Kept Secret](https://www.bestkeptsecretaudio.com) |
| **Industry** | Consumer audio, subscription |
| **Year** | November 2026 – January 2027 (ongoing) |
| **Role** | Frontend Architect (AI-driven frontend architecture and design system) |
| **Team** | Me, working with the product owner, who signs off design decisions, and the in-house engineers |
| **Stack** | Next.js 15, React, TypeScript, Tailwind CSS 4, design tokens (W3C DTCG format), Storybook 10, Vitest, Playwright, GitHub Actions, Claude Code, BMad Method (`bmad-loop`), Martian Explainer, agent instructions and docs in Markdown and MDX |

</BorderedTable>

> **This project is ongoing.** It started in November 2026 and runs until the end of January 2027. This page covers the architecture and outcomes at the turn of the year; the roadmap section outlines what comes next.

## My role

I joined Best Kept Secret as a solo frontend architect. Their small in-house team moves fast: AI coding agents write most of the codebase, and a large share of the UI is vibe coded from short prompts. The end goal of this engagement is to let product people translate their product decisions into design and frontend changes without compromising code quality or user experience. What comes out of a prompt should be consistent with the brand, assembled from shared building blocks, covered by tests, and small enough for engineers to review between features.

Doing that takes an operating environment around the agent. The design system (tokens, components, layouts, and a catalog) gives the agent approved building blocks, while repository instructions define the workflow order and automated checks catch drift before a human opens a pull request.

I own the architecture, roadmap, and delivery. The product owner signs off on anything that changes how the product looks, and the in-house engineers review my pull requests while continuing to ship product features in the same repository.

## Executive summary

Best Kept Secret is a consumer subscription audio product with two customer-facing apps (a marketing site and a listening app) and over 90% of its traffic on mobile. When I joined, an agent asked to build a new screen had no structured foundation to pull from. It copied nearby pages, inlined raw style values, and occasionally invented duplicate controls. Those changes shipped quickly, yet each one increased visual drift and left human reviewers doing all the quality control by hand.

Two months in, prompts run against a structured frontend system:

- **Agent-facing documentation.** A single repository entry file routes every visual change through a clear order (token, component, pattern, page), backed by single-owner guides with Don't / Do examples and component status pages showing what is ready and what still needs work.
- **A shared, tokenized UI kit.** 40 components across seven groups, 5 layout primitives, and 13 icons built on a three-tier token system supporting light and dark themes, extracted from both apps with zero unplanned visual changes.
- **One Storybook catalog across both apps**, organized in the same order a visual change should be built: Tokens, Icons, Components, Layouts, and Patterns.
- **Automated checks against drift.** CI tests fail whenever documentation, Storybook pages, and production code disagree, keeping the context agents read accurate.

<BrowserWindow>

![The shared Storybook: Tokens, Icons, Components by group, Layouts, and Patterns in the sidebar](images/storybook-introduction.png)

</BrowserWindow>

I also run my own delivery through a structured agent workflow using the [BMad Method](https://docs.bmad-method.org/): I write the specs, set the dependency order, and run the acceptance gates, while an automated agent loop implements and cross-reviews stories in between.

## Context — what I walked into

- **Agents working without boundaries.** Coding agents edited application pages directly because nothing specified which controls to reuse, which brand styles existed, or where shared UI code belonged.
- **Misleading documentation.** Several docs still reflected an older pre-monorepo folder structure, causing agents to generate files in obsolete directories. Humans tend to ignore stale docs; agents follow them.
- **Fragmented styling and duplicate components.** Shared styling consisted of five colors and three font stacks, while typography, spacing, radii, and shadows lived as raw values inside individual components. Overlapping implementations handled the same interactions, including controls that accepted arbitrary styling classes from callers.
- **No catalog or automated visual verification.** Without Storybook, explicit component contracts, or screenshot testing, judging a vibe-coded UI change meant running the app and inspecting screens manually.

None of this stopped the team from shipping features, yet it made AI output unpredictable and pushed the entire burden of visual quality onto code reviewers.

## How I organize the work

### A maturity roadmap, one level at a time

To sequence the modernization and align stakeholders on progress, I framed the target as a seven-level readiness ladder for AI-assisted UI. At kick-off, the codebase sat between level 1 and level 2.

| Level | Name | What is true |
| --- | --- | --- |
| 1 | Ad hoc | Values live in the component that uses them |
| 2 | Shared fragments | Some tokens and components are shared; nothing enforces it |
| 3 | Tokenized kit | One documented token source; kit components read it |
| 4 | Documented components | Every kit component has a Storybook page, tests, and a plan |
| 5 | Patterns | Storybook shows how components are combined on real pages |
| 6 | Agent-readable | Agents read the kit through contracts, not by searching code |
| 7 | Guarded delivery | A bad UI change fails a check before a person reviews it |

Skipping levels backfires with AI workflows: pointing agents at a half-standardized catalog accelerates the spread of legacy inconsistencies. We progressed in sequence (inventory, tokens, component catalog, patterns, and next, machine-readable contracts and guarded CI delivery), expanding the agent documentation at each step as new building blocks became ready.

### Operating rules for safe incremental refactoring

Refactoring a live frontend while a product team ships features every day requires strict guardrails. Five rules govern every change:

- **Capture shipped values first.** Tokenization records what is already in production, keeping refactoring separate from visual redesign so migrations stay predictable and preserve product-owner trust.
- **Extract only the visual shell.** Components move into the shared kit with minimal structural change; data fetching, authentication, and analytics stay inside the product apps.
- **Require a story for every kit component.** Anything without a Storybook page and tests stays outside the shared kit.
- **Make remaining debt visible.** Each component page documents raw values that still need tokenization or design decisions, giving future sessions a clear next step.
- **Verify mobile-first.** Because over 90% of users are on mobile, stories default to a phone viewport and automated visual checks run at 375px before desktop (1280px).

### Spec-driven delivery with the BMad Method

I apply a practice I call **ultra-defined components**, closely related to spec-driven development: writing expected behavior, edge cases, and a plain-language test plan before any implementation starts (described in [Define your rock-solid design system components](https://bridge-the-gap.dev/blog/design-system-define-components/)). When coding agents read the same specs as humans, upfront clarity determines output quality.

Throughout this engagement, I ran delivery on the [BMad Method](https://docs.bmad-method.org/) paired with its deterministic orchestrator ([`bmad-loop`](https://github.com/bmad-code-org/bmad-loop)). Unstructured chat prompts suffer from context drift across sessions, with agents filling gaps through silent assumptions. BMad prevents that by structuring AI work like a lightweight agile team inside the repository and splitting planning from execution. Planning produces version-controlled Markdown artifacts (a PRD, architecture notes, epics, and self-contained story files with explicit acceptance criteria, touched-file boundaries, and test expectations). Execution then hands one bounded story at a time to a fresh agent session with no leftover chat history, so every build relies strictly on written repository context.

The delivery loop runs in five stages:

1. **Plan.** I select the next epics from the roadmap and draft scope, current codebase state, candidate stories, and explicit exclusions.
2. **Interview and spec.** An agent interrogates the draft against existing docs and source files, proposing concrete answers to open questions until we have a tight written spec and updated glossary.
3. **Backlog generation.** BMad translates the finished spec into a PRD, architecture notes, epics, and story files on a sprint board in one short session.
4. **Autonomous build and cross-review.** `bmad-loop` works through one story at a time in its own git worktree: test-first implementation, verification, independent code review in a fresh session using a different model than the author, re-verification, and a clean commit. If a story hits an intent gap, failing check, or missing permission, the orchestrator escalates and pauses for human input.
5. **Human acceptance gate and aspect-based review.** At each epic boundary, the loop pauses automatically. To review multi-story diffs thoroughly without skimming raw git output, I use [Martian Explainer](https://github.com/evilmartians/martian-explainer), a local browser review UI that groups agent changes by aspect, surfaces the agent's reasoning and doubts behind each choice, provides line-by-line explanations for potential side effects, and sends review feedback straight back to the agent to apply. I also inspect Storybook and both live apps, run the full verification suite, and hold a retrospective with an explicit verdict (accepted, or accepted with tracked open items).

<BorderedImage>

![BMad orchestrator terminal dashboard (bmad-loop TUI) showing runs, expanded sprint epics and stories, the deferred-work ledger, per-story build/review status, and attention events including epic boundary pauses and an escalation](images/bmad-tui-dashboard.png)

</BorderedImage>

The `bmad-loop` terminal dashboard keeps autonomous execution transparent and auditable: every run shows sprint progress by epic, per-story dev and review passes, commits, token budgets, deferred items, and attention logs where the loop paused for human judgment. My time stays concentrated on planning, spec alignment, and acceptance gates, allowing a solo architect to move through a sprint-sized backlog in a couple of days.

Three mechanisms keep that loop reliable:

- **A deferred-work ledger.** Whenever an agent spots something out of scope (a raw style value, a test gap, a rule contradiction), it logs the item so the PR stays focused. Over 100 entries have been captured so far and triaged at epic gates into future stories or documented closures.
- **Repository-resident context.** Because every story runs in a fresh session with no planning memory, all architectural rules live in versioned repository files that update in the same pull request as code.
- **Human sign-off on quality.** An agent's completed build stays provisional until I verify it. Visual regression baselines update only after human approval so an agent can never silently overwrite a failing screenshot.

## Documentation built for coding agents

Human teammates pick up unwritten conventions in Slack threads and code reviews. Coding agents rely on what they read at the start of a session and treat every written instruction as truth. I treated repository documentation as a core product surface designed for agents and developers working side by side.

### Structure that guides agent behavior

- **One entry point defining the order of change.** The repository instructions (`CLAUDE.md`) direct any UI task through five layers: token, component, layout or pattern, section or view, and finally the app page. Each layer links to the single doc that owns it, anchored by one rule with wide impact: any new visual piece enters the shared kit as a visual shell, even when only one app uses it today.
- **Single ownership per rule.** Each convention is written in one authoritative file and linked everywhere else, avoiding conflicting guidance across drifting docs.
- **Don't / Do code pairs.** Short wrong-vs-right examples accompany rules that agents commonly violate; concrete pairs produce far more consistent code than prose guidelines.
- **Development plans beside every component and group.** Each Storybook component and group includes a status page tracking what is tokenized, what remains raw and why, which app files consume each variant, and which files are next to migrate. Humans read it as a roadmap; agents use it to pick up well-scoped tasks without guesswork.
- **Checklists for recurring workflows.** Explicit guides for adding a kit component and updating docs align the agent's definition of complete (folder placement, token map, stories, tests, status plan, exports) with mine.
- **Current state separated from plans.** App architecture and API docs describe only what exists in code today, while roadmaps and research live in separate folders so agents never build against unshipped ideas.
- **Version-pinned library docs.** Instructions link directly to documentation matching the exact installed versions of key libraries so agents check current APIs from source docs.

### Designing for human and agent readers together

Every kit documentation page is checked against both audiences:

- **Agents** read source code and text without seeing rendered pixels, so docs reference exact export names and state in words anything conveyed visually (such as scope badges carrying text labels alongside colors).
- **Developers** need zero translation from docs to working code, so references like the icon gallery display paste-ready component usage.
- **Both** depend on stable naming, maintained through a shared glossary settled before new terms enter any guide.

### Keeping docs synced at AI speed

Documentation moves through the same pipeline as code, combining automated generation with structured review:

1. **Settle vocabulary early.** Terms and long-lived architectural choices are locked into a glossary and short decision records during spec interviews before any doc uses them.
2. **Require doc updates inside the story.** A pull request stays open until affected documentation updates alongside the code, and the reviewing model checks factual claims in the docs directly against source files.
3. **Generate whatever can be derived from code.** Prop tables come from TypeScript types and JSDoc comments; color token tables come from component token maps; icon galleries and pattern usage lists are built directly from the codebase.
4. **Test hand-written docs in CI.** Automated checks fail on broken file references or mismatched component import inventories, and manual snapshot docs record their last verified date.
5. **Fix the instruction whenever an agent slips.** Most agent mistakes stem from a missing, ambiguous, or duplicated rule. Updating the doc or workflow guide prevents the mistake from repeating in future sessions.
6. **Audit docs across each epic.** Retrospectives review new docs against older ones to catch contradictions and broken examples before sign-off.

## The foundation agents build with

### Three-tier tokens built for incremental rollout

Design tokens live in one module using the W3C DTCG format, split into three layers:

- **Global tokens** hold raw palette and scale values.
- **Semantic tokens** express design intent (such as brand, surface, or action roles) and map to different global values per theme.
- **Component token maps** sit at the top of each component file, binding every visual part and interaction state to semantic tokens.

A build step compiles this source into the shared theme stylesheet loaded by both apps, and Tailwind exposes each token as utility classes. Keeping legacy class names working as aliases during migration allowed us to tokenize components incrementally without pausing feature delivery or sweeping through untouched product pages.

<BrowserWindow>

![The Colors page in Storybook: each Global color with its value, CSS variable, and the classes it produces](images/tokens-colors.png)

</BrowserWindow>

Taking inventory of both live apps grew the shared system from five colors to 62 global and 66 semantic colors, plus radius and shadow scales. Documenting existing values first turned hidden CSS sprawl into a named, auditable baseline.

### One shared catalog across multiple apps

Both the marketing site and the listening app share a single Storybook that runs without backend dependencies or user accounts, making it immediately accessible to engineers, designers, and coding agents.

<BrowserWindow>

![A component Docs page: the ButtonCTA story, its props, and usage badges in the sidebar](images/storybook-buttoncta.png)

</BrowserWindow>

Targeted customizations turn Storybook from a passive demo viewer into an active governance tool:

- **App-scope badges in the sidebar** label every component as Marketing, User, or Common so engineers and agents know the blast radius of any change upfront.
- **Embedded development plans** sit beside each component and group.
- **A Light / Dark toolbar toggle** applies the exact same theme attribute used in production so stories and docs reflect real themed values.
- **Enforced folder alignment** keeps source directories identical to the Storybook sidebar hierarchy, backed by a CI check.
- **A consolidated icon gallery** replaces per-icon pages with a single searchable view listing each icon's scope and which kit components render it.

<BrowserWindow>

![The icon gallery: every icon with its usage badge and the kit components that draw it](images/storybook-icons.png)

</BrowserWindow>

### Auto-generated color tables that expose open design decisions

Hand-written color documentation goes stale within weeks. To eliminate manual upkeep, every component's Docs page renders a **Color tokens** table generated directly from its component token map, showing each part, CSS property, state, semantic token, resolved global token, and live swatch. Switching the toolbar between Light and Dark updates the table automatically.

<ScreenshotGrid images={[
  {
    src: require('./images/color-tokens-table-light.png').default,
    title: 'Light',
    alt: 'Color tokens table for ButtonCTA in light: component part, property, state, Semantic token, Global token, and value',
  },
  {
    src: require('./images/color-tokens-table-dark.png').default,
    title: 'Dark',
    alt: 'The same table in dark: the Semantic names stay, the Global tokens and values change',
  },
]} />

Whenever an existing component still bypasses the token layers, the table flags that entry as `raw` without auto-unifying it. If two apps ship slightly different shades for the same role, the table makes both values visible so the product owner can decide whether to unify them as a separate design step. A test runs every class across all component token maps through the same parser and fails on unrecognized values, ensuring the table stays complete.

### Incremental component extraction with zero unplanned visual drift

Forty components moved into the shared kit view by view across both apps, extracting only the visual shell while keeping business logic, authentication, and analytics in place.

Automated browser scripts verified visual parity before any local component was swapped out. Computed styles and screenshots were compared against the base commit at both mobile (375px) and desktop (1280px) viewports in light and dark themes (152 captures for a single core flow migration alone). The handful of intentional minor adjustments were documented explicitly per pull request.

### Style-free layout primitives

Five shared layout primitives standardize page widths, column grids, split media-and-text sections, horizontal scroll rows, and page framing across both apps under one strict constraint: **layouts control geometry only** (width, columns, gaps, and order), never color, typography, border radius, or shadows.

Capturing each app's existing layout presets side by side surfaced spacing and width discrepancies across products for the first time, turning future alignment into an intentional design decision. Automated browser measurements confirmed zero visual shift when live screens adopted the shared primitives.

### Dark theme as a low-risk token rollout

Because components read semantic tokens, introducing a dark theme for the listening app became a token-mapping exercise without rewriting components. I put the token architecture, prototypes, and automated visual checks in place so the product owner could steer visual direction and test the experience on mobile devices directly. That division of work is the end goal of the entire project: product people can translate product decisions into design and frontend without compromising code quality or user experience.

Strict scoping rules kept risk low:

- **Color tokens only**, with no layout, typography, copy, or behavior changes.
- **Exact light-mode regression locking**, comparing every touched component against pre-change screenshots on each run.
- **High-risk flows excluded**, leaving checkout and payment screens in light mode.
- **Feature-flagged rollout** with user-selectable theme preferences.

The initial phase covered the core user listening flows and states, protected by 142 automated screenshot tests across mobile and desktop viewports.

### Patterns showing how components compose

Individual component documentation leaves agents guessing when asked to assemble full screens. Patterns fill that gap one level up: story-only compositions (with no extra runtime wrappers) demonstrating how kit components combine on real production pages.

<BrowserWindow>

![A Pattern page: catalog search with active filters, with the app file that renders it named under "Rendered in"](images/storybook-pattern-catalog-search.png)

</BrowserWindow>

Each pattern lists the production files that render it, and CI fails if any referenced file is deleted or moved. The catalog structure is already prepared for the next two tiers above patterns: full-width sections and complete views.

<BrowserWindow>

![The Email signup Pattern: an email field and a submit button as the marketing footer renders them](images/storybook-pattern-email-signup.png)

</BrowserWindow>

### Automated guardrails against AI-speed drift

An outdated catalog loses trust quickly, and coding agents accelerate drift if conventions rely on memory. Automated checks enforce alignment wherever docs, Storybook, and code can diverge:

- Components placed outside their matching group folder fail tests.
- Stories that omit wiring their token map into the generated Docs page fail tests.
- Patterns referencing deleted or renamed app files fail tests.
- App architecture docs that disagree with actual kit imports in code fail CI.
- Layout primitives fail tests if they introduce colors, React hooks, or app-specific imports.
- Docs-only pull requests skip full CI unless a modified file is covered by documentation tests.
- Linting, type checks, and over 1,100 unit and Storybook tests run on every pull request.

## My contribution

As the sole architect embedded alongside a small product team, I owned both technical direction and day-to-day execution:

- **Architecture and roadmap:** the seven-level readiness model, UI change workflow, kit inclusion boundaries, three-tier token architecture, Storybook hierarchy, and clear scoping decisions (such as keeping the internal admin console isolated on its own tokens).
- **Agent-facing documentation system:** repository entry instructions, workflow guides, Don't / Do patterns, per-component development plans, and the CI tests keeping them accurate.
- **Agentic delivery process:** the spec-first method, BMad Method and `bmad-loop` workflow configuration, aspect-based human review with Martian Explainer, epic acceptance gates, deferred-work ledger, and automated before/after visual verification scripts.
- **Hands-on engineering and review:** the token build pipeline, customized Storybook and Docs components, auto-generated color tables, component and layout migrations, and the dark theme rollout. Coding agents drafted much of the code and documentation; I authored every spec and reviewed every line before it reached the team.
- **Review-friendly collaboration:** delivering small, clearly documented pull requests stating what changed, what stayed untouched, and which checks ran so in-house engineers could review smoothly alongside their own roadmap.

## Outcomes so far

- **Progressed from maturity level 1–2 to level 5** across both customer-facing apps in two months.
- **40 components, 5 layout primitives, 13 icons, and initial composition patterns** consolidated into one tested kit and Storybook catalog.
- **Predictable AI-assisted UI delivery:** prompts now route agents through existing tokens and kit components while keeping documentation updated in the same PR.
- **Zero unplanned visual regressions** across all component and layout migrations, backed by automated style and screenshot verification.
- **Dark theme delivered behind a feature flag** for the core product experience, guarded by 142 visual regression tests preserving pixel-identical light mode.
- **Self-verifying documentation and CI guardrails** backed by 1,100+ automated tests so system quality holds up at AI speed.
- **Scalable solo-architect operating loop** concentrating human focus on architecture, specs, and quality gates while agents execute well-defined stories.

## What comes next

The engagement runs through the end of January 2027. Remaining milestones on the roadmap:

- **Complete extraction of the remaining app surfaces** and roll out the shared layout primitives so Sections and Views enter the catalog.
- **Level 6 (agent-readable contracts):** publish structured component contracts (purpose, props, variants, and forbidden overrides) via Storybook MCP so agents query the kit directly and pause with a question when a needed component does not exist.
- **Level 7 (guarded delivery):** add CI visual snapshots across every story and a structured UI request template that constrains changes to small, story-backed pull requests.
- **Typography and spacing tokens** to standardize the final categories of raw style values, followed by applying the same readiness ladder to the internal admin console.

## Lessons so far

**Repository readiness matters more than prompt wording.** Vibe coding produces production-ready UI when the codebase provides clear building blocks, explicit workflow rules, and automated checks.

**Agents need tighter boundaries than human engineers.** Faced with two overlapping buttons, a human asks which one to use; an agent uses both and invents a third.

**Stale documentation actively breaks AI workflows.** Because agents follow repository files without skepticism, docs need to be generated from code wherever possible, verified by tests where hand-written, and updated inside the same pull request as code changes.

**Fix the rule behind every agent mistake.** When an agent produces the wrong output, the root cause is usually a missing, vague, or duplicated instruction. Updating the docs or workflow eliminates the whole class of error.

**Invest time upfront in the spec.** Running a structured interview against the live codebase before writing code surfaces ambiguity early and keeps autonomous implementation loops running smoothly.

**Use a different model for code review.** Reviewing generated code in a fresh session with a separate model catches assumptions the authoring model overlooks, making final human review faster and more focused.

**Keep open design decisions visible during refactors.** Flagging visual inconsistencies in the catalog keeps engineering migrations safe and leaves visual choices with the product owner.
