---
name: full-production-build
description: Full production build for a new project or major feature, covering planning, stack and coding standards, acceptance tests first, feature branches, verification, review and a CI/CD pipeline.
disable-model-invocation: true
argument-hint: "[project or feature to build]"
---

# Full production build

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md` and `${CLAUDE_PLUGIN_ROOT}/shared/testing-and-git.md`. If no priority (1-5) was given, ask for one first.

Work through these phases in order and track each one in the task list.

## Phase 1. Plan

Load superpowers:brainstorming. Before writing any code, ask about each of these, one topic at a time:

- Why: the problem it solves and who will use it.
- End result: what "done" looks like, the key user journeys, and what must work on day one.
- How: data sources, integrations, and hosting if already known. The stack is chosen in Phase 2.
- Theme: brand, visual direction, any existing design system.
- Constraints: deadlines, compliance, accessibility, performance.

Then load superpowers:writing-plans and write the plan, broken into features. Each feature lists its acceptance criteria. Get the user's approval of the plan before building.

## Phase 2. Choose the stack and coding standards

Read `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/stacks.md` and follow "New project or existing project".

- For a new project, follow "Asking about the stack at the start of a new project" in full: suggest a stack with the standards question alongside it, then record the choice in `docs/coding-standards.md` and the project's `CLAUDE.md`.
- For a major feature in an existing project, follow "Using the standards in an existing project" and do not ask about the stack.

If the plan changes because of the stack chosen, update it before moving on.

## Phase 3. Set up the project

- Initialise the repository if needed, with a `main` branch and a `development` branch. All work branches off `development`.
- Set up the chosen stack, following the folder structure in the chosen standards.
- Add a `.gitignore` covering secrets, environment files, build output, `node_modules` and `logs/`.
- Set up the test runner, linter and type-checker, with `build`, `test`, `lint` and `typecheck` scripts. Turn on TypeScript strict mode where TypeScript is used.
- Make the initial commit on `main`, then create `development` from it. The standards commit from Phase 2 goes on `development`.

## Phase 4. Write the acceptance tests

Load superpowers:test-driven-development. Write an acceptance test suite that covers every feature's acceptance criteria from the plan. Run it and confirm each test fails because the feature is missing, not because of a setup error. Commit to `development` with `test: add acceptance tests for <project>`.

This suite is the finish line. The build is not done until every test in it passes.

## Phase 5. Build feature by feature

Write all code to the standards in `docs/coding-standards.md`. For each feature in the plan:

1. Branch off: `git checkout development && git checkout -b feature/<feature-name>`.
2. Write unit tests for the feature first, run them and see them fail.
3. Implement in small steps. After each step, run the relevant tests. If a test fails, log it, fix the code and re-run. Do not start the next step while any test is failing.
4. Commit after each passing step with a clear message.
5. When the feature's unit tests and its acceptance tests pass, run the full suite to confirm nothing else has broken.
6. Check the feature's code against `docs/coding-standards.md` and fix anything that does not match.
7. Merge back: `git checkout development && git merge --no-ff feature/<feature-name> -m "feat: <feature summary>"`, then delete the feature branch.

Use design skills as the job needs, one at a time, as the working approach sets out.

## Phase 6. Verify

1. Run the whole acceptance suite and keep working until every test passes.
2. Run the code-simplifier agent over the files changed during the build, then re-run all tests.
3. Load superpowers:verification-before-completion and confirm build, type-check, lint and tests with real command output.
4. Load superpowers:requesting-code-review, include `docs/coding-standards.md` as part of what the code is reviewed against, and act on the findings.

## Phase 7. CI/CD pipeline

Once everything passes and before anything goes to production, read `${CLAUDE_PLUGIN_ROOT}/skills/setup-ci/SKILL.md` and follow its steps.

## Phase 8. Hand over

Report in plain English: what was built, the stack and standards used, how to run it, the final test report, a summary of the test failure log (how many failures were logged and fixed), and anything still open. Do not merge `development` into `main` or push to a remote without asking.
