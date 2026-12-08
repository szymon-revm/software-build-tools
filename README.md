# Software build tools

A Claude Code plugin that gives you seven commands for building and testing software to a consistent standard: planning, tests first, feature branches, a test failure log and a CI/CD pipeline.

## Install

You need a recent version of Claude Code. Update first with `claude update`.

In a terminal:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin marketplace add szymon-revm/software-build-tools
claude plugin install software-build-tools@software-build-tools
```

Or inside a Claude Code session:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add szymon-revm/software-build-tools
/plugin install software-build-tools@software-build-tools
```

The first line adds Anthropic's official marketplace. Claude Code usually adds it on its own the first time you open a session, so if it is already there the line does nothing. Without it, the dependencies below cannot install and `software-build-tools` will not load.

Installing `software-build-tools` also installs the two plugins it depends on, both from Anthropic's official marketplace:

| Plugin | What the commands use it for |
|---|---|
| `superpowers` | Brainstorming, writing plans, test-driven development, systematic debugging, verification and code review |
| `code-simplifier` | Tidying changed code at the end of a build |

Run `claude plugin list` afterwards to confirm all three are enabled.

## Commands

| Command | Use it for |
|---|---|
| `/software-build-tools:quick-build` | Small scripts, prototypes and single-file changes. No git, tests or documentation. |
| `/software-build-tools:standard-build` | A feature or screen across several files. Short planning, tests first, one feature branch. |
| `/software-build-tools:full-production-build` | A new project or major feature heading to production. Planning, acceptance tests, a branch per feature, verification, code review and a CI/CD pipeline. |
| `/software-build-tools:add-feature` | One new feature in a project that already has tests and a `development` branch. |
| `/software-build-tools:setup-ci` | A GitHub Actions pipeline that builds and tests. Asks before adding a deploy step and where to deploy. |
| `/software-build-tools:implement-tests` | Checks whether a project has tests and creates a test suite if not. |
| `/software-build-tools:run-tests` | Runs the tests, reports passes and failures, then asks whether to fix the failures or exit. |

The short form, such as `/run-tests`, also works unless another plugin uses the same name. Add a description after the command, for example `/software-build-tools:standard-build invoice export to CSV`.

The commands only run when you type them. Claude will not start a full production build on its own.

## What the commands create in your project

- `logs/test-failures.log`: one line per failed test, with a UTC timestamp, the branch, the test name and a short reason. `logs/` is added to `.gitignore`.
- `feature/`, `fix/` and `chore/` branches off `development`, merged back with Conventional Commits messages. Nothing is pushed or merged into `main` without your agreement.
- `.github/workflows/ci.yml` from `full-production-build` or `setup-ci`.
- `docs/coding-standards.md` and a short section in the project's `CLAUDE.md` from `full-production-build`, recording the stack and the coding standards chosen for the project.

## Coding standards

The predefined coding standards are in `plugins/software-build-tools/shared/coding-standards/`, one file per stack:

| File | Covers |
|---|---|
| `general.md` | Rules for every stack: readability, principles, naming, comments, structure, errors, dependencies |
| `react-typescript.md` | Frontend: React with TypeScript, shadcn, Axios, components, hooks and services |
| `node-typescript.md` | Backend: Node.js with TypeScript, controllers, services and repositories |
| `python.md` | Python, used when asked |

At the start of a new project, `quick-build`, `standard-build` and `full-production-build` always ask which stack to use before writing any code. Claude works out whether the project is frontend, backend, full stack or a script, then offers its recommended stack first, one or two alternatives, and "Let Claude decide". You can also type your own. `standard-build` and `full-production-build` also ask whether to use these standards, then copy the chosen standards into the project as `docs/coding-standards.md`, so they stay readable without the plugin. In an existing project, the commands follow the stack and standards already in use and do not ask again.

To add another language or framework, add a file to `coding-standards/` in the same format, then add it to the tables in `coding-standards/stacks.md`.

The working approach the commands follow (which command fits which task, the design skills and the HubSpot rules) is in `shared/working-approach.md`. If your project has its own CLAUDE.md, its rules take priority where the two differ.

The design skills named in the working approach (ui-ux-pro-max, impeccable, shadcn, design-taste-frontend, frontend-design) are used only if you have them installed. They are not installed with this plugin.

## Known issues

- If `claude plugin list` shows `software-build-tools` as "failed to load" with a dependency error, add the official marketplace (the first install line above), then run `claude plugin install software-build-tools@software-build-tools` again.
- If you already have `superpowers` installed from a different marketplace, such as `superpowers-marketplace`, installing this plugin adds a second copy from the official marketplace. Uninstall the other copy to avoid duplicate skills.
- If your organisation restricts which marketplaces you can add, an administrator needs to allow this one.

## Updating

When a new version is published, run `claude plugin update software-build-tools`, then `/reload-plugins` in any open session.
