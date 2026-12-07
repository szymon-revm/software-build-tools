# General coding standards

These apply to every stack, alongside the stack's own file.

## Readability

Write code a developer with moderate experience can read, follow and extend. Prefer clear and explicit code over clever code.

## Principles

- DRY, but do not abstract early: extract on the third repeat, or sooner when the logic is non-trivial.
- KISS: the simplest solution that works. No layers, patterns or configuration for needs that do not exist yet.
- Follow SOLID, separation of concerns, composition over inheritance and loose coupling, and program to interfaces.
- Pass dependencies in through constructors, parameters, props or context, rather than creating them inside the code that uses them.
- Use classes for business logic, services, data access and modules that hold state or dependencies.

## Naming

- Descriptive names with no unexplained abbreviations.
- Booleans read as a question, such as `isLoading` or `hasAccess`.
- Follow the casing rules in the stack's own file.

## Comments

- Use comments sparingly. Good names and small functions should make most code self-explanatory.
- Comment only where it adds context the code cannot show: why a decision was made, a business rule, a workaround, or a non-obvious edge case.
- Add a short doc comment to public functions and classes whose purpose is not obvious.
- No commented-out code, and no comments that only repeat what the code does.

## Structure

- Group files by feature, not by file type across the whole project.
- Keep files short and functions small, each with one job.
- Leave no dead code.

## Data and errors

- Handle loading, empty and error states for every data call.
- Never hide errors silently. Log them or pass them up with enough context to act on.

## Dependencies

Use what the project already has. Ask before adding a new library.

## Done means

It builds, type-checks, lints and passes its tests (for quick-build, only the checks affected by the change). Then explain in plain English what changed and why.
