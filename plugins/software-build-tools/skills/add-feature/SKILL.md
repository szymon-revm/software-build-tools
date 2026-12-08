---
name: add-feature
description: Add one feature to an existing project that already has tests and a development branch, with acceptance tests first and a feature branch.
disable-model-invocation: true
argument-hint: "[feature to add]"
---

# Add a feature

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md` and `${CLAUDE_PLUGIN_ROOT}/shared/testing-and-git.md`. Apply the coding standards as set out in "Using the standards in an existing project" in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/stacks.md`.

1. Load superpowers:brainstorming and keep it to the feature's outcome and acceptance criteria.
2. Create `feature/<feature-name>` from `development`.
3. Write the acceptance tests and unit tests for the feature first, run them and see them fail.
4. Implement in small steps, running the relevant tests after each step. Log every failure and do not start the next step while any test is failing. Commit after each passing step.
5. Run the full suite to confirm nothing else has broken.
6. Run the code-simplifier agent on the changed files, then re-run all tests.
7. Load superpowers:verification-before-completion and confirm build, type-check, lint and tests with real command output.
8. Merge into `development` with `--no-ff` and delete the feature branch.
9. Update `.github/workflows/ci.yml` only if the feature changes the build or test steps.
10. Finish with the test report and a plain-English summary of what changed and why.
