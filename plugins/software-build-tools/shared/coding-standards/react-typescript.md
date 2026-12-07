# React with TypeScript (frontend)

Use with `general.md`.

## Stack

- React with TypeScript, never plain JavaScript.
- shadcn for SaaS products, dashboards and form-heavy apps. Add components through its CLI and follow its composition and styling rules. Initialise with `--preset b6tOz2I0x` unless told otherwise.
- Axios for every call to a backend service, through one shared, configured instance.

## Where each kind of code goes

- Components render. They take typed props and contain no business logic or API calls.
- Hooks manage state and side effects, and call services.
- Services hold business logic and API calls. Write them as classes and pass them in through props or React context, so they can be replaced in tests.

A feature folder looks like this:

```
src/
├── lib/
│   └── apiClient.ts            # the shared Axios instance
├── types/                      # types shared across features
└── features/
    └── invoices/
        ├── components/
        │   └── InvoiceTable.tsx
        ├── hooks/
        │   └── useInvoiceList.ts
        ├── services/
        │   └── InvoiceService.ts
        └── invoice.types.ts
```

A service and the hook that uses it:

```ts
// InvoiceService.ts
export class InvoiceService {
  constructor(private readonly httpClient: AxiosInstance) {}

  async getInvoices(): Promise<Invoice[]> {
    const response = await this.httpClient.get<Invoice[]>("/invoices");
    return response.data;
  }
}

// useInvoiceList.ts
export function useInvoiceList(invoiceService: InvoiceService) {
  const [invoices, setInvoices] = useState<Invoice[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    invoiceService
      .getInvoices()
      .then(setInvoices)
      .catch(setError)
      .finally(() => setIsLoading(false));
  }, [invoiceService]);

  return { invoices, isLoading, error };
}
```

## Components

- One component per file, with one job. The file name matches the component, such as `InvoiceTable.tsx`.
- Keep state as local as possible.
- Derive values instead of duplicating them in state.
- Move reusable logic into custom hooks.
- Every component that shows data handles its loading, empty and error states.

## TypeScript

- Strict mode on. No `any`.
- Type every prop and every function's return value.
- Keep shared types in one place.

## Naming

- camelCase for variables, functions, methods, properties and hooks.
- PascalCase for classes, interfaces, types, enums and React components.
- UPPER_SNAKE_CASE only for true constants that never change at runtime, such as `MAX_RETRY_COUNT` or `API_BASE_URL`. An ordinary variable declared with `const` stays camelCase.
- Hooks start with `use`, such as `useInvoiceList`.

## Styling

- Follow the project's existing approach, such as Tailwind or CSS modules.
- Use design tokens instead of hard-coded colours and sizes.
- No inline styles except for values that change at runtime.

## Accessibility

- Semantic HTML.
- A label on every input.
- Visible keyboard focus.
- Colour contrast of at least 4.5:1.
