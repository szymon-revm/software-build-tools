---
name: setup-ci
description: Add a GitHub Actions CI/CD pipeline that builds and tests the project, with an optional deploy step agreed with the user first.
disable-model-invocation: true
---

# Set up CI/CD

Before starting, read `${CLAUDE_PLUGIN_ROOT}/shared/working-approach.md` and `${CLAUDE_PLUGIN_ROOT}/shared/testing-and-git.md`. Use the stack recorded in `docs/coding-standards.md`, or work it out from the project files.

1. Confirm the project's build, lint, type-check and test commands run locally and pass. Do not write a pipeline for a failing build.
2. Before adding a deploy step, ask whether the pipeline should deploy and, if so, where to. Use AskUserQuestion with the likely hosts (for example Vercel, Netlify, Azure, AWS) and "Not yet". If the answer is no or not yet, build and test only, and explain in the handover how a deploy job can be added later.
3. Check the current major versions of the GitHub Actions used before writing the file.
4. Create `.github/workflows/ci.yml`, adapted to the project's stack and package manager. For a Node.js project the starting point is:

```yaml
name: CI

on:
  push:
    branches: [main, development]
  pull_request:
    branches: [main, development]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
```

5. If a deploy step was agreed, add a `deploy` job with `needs: build-and-test` that runs only on pushes to `main`, using the host's official action or CLI. Keep credentials in GitHub repository secrets, never in the file, and tell the user which secrets to add.
6. Validate the workflow file (with `actionlint` if available).
7. Commit it on a `chore/ci-pipeline` branch and merge it into `development`.
