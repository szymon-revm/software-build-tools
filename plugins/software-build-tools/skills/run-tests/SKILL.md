---
name: run-tests
description: Run the project's tests, report which passed and which failed, then ask whether to fix the failures or exit.
disable-model-invocation: true
---

# Run tests

The aim is to run the tests and report the results. This command changes no code until the user chooses to.

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/testing-and-git.md`.

1. Find the test command (the `test` script, or the runner's own command) and run the full suite once.
2. Append every failed test to the test failure log.
3. Show the results in the test report format.
4. If every test passes, say so and stop.
5. If any test failed, use AskUserQuestion to ask whether to fix the failed tests or exit. Offer "Fix all failed tests", "Choose which tests to fix" and "Exit without changes". For "Choose which tests to fix", ask a follow-up question listing the failed tests with multiple selection allowed.
6. If the user chooses to exit, stop without changing anything.
7. If the user chooses to fix:
   - Read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md`. Apply the coding standards as set out in "Using the standards in an existing project" in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/stacks.md`.
   - If the project uses git, create `fix/failing-tests` from the current branch.
   - Load superpowers:systematic-debugging and find the cause of each chosen failure before changing code.
   - Fix the application code. Change a test only when the test itself is wrong, and explain why in the report.
   - Re-run the full suite after the fixes, log any new failures and show the report again.
   - Commit with `fix: <what was wrong>` and merge back following the git conventions.
