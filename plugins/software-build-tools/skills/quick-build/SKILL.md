---
name: quick-build
description: Quick build for small scripts, prototypes, one-off tools and single-file changes, with no git, tests or documentation.
disable-model-invocation: true
argument-hint: "[what to build]"
---

# Quick build

The aim is a working result with the least overhead.

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md`. Then follow "New project or existing project" in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/stacks.md`: in a new project, ask about the stack before writing any code; in an existing project, apply the standards already in use without asking. The coding standards still apply in a quick build.

- Do not load planning, TDD or review skills, and do not run the code-simplifier agent.
- No git branches or commits unless asked. No test suite and no documentation beyond a short note on how to run it.
- Ask a question only if the request cannot be built without the answer.
- Write it simply first time. Run it once, or run the build and type-check, to confirm it works.
- Report what was made and how to run it.
- If the task grows beyond a few files, stop and suggest `/software-build-tools:standard-build`.
