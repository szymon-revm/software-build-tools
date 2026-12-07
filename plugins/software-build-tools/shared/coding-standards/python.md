# Python

Use with `general.md`. Use Python only when the user asks for it, or for data analysis when the user agrees.

## Style

- Follow PEP 8.
- snake_case for variables, functions and modules.
- PascalCase for classes.
- UPPER_SNAKE_CASE for constants.

## Code

- Type hints on every function's parameters and return value.
- Small functions, each with one job.
- Classes for business logic, services, data access and modules that hold state or dependencies, with dependencies passed in through `__init__`.
- A docstring on public functions, classes and modules whose purpose is not obvious.
- A short note on how to run it, in the README or the main module's docstring.

## Backend services

Use the same layered structure as the Node.js standards, scaled to the project:

```
routes  ->  services  ->  repositories  ->  data source
```

- Routes validate input, call a service and return the response.
- Services hold the business logic, with repositories passed in through `__init__`.
- Repositories: one per entity, behind an abstract base class or `Protocol`, returning domain types such as dataclasses or Pydantic models, never raw rows or ORM objects.
- No database or external API calls outside a repository.

A feature folder looks like this:

```
app/
├── main.py                         # creates and connects the classes
└── invoices/
    ├── routes.py
    ├── invoice_service.py
    ├── invoice_repository.py
    └── models.py
```

## Errors

- Raise named exception classes from services, such as `InvoiceNotFoundError`.
- Never use a bare `except:` or swallow an exception. Log it with enough context to act on.
