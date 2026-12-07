# Node.js with TypeScript (backend)

Use with `general.md`. Node.js with TypeScript is the default backend stack.

## Architecture

Scale this to the project. Skip the layers for small scripts.

Use the repository pattern. A request passes through each layer in turn, and each layer calls only the one below it:

```
routes or controllers  ->  services  ->  repositories  ->  data source
```

- Controllers validate input, call a service and return the response. No business logic.
- Services hold the business logic. Repositories are passed in through the constructor.
- Repositories: one per entity, behind an interface such as `IInvoiceRepository`. They return domain types, never raw rows or ORM objects, and contain no business logic.
- No database or external API calls outside a repository. A call to an outside service, such as HubSpot, also sits in its own repository or client class.
- Create the objects and connect them in one place at startup, such as `app.ts`, so each class receives what it needs rather than building it.

A feature folder looks like this:

```
src/
├── app.ts                          # creates and connects the classes
├── types/                          # types shared across features
└── features/
    └── invoices/
        ├── InvoiceController.ts
        ├── InvoiceService.ts
        ├── IInvoiceRepository.ts
        ├── InvoiceRepository.ts
        └── invoice.types.ts
```

A repository interface and the service that uses it:

```ts
// IInvoiceRepository.ts
export interface IInvoiceRepository {
  findById(invoiceId: string): Promise<Invoice | null>;
  save(invoice: Invoice): Promise<void>;
}

// InvoiceService.ts
export class InvoiceService {
  constructor(private readonly invoiceRepository: IInvoiceRepository) {}

  async markAsPaid(invoiceId: string): Promise<Invoice> {
    const invoice = await this.invoiceRepository.findById(invoiceId);
    if (!invoice) {
      throw new InvoiceNotFoundError(invoiceId);
    }

    const paidInvoice = { ...invoice, status: "paid" as const };
    await this.invoiceRepository.save(paidInvoice);
    return paidInvoice;
  }
}
```

## Errors

- Throw named error classes, such as `InvoiceNotFoundError`, from services.
- Controllers, or one error-handling middleware, turn those errors into HTTP responses.
- Never swallow an error. Log it with enough context to act on.

## TypeScript

- Strict mode on. No `any`.
- Type every function's parameters and return value.
- Keep shared types in one place.

## Naming

- camelCase for variables, functions, methods and properties.
- PascalCase for classes, interfaces, types and enums. The file name matches the class, such as `InvoiceService.ts`.
- Interfaces for repositories start with `I`, such as `IInvoiceRepository`.
- UPPER_SNAKE_CASE only for true constants that never change at runtime.
