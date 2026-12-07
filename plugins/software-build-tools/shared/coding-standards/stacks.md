# Choosing the stack and coding standards

The predefined coding standards are kept one file per stack, so new languages can be added later without changing the commands.

| File | Covers | Used for |
|---|---|---|
| `general.md` | Readability, principles, naming, comments, structure, errors, dependencies, done means | Every stack, always |
| `react-typescript.md` | React with TypeScript, shadcn, Axios, component, hook and service structure | Frontend |
| `node-typescript.md` | Node.js with TypeScript, controllers, services, repositories | Backend |
| `python.md` | PEP 8, type hints, classes, the same layered backend structure | Backend or scripts, when asked |

All files sit in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/`.

## Choosing the standards for a new project

Run these steps in full-production-build, after the plan is approved and before the project is set up.

### Step 1. Ask whether to use the predefined standards

Use AskUserQuestion with these options:

- "Use the predefined standards (Recommended)": continue to Step 2.
- "Use my own standards": ask the user to describe them or point to a file, then go to Step 4 with what they give.
- "No set standards": follow the conventions of any existing code in the project, and the general good practice of the chosen language. Skip to Step 4 and record that choice.

### Step 2. Work out what kind of solution it is

Use the approved plan to decide which of these it is, and say which one in one line:

- Frontend only: a UI that calls existing services or has no backend.
- Backend only: an API, service, integration or worker with no UI of its own.
- Full stack: a UI and a backend built together.
- Script or tool: a one-off job, data task or command-line tool.

### Step 3. Suggest a stack

Use AskUserQuestion with the recommended stack first and one or two alternatives. The user can also type their own.

| Solution | Recommended stack | Standards files | Alternatives to offer |
|---|---|---|---|
| Frontend only | React with TypeScript. Add shadcn for SaaS products, dashboards and form-heavy apps. Add Axios if it calls a backend. | general, react-typescript | React with TypeScript without shadcn |
| Backend only | Node.js with TypeScript | general, node-typescript | Python |
| Full stack | React with TypeScript frontend and Node.js with TypeScript backend, with shared types in one place | general, react-typescript, node-typescript | React with TypeScript frontend and Python backend |
| Script or tool | Node.js with TypeScript | general, node-typescript | Python, recommended instead for data analysis or when the user asks |

Say in the option description why the recommended stack fits, for example "Form-heavy admin app, so shadcn is included".

If the user types a stack that has no standards file here (for example Vue, Go or .NET), apply `general.md`, follow that language's widely used conventions, and tell the user in one line that no predefined file exists for it yet.

### Step 4. Record the choice in the project

1. Read the chosen standards files.
2. Write `docs/coding-standards.md` in the project. Start with the chosen stack and the reason for it, then include the full text of each chosen standards file, `general.md` first. The standards live in the repository this way, so developers can read them without the plugin.
3. Add a short "Stack and coding standards" section to the project's `CLAUDE.md` (create the file if needed) that names the stack and says: "Follow docs/coding-standards.md for all code in this project."
4. Commit with `docs: add stack and coding standards`.

## Using the standards in other commands

Every command that writes code applies the standards this way, without asking again:

1. If the project has `docs/coding-standards.md`, follow it.
2. Otherwise, work out the stack from the project files (for example `package.json` with `react`, `tsconfig.json`, `pyproject.toml` or `requirements.txt`) and read `general.md` plus the matching stack file.
3. Only if the project is new and the stack is unclear, ask one short question about the stack.

## Writing code to the standards

The standards exist so that a developer with moderate experience can read, follow and extend the code. Before finishing any piece of work, check the changed code against the chosen files, and fix anything that does not match before reporting it as done.
