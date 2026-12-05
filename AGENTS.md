# Project instructions

## Before making changes

Read the project documentation and follow its rules:

- [README.md](README.md) for setup, commands, and repository layout.
- [Architecture](docs/architecture.md) for feature boundaries, dependency injection, SSR, data isolation, routing, and UI.
- [Data model](docs/data-model.md) for PocketBase collections and access rules.
- [Testing](docs/testing.md) for TDD, test placement, and test environments.
- The relevant feature guide, if one exists, in the [documentation index](docs/README.md).

If a solution diverges from the architecture or data model, discuss the proposed change with the user before implementing it. Follow any explicit restrictions in the task. For changes to authentication, SSR, or the PocketBase client, check the [SSR isolation rules](docs/architecture.md#6-ssr-и-изоляция-данных-пользователей).

## Working on the project

- **Manual maintainability is mandatory.** Choose the simplest solution the maintainer can understand, review, debug, and modify by hand. Use familiar project patterns and straightforward control flow. Add abstractions or checks only when their benefit justifies ongoing maintenance.
- Run tests when the user asks. After significant changes to project code, suggest running the relevant tests and wait for the user's request. When the user asks for a commit, run `pnpm lint` and all configured test suites listed in the README before committing.
- In the same change, update or create the affected feature guide using the template in [docs/README.md](docs/README.md). Add new guides to its index. Update the architecture, data model, or testing guide when the corresponding decisions change, and update the README for new commands, environment variables, or startup steps.
- Keep deployment designs compatible with one Docker container running SSR and PocketBase. Do not introduce separate categories, sources, or a hardcoded list of user tags.

## Current task workflow

- Keep the current task in `.work/task.md` and its implementation and acceptance checklist in `.work/TODO.md`. The root `.work/` directory is ignored by Git. When resuming work in a new session, read the current task, its clarifications, and the checklist if it exists.
- Preserve the original task wording. Add agreed changes as clearly marked notes below the relevant points and record why the decision changed when that context matters for later tasks. Keep the checklist in sync with those decisions.
- The current task is **in clarification** while `.work/TODO.md` is missing or has no checked items. It is **in progress** with accepted clarifications once the checklist has at least one checked item. Start implementation when the maintainer asks. Only the maintainer checks off items, after verifying the result.
- After accepting the task, the maintainer moves `task.md` with its clarifications back to the task history, removes the local `TODO.md`, and puts the next task in `.work/task.md`.

## Code conventions

- Keep routes, tests, and other feature-specific code within the feature. Keep one concept per file. Use kebab-case and group related files under the same base name, such as `order-list.ts`, `order-list.html`, and `order-list.spec.ts`. Omit `.component` and `.service` suffixes. Do not add a `core/` folder.
- Keep TypeScript strict. Prefer inference when the type is clear and use `unknown` instead of `any` for unknown values.
- Use standalone Angular components. Omit explicit `standalone: true` and `ChangeDetectionStrategy.OnPush`. Put host bindings and listeners in the decorator's `host` object. Use `NgOptimizedImage` for static images it supports.
- Keep components focused. Use `input()` and `output()` for inputs and outputs, and `model()` for two-way bindings. Prefer inline templates when short and separate larger templates and styles into files. Use relative paths for those files. Import individual directives and pipes in place of `CommonModule`.
- Use signals for local state, `computed()` for derived state, and `linkedSignal()` for state that follows reactive dependencies. Keep transformations pure and use `set` or `update`.
- Keep templates simple. Use native control flow, class and style bindings, and the async pipe for observables. Keep global access and complex logic in TypeScript. Guard browser-only operations and use `DOCUMENT`, `isPlatformBrowser`, or `afterNextRender` as appropriate.
- When an exception to Signal Forms is agreed, use Reactive Forms. Do not introduce template-driven forms.
- Keep services focused on one responsibility. Use `inject()` for dependency injection and prefer `@Service` for new root singletons.
- Lazy-load all feature routes, including internal ones. Declare each feature's routes in `<feature>.routes.ts`. Protect private routes with `authGuard`. Add SSR routes only at the user's explicit request.

## UI workflow

- Before visual frontend work, apply the `ui-ux-pro-max` and `frontend-design` skills. Follow project rules if a skill recommendation conflicts with them.
- Use Playwright MCP for feedback from a real browser during UI development and to verify each visual change. Check snapshots, screenshots, console messages, and responsive sizes.

## Git

- Work in the current branch. The user creates branches for larger changes from a fresh `main`. Use `feat/<short-name>`, `fix/<short-name>`, or `release/<version>` as appropriate. `main` is the only long-lived branch.
- Commit only when the user explicitly asks. Use Conventional Commits and commit on the current branch.
- The user handles merges, rebases onto `main`, pushes, and branch deletion. This project uses a local workflow without pull requests.
