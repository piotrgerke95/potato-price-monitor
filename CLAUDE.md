@AGENTS.md

# Potato Price Monitor — Engineering Standards

## Tech Stack

- **Runtime**: Node.js 22 + TypeScript 5 (strict mode)
- **Framework**: Next.js 16 (App Router)
- **Styling**: Tailwind CSS 4
- **Package manager**: pnpm
- **CI**: GitHub Actions (lint, typecheck, format, build)

## Code Style

- Immutability by default — never mutate, always return new objects
- Small files (200–400 lines, 800 max)
- Small functions (<50 lines)
- No deep nesting (>4 levels)
- Use `@/*` path alias for imports from `src/`

## TypeScript

- Strict mode is enabled — do not weaken it
- Prefer `interface` for object shapes, `type` for unions/intersections
- No `any` — use `unknown` + type guards when needed
- Validate external data with Zod at system boundaries

## Formatting & Linting

- Prettier for formatting (run `pnpm format`)
- ESLint with next/core-web-vitals + next/typescript
- Check before commit: `pnpm lint && pnpm format:check && pnpm typecheck`

## Testing

- Minimum 80% coverage target
- TDD workflow: write test → fail → implement → pass → refactor
- Unit tests for utilities and business logic
- Integration tests for API routes
- E2E tests for critical user flows (Playwright)

## Git Conventions

- Commit format: `<type>: <description>` (feat, fix, refactor, docs, test, chore, perf, ci)
- Branch naming: `feat/`, `fix/`, `chore/` prefixes
- All PRs must pass CI before merge

## Project Structure

```
src/
├── app/          # Next.js App Router pages and layouts
├── components/   # Shared UI components
├── lib/          # Utilities, helpers, constants
└── types/        # Shared TypeScript types
```

## Security

- No hardcoded secrets — use environment variables
- Validate all user input
- Parameterized queries only (no string interpolation in SQL)
- No console.log in production code
