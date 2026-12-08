---
name: implement-tests
description: Check whether a project has tests and create a test suite if it has none, without changing how the application behaves.
disable-model-invocation: true
argument-hint: "[area to cover, optional]"
---

# Implement tests

The aim is to give an existing project a working test suite without changing how the application behaves.

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md` and `${CLAUDE_PLUGIN_ROOT}/shared/testing-and-git.md`. Apply the coding standards as set out in "Using the standards in an existing project" in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/stacks.md`.

1. Check for existing tests: a test runner in the dependencies or config (for example Vitest, Jest, Playwright, pytest), a `test` script in `package.json`, and test files (`*.test.*`, `*.spec.*`, `tests/`, `__tests__/`).
2. Report what was found in a few lines: the runner, the number of test files and which areas of the code have no tests.
3. If tests already exist, run them first and show the test report, then ask whether to add tests for the untested areas. Stop if the answer is no.
4. If there are no tests, propose a test runner that suits the stack (Vitest for Vite or React projects, Jest for other Node.js projects, pytest for Python) and ask before installing it.
5. If the project uses git, create `chore/add-tests` from `development`.
6. Set up the runner and add `test` (and `test:watch` where useful) scripts.
7. Write tests for the existing behaviour, starting with business logic and services, then hooks and components, then API routes. Each test checks what the code does now.
8. Run the suite. A failing test here means either the test is wrong or the code has a bug. Log it. If the test is wrong, fix the test. If the code has a bug, list it in the report and leave the application code alone unless the user agrees to a fix.
9. Commit with `test: add test suite for <area>` and merge into `development` following the git conventions.
10. Finish with the test report and a short list of areas still without tests.
