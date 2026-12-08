# Choosing the stack and coding standards

The predefined coding standards are kept one file per stack, so new languages can be added later without changing the commands.

| File | Covers | Used for |
|---|---|---|
| `general.md` | Readability, principles, naming, comments, structure, errors, dependencies, done means | Every stack, always |
| `react-typescript.md` | React with TypeScript, shadcn, Axios, component, hook and service structure | Frontend |
| `node-typescript.md` | Node.js with TypeScript, controllers, services, repositories | Backend |
| `python.md` | PEP 8, type hints, classes, the same layered backend structure | Backend or scripts, when asked |

All files sit in `${CLAUDE_PLUGIN_ROOT}/shared/coding-standards/`.

## New project or existing project

Before writing any code, decide which of these applies:

- **New project:** the working folder has no source code or project files yet (no `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `*.csproj` or similar), or the user asks for something separate from the current project.
- **Existing project:** anything else.

In a new project, always ask about the stack, as set out below. In an existing project, never ask: follow "Using the standards in an existing project".

## Asking about the stack at the start of a new project

Every command that can start a new project (quick-build, standard-build and full-production-build) asks this question before any code is written, even when the request seems to point to a stack. The user can accept a suggestion, let Claude decide, or type their own.

### Step 1. Work out what kind of solution it is

From the request, or from the approved plan in full-production-build, decide which of these it is and say which one in one line:

- Frontend only: a UI that calls existing services or has no backend.
- Backend only: an API, service, integration or worker with no UI of its own.
- Full stack: a UI and a backend built together.
- Script or tool: a one-off job, data task or command-line tool.

### Step 2. Ask with AskUserQuestion

Ask one question, headed "Stack", worded as "Which stack should we use for <short description of what is being built>?". Give the options in this order, four at most:

1. The recommended stack, its label ending in "(Recommended)", with a one-line description of why it fits this request, for example "Form-heavy admin app, so shadcn is included".
2. One or two alternatives that suit the request, each with a one-line description of when it would be the better choice.
3. "Let Claude decide", described as "Claude picks the best fit and tells you which and why before starting".

If the user named a stack in their request, make it the first option, labelled with "(as requested)" in place of "(Recommended)".

The user can always type their own stack instead of picking an option, so do not add an "Other" option.

Suggest stacks that have a predefined standards file where they suit the request. Suggest one without a file only when the request clearly calls for it, and say "no predefined standards file" in its description.

In full-production-build and standard-build, ask a second question in the same AskUserQuestion call, headed "Standards":

- "Use the predefined standards (Recommended)"
- "Use my own standards": after the answer, ask the user to describe them or point to a file.
- "No set standards": follow the general good practice of the chosen language.

quick-build asks only the stack question and applies the predefined standards for the chosen stack.

If AskUserQuestion is not available, ask the same question in plain text with the same options. If nobody is there to answer (an unattended run), use the recommended stack and say so at the top of the work.

### Step 3. Suggestions by kind of solution

| Solution | Recommended stack | Standards files | Alternatives to offer |
|---|---|---|---|
| Frontend only | React with TypeScript. Add shadcn for SaaS products, dashboards and form-heavy apps. Add Axios if it calls a backend. | general, react-typescript | React with TypeScript without shadcn, for simple or content-led pages |
| Backend only | Node.js with TypeScript | general, node-typescript | Python, for data-heavy work, machine learning or Python-based teams |
| Full stack | React with TypeScript frontend and Node.js with TypeScript backend, with shared types in one place | general, react-typescript, node-typescript | React with TypeScript frontend and Python backend |
| Script or tool | Node.js with TypeScript | general, node-typescript | Python, for data analysis, file processing and automation scripts |

Adjust the recommendation to the request. For example, recommend Python first for a data analysis script.

### Step 4. Apply the answer

- "Let Claude decide": pick the stack that best fits, then say in one line which stack was chosen and why, before starting.
- A stack with a standards file: read `general.md` and the matching stack files.
- A typed stack with no standards file (for example Vue, Go or .NET): apply `general.md`, follow that language's widely used conventions, and tell the user in one line that no predefined file exists for it yet.

### Step 5. Record the choice in the project

In full-production-build and standard-build:

1. Write `docs/coding-standards.md` in the project. Start with the chosen stack and the reason for it, then include the full text of each chosen standards file, `general.md` first. The standards live in the repository this way, so developers can read them without the plugin. If the user chose their own standards, write those instead. If they chose no set standards, record only the stack.
2. Add a short "Stack and coding standards" section to the project's `CLAUDE.md` (create the file if needed) that names the stack and says: "Follow docs/coding-standards.md for all code in this project."
3. Commit with `docs: add stack and coding standards`.

quick-build records nothing and names the stack in its final report.

## Using the standards in an existing project

Every command that writes code in an existing project applies the standards this way, without asking about the stack:

1. If the project has `docs/coding-standards.md`, follow it.
2. Otherwise, work out the stack from the project files (for example `package.json` with `react`, `tsconfig.json`, `pyproject.toml` or `requirements.txt`) and read `general.md` plus the matching stack file.
3. If the project uses more than one stack, follow the files for the part being changed.

## Writing code to the standards

The standards exist so that a developer with moderate experience can read, follow and extend the code. Before finishing any piece of work, check the changed code against the chosen files, and fix anything that does not match before reporting it as done.
