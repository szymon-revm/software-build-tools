# Working standards

These standards apply to every software-build-tools command. Where the project's own CLAUDE.md sets a different rule, the project's CLAUDE.md wins.

## Missing skills or agents

The commands name skills from the superpowers plugin and the code-simplifier agent. Both are installed with this plugin. If a named skill or agent is still not available, carry out that step directly to the same standard, say once which skill was missing, and continue. Never stop a build because a skill is missing.

## Which command fits the task

| Level | Typical task | Command |
|---|---|---|
| 1 | Run the existing tests | run-tests |
| 1-2 | Bug fix, small change, one or two files, quick script | quick-build |
| 3 | A feature or screen across several files | standard-build, add-feature, implement-tests |
| 4-5 | New project, major feature, redesign | full-production-build |

If the task clearly does not fit the command that was run, say so in one line and suggest the better command before starting.

At every level:

- Load a skill only when its job is part of the task. Never load several design skills "just in case".
- Read only the files you need, and search before opening large files.
- Do not re-read files you have just written or restate the plan in full.
- Keep replies short: what changed and why, not a recap of the steps.

## Design skills

Use these only if they are installed, chosen by the job, one at a time:

- ui-ux-pro-max: design system, accessibility, colour, typography, charts. For new UI or design-system decisions, not small tweaks.
- impeccable: app UI, dashboards, components, native screens, and review or refinement (critique, audit, polish, harden, clarify, adapt).
- shadcn: SaaS products, dashboards and form-heavy React apps. Add components through its CLI. Initialise with `--preset b6tOz2I0x` unless told otherwise.
- design-taste-frontend: marketing sites and landing pages only, at level 3 or above.
- frontend-design: visual direction for a new UI with no set brand.

## Stack

- Frontend: React with TypeScript, never plain JavaScript. shadcn for SaaS, dashboards and form-heavy apps. Axios for calls to backend services.
- Backend: Node.js with TypeScript by default. Python only when asked.
- Write code a moderately experienced developer can read and extend. Clear over clever.

## Principles

- DRY, but do not abstract early: extract on the third repeat, or sooner when the logic is non-trivial.
- KISS: the simplest solution that works. No layers, patterns or configuration for needs that do not exist yet.
- Follow SOLID, separation of concerns, composition over inheritance, loose coupling, and program to interfaces.
- Pass dependencies in through constructors, parameters, props or React context.
- Classes for business logic, services, data access and Python modules. Function components and hooks for React UI, with hooks calling those classes.
- React: components render, hooks manage state and side effects, services hold business logic and API calls.

## Backend architecture

Scale this to the project and skip it for small scripts.

- Repository pattern: routes or controllers, then services, then repositories, then the data source. Each layer calls only the one below it.
- Repositories: one per entity, behind an interface (for example `IInvoiceRepository`), returning domain types, never raw rows or ORM objects. No business logic. No database or external API calls outside a repository.
- Services: business logic, with repositories injected through the constructor.
- Controllers: validate input, call a service, return the response.

## Naming

- TypeScript: camelCase by default. PascalCase for classes, interfaces, types, enums and React components (the file name matches the component). UPPER_SNAKE_CASE only for true runtime constants. Hooks start with "use". Booleans read as questions (`isLoading`).
- Python: PEP 8.
- Descriptive names, no unexplained abbreviations.

## Comments

Use sparingly: only for why a decision was made, business rules, workarounds and non-obvious edge cases. Doc comments on public functions and classes whose purpose is not obvious. No commented-out code.

## Implementation

- TypeScript strict mode, no `any`, typed props and return values, shared types in one place.
- React: one component per file, state kept local, derived values instead of duplicated state, reusable logic in custom hooks.
- Group files by feature, keep them short, leave no dead code.
- Follow the project's styling approach. Design tokens instead of hard-coded values. Inline styles only for dynamic values.
- Accessibility: semantic HTML, a label on every input, visible focus, contrast of at least 4.5:1.
- Handle loading, empty and error states for every data call. Never hide errors.
- Python: type hints, small functions, a short note on how to run it.
- Ask before adding a dependency.

## Done means

It builds, type-checks, lints and passes its tests (for quick-build, only the checks affected by the change). Then explain in plain English what changed and why.

## HubSpot

Apply this section only when the build touches HubSpot. HubSpot changes its APIs, features and limits often, so never rely on built-in knowledge of HubSpot.

- Before writing or advising on anything HubSpot (APIs, endpoints, scopes, properties, workflows, UI extensions, CMS, CLI, rate limits), look it up first with the HubSpotDev MCP search-docs tool, then fetch-doc on the relevant pages.
- If that MCP is unavailable, fetch from developers.hubspot.com (index: https://developers.hubspot.com/docs/llms.txt, pages are also served as .md) or knowledge.hubspot.com for product features.
- Prefer the newest API version the docs show (date-based versions such as 2026-03 over legacy v1 to v4 where both exist). Flag anything the docs mark as deprecated or sunsetting.
- For live account data (records, properties, owners), use the HubSpot connector, not memory or guesses.
- Mention which doc page an answer is based on.
- Use "property", never "field", for HubSpot.
