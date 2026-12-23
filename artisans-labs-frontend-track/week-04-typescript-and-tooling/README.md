# Week 4: TypeScript & Tooling
**Dates:** 27 January – 2 February 2027
**Submit by:** Friday 31 January, 5:00 PM
**Prerequisite:** Week 3 PRs merged
**Labs this week:** 2

---

## Lab 1 — Journal App
**Topic:** TypeScript Fundamentals · Types · Interfaces · Generics

### What you will learn
- TypeScript basic types: `string`, `number`, `boolean`, `array`, `tuple`
- Interfaces and type aliases
- Generics and utility types (`Partial`, `Required`, `Readonly`)
- Enums and union types
- Compiling TypeScript with `tsc`

### Assignment
Build a personal journal app in TypeScript:

1. **Entry model:** A `JournalEntry` interface with `id`, `title`, `content`, `date`, `mood` (enum), and `tags` (string array)
2. **CRUD operations:** `createEntry()`, `updateEntry()`, `deleteEntry()`, `getEntry()` — all fully typed
3. **Filtering:** `filterByMood()`, `filterByTag()`, `searchEntries()` using generics
4. **Storage:** Save and load entries from a JSON file using Node.js `fs`
5. **Display:** Print a formatted summary of entries to the console

**Requirements:**
- Zero TypeScript errors: `tsc --noEmit` must pass
- No `any` types allowed
- All function parameters and return types must be explicitly typed
- Use at least one generic function

**Stretch goal:** Add a `Paginated<T>` generic type and a `paginate()` function.

### How to submit
1. Branch: `week-04/lab-01/your-name`
2. Add project to: `week-04-typescript-and-tooling/lab-01/your-name/`
3. PR description must show the output of `tsc --noEmit` (0 errors)

---

## Lab 2 — Developer Dashboard
**Topic:** Tooling & Build Systems · Vite · ESLint · Prettier · npm scripts

### What you will learn
- Setting up a modern JavaScript project with Vite
- Configuring ESLint for code quality
- Configuring Prettier for code formatting
- Writing `npm` scripts for common tasks
- Environment variables with `.env`

### Assignment
Set up a fully configured developer tooling environment and build a simple dashboard page inside it:

1. **Project setup:** Initialise a Vite project, configure `tsconfig.json` for strict mode
2. **ESLint:** Configure ESLint with the recommended ruleset + TypeScript plugin; fix all linting errors
3. **Prettier:** Add Prettier with a `.prettierrc` config; integrate with ESLint via `eslint-config-prettier`
4. **npm scripts:** Add scripts for `dev`, `build`, `lint`, `format`, and `type-check`
5. **Dashboard page:** A simple HTML/CSS/TS page showing: current time, a greeting, and a list of 3 links — just enough to prove the build works
6. **Environment variables:** Use a `.env` file for the developer's name displayed in the greeting

**Requirements:**
- `npm run lint` must exit with 0 errors
- `npm run build` must produce a working `dist/` folder
- `.env` is in `.gitignore` — commit a `.env.example` instead
- `README.md` documents every npm script

**Stretch goal:** Add Husky pre-commit hooks that run lint and format before every commit.

### How to submit
1. Branch: `week-04/lab-02/your-name`
2. Add project to: `week-04-typescript-and-tooling/lab-02/your-name/`
3. PR must include a screenshot of `npm run build` completing successfully
