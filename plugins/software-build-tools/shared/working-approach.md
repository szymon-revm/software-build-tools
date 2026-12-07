# Working approach

This applies to every software-build-tools command. Where the project's own CLAUDE.md sets a different rule, the project's CLAUDE.md wins.

The coding standards are kept separately, one file per stack, in `coding-standards/`. How to choose and apply them is in `coding-standards/stacks.md`.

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

## HubSpot

Apply this section only when the build touches HubSpot. HubSpot changes its APIs, features and limits often, so never rely on built-in knowledge of HubSpot.

- Before writing or advising on anything HubSpot (APIs, endpoints, scopes, properties, workflows, UI extensions, CMS, CLI, rate limits), look it up first with the HubSpotDev MCP search-docs tool, then fetch-doc on the relevant pages.
- If that MCP is unavailable, fetch from developers.hubspot.com (index: https://developers.hubspot.com/docs/llms.txt, pages are also served as .md) or knowledge.hubspot.com for product features.
- Prefer the newest API version the docs show (date-based versions such as 2026-03 over legacy v1 to v4 where both exist). Flag anything the docs mark as deprecated or sunsetting.
- For live account data (records, properties, owners), use the HubSpot connector, not memory or guesses.
- Mention which doc page an answer is based on.
- Use "property", never "field", for HubSpot.
