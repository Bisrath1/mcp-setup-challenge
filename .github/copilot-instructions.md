# GitHub Copilot Instructions – [Your Project Name]

## Project Overview (must read first)
This is a [language/framework/stack] project that does [one-sentence purpose].  
Main goals: [performance / developer experience / type safety / clean architecture / fast iteration / etc.].

Current main technologies:
- Language: TypeScript / JavaScript / Python 3.11+ / Go 1.22+ / Rust 2024-edition / etc.
- Framework: Next.js 15 App Router / Remix / FastAPI / NestJS / Actix-web / etc.
- Testing: Vitest + React Testing Library / pytest + httpx / go test + testify / etc.
- Linting/Formatting: biome / prettier + eslint / ruff + mypy / golangci-lint / cargo fmt + clippy
- Package manager: pnpm / bun / uv / cargo / etc.

## Code Style & Conventions – Enforce these strictly

- Use **functional style** wherever reasonable (immutability, pure functions)
- Prefer **early returns** over deep nesting
- Maximum line length: 100–110 characters
- No `any` in TypeScript (use `unknown` + narrowing or branded types)
- Naming:
  - variables/functions: camelCase
  - types/interfaces: PascalCase
  - constants: UPPER_SNAKE_CASE or SCREAMING_SNAKE_CASE only for true constants
  - files: kebab-case for components/pages, camelCase for utilities/hooks
- Imports: group and sort
  1. built-ins / stdlib
  2. third-party
  3. internal (use @/ alias when available)
  4. relative (only when necessary)
- Always destructure props/objects at the top of functions/components
- Prefer **named exports** over default exports (except pages/entry points)
- Error handling: throw domain-specific errors, never return strings/null for errors

## Testing Expectations

- Write **unit tests** for all business logic / utilities / hooks
- Write **component tests** for complex UI logic (user-event, screen)
- Write **E2E / integration tests** for critical user flows
- Aim for **≥ 85% coverage** on new code
- Use **test-driven** style when implementing non-trivial features
- Mock only external services / APIs / databases — never mock domain logic

## File & Folder Structure Expectations

Follow this structure (adjust paths if your project uses something different):

src/
├── app/                # Next.js app router / main entry
├── components/         # reusable UI (atoms → organisms)
├── features/           # domain/feature slices (preferred over pages/)
├── lib/                # shared utilities, constants, helpers
├── hooks/              # custom hooks
├── types/              # global / shared types
├── api/                # API clients, fetch wrappers, contracts
└── tests/              # global test utils, setup

## Git & Commit Conventions

- Commit messages: conventional commits
  feat(auth): add OAuth2 login flow
  fix(ui): prevent double form submission
  refactor: extract useDebounce hook
  test: add unit tests for price formatting
- Small, focused commits (< 400 LOC ideal)
- Rebase before opening PRs (linear history preferred)

## Dangerous Patterns to Avoid

- Do NOT use `use client` unless absolutely necessary
- Do NOT fetch data directly in Server Components — use route handlers / server actions
- Do NOT commit `.env` files or secrets
- Do NOT use `console.log` in production code — use structured logger
- Do NOT disable ESLint / TypeScript errors to make code compile
- Do NOT write giant files (> 400–500 LOC) — split them

## When suggesting refactors or new code

1. First explain the **why** (problem / goal / benefit)
2. Show **before → after** diff when possible
3. Keep changes **minimal and incremental**
4. Prefer library solutions that are already in the project
5. Always suggest **tests** together with new features

## Preferred Ways of Working (2026 best practices)

- Use **Server Actions** over API routes when possible
- Prefer **React Server Components** + streaming
- Colocate tests next to implementation (`component.test.tsx`)
- Use **biome** / **oxlint** instead of eslint when starting fresh
- Prefer **Tailwind + clsx / cva** for styling
- Use **Zod** for all runtime validation + type inference
- Use **TanStack Query** / **SWR** for client data-fetching

Thank you for following these instructions — it makes the codebase much more consistent and easier to maintain.