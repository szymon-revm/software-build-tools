---
name: standard-build
description: Standard build for a feature or screen across several files, with short planning, tests first, a feature branch and a final tidy-up.
disable-model-invocation: true
argument-hint: "[feature to build]"
---

# Standard build

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md` and `${CLAUDE_PLUGIN_ROOT}/shared/testing-and-git.md`. Then follow "New project or existing project" in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/stacks.md`: in a new project, ask about the stack before writing any code; in an existing project, apply the standards already in use without asking.

1. Load superpowers:brainstorming but keep it short: up to three questions on the outcome and constraints, no full spec.
2. In a new project, ask about the stack and standards, initialise the repository with `main` and `development` branches, and record the choice as set out in `stacks.md`. Then create `feature/<name>` from `development`.
3. Write tests for the feature first, run them and see them fail.
4. Build until they pass. Log every failure in the test failure log.
5. Use at most one design skill, chosen by the job.
6. Run the code-simplifier agent once on the changed files, then re-run the tests.
7. Confirm build, type-check, lint and tests pass. Commit and merge into `development` following the git conventions.
8. Finish with the test report and a plain-English summary of what changed and why.
