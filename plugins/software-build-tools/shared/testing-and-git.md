# Testing and git rules

## Test failure log

Every failed test is logged, in every command except quick-build.

- File: `logs/test-failures.log` at the project root. Create it if it does not exist.
- Append one line per failed test and never overwrite the file. The fields are the UTC timestamp, the current branch, the test name with its file or suite, and a one-line reason:

```
2026-12-07T14:32:10Z | feature/invoice-list | InvoiceTable.test.tsx > shows empty state when there are no invoices | Expected "No invoices" text, found loading spinner
```

- Get the timestamp with `date -u +%Y-%m-%dT%H:%M:%SZ`.
- If the same test fails three times in a row after different fixes, stop changing code and load superpowers:systematic-debugging.
- `logs/` stays in `.gitignore` unless the user wants the log tracked.

## Test report

Whenever a command reports test results, use this format, with the same timestamp on every line of the run:

```
Test run 2026-12-07T14:32:10Z on development: 42 passed, 2 failed, 1 skipped

Passed
2026-12-07T14:32:10Z | development | InvoiceTable.test.tsx > renders a row for each invoice | Passed
2026-12-07T14:32:10Z | development | invoiceService.test.ts > totals line items including VAT | Passed

Failed
2026-12-07T14:32:10Z | development | InvoiceTable.test.tsx > shows empty state when there are no invoices | Expected "No invoices" text, found loading spinner
2026-12-07T14:32:10Z | development | invoiceApi.test.ts > retries once on a 503 response | Request was made 1 time, expected 2

Skipped
2026-12-07T14:32:10Z | development | exportCsv.test.ts > exports 10,000 rows | Skipped in source
```

If more than 30 tests pass, list the passed tests by file with a count per file, and list every failed and skipped test in full.

## Rules for tests

- Never delete, skip or weaken a test to make it pass.
- If a test is wrong, explain why and ask before changing it, except in implement-tests, where newly written tests may be corrected.
- Do not start the next step of a build while any test is failing.

## Git conventions

- Branch names: `feature/`, `fix/` or `chore/` followed by a short descriptive name, always branched from `development`. If there is no `development` branch, branch from the default branch and say so.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `test:`, `refactor:`, `chore:`, `docs:`), written in the imperative and under 72 characters, with a body explaining why where it helps.
- Keep commits small. Never commit secrets, environment files or build output.
- Merge with `--no-ff` so each feature appears as one unit in the history, then delete the merged branch.
- Never push, force-push or merge into `main` without asking.
