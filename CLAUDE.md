# CLAUDE.md — Liquidity-dash

This file provides comprehensive guidance for AI assistants (Claude and others) working on the **Liquidity-dash** repository. It documents the project's intent, conventions, development workflows, and key decisions.

---

## Project Overview

**Liquidity-dash** is a financial dashboard application focused on liquidity monitoring and analysis. The project name suggests a real-time or near-real-time visualization of liquidity metrics, which may include:

- Asset/liability liquidity positions
- Cash flow projections
- Market depth and order book data
- Funding and collateral tracking
- Risk exposure summaries

> **Current state**: The repository was initialized on 2026-02-10 and currently contains only a `.gitkeep` placeholder. All architecture, stack, and conventions below should be treated as the intended direction until source code is added.

---

## Repository Layout (Target Structure)

Once the project is scaffolded, the expected directory layout is:

```
Liquidity-dash/
├── CLAUDE.md              # This file
├── README.md              # User-facing project overview
├── package.json           # Node dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── .env.example           # Template for environment variables
├── .gitignore
│
├── src/
│   ├── main.tsx           # Application entry point
│   ├── App.tsx            # Root component
│   ├── components/        # Reusable UI components
│   │   └── ...
│   ├── pages/             # Route-level page components
│   │   └── ...
│   ├── hooks/             # Custom React hooks
│   ├── lib/               # Utility functions and helpers
│   ├── services/          # API clients and data-fetching logic
│   ├── store/             # Global state management
│   ├── types/             # Shared TypeScript type definitions
│   └── styles/            # Global styles / theme tokens
│
├── tests/
│   ├── unit/              # Unit tests (co-located or here)
│   ├── integration/       # Integration tests
│   └── e2e/               # End-to-end tests
│
└── public/                # Static assets
```

---

## Tech Stack Conventions

Until `package.json` is added and the stack is locked in, default to the following choices unless the user specifies otherwise:

| Concern            | Preferred Choice                              |
|--------------------|-----------------------------------------------|
| Language           | TypeScript (strict mode)                      |
| UI Framework       | React 18+                                     |
| Build Tool         | Vite                                          |
| Styling            | Tailwind CSS + shadcn/ui (or similar)         |
| State Management   | Zustand (lightweight) or TanStack Query       |
| Routing            | React Router v6+                              |
| Charting/Viz       | Recharts or TradingView Lightweight Charts    |
| Testing            | Vitest + React Testing Library                |
| E2E Testing        | Playwright                                    |
| Linting            | ESLint with typescript-eslint                 |
| Formatting         | Prettier                                      |
| Package Manager    | npm (default) or pnpm                         |

---

## Development Workflow

### Branching Strategy

- `main` — production-ready code
- `develop` (if used) — integration branch
- `feature/<short-description>` — individual features
- `fix/<short-description>` — bug fixes
- `claude/<task-id>` — AI-generated branches (auto-generated)

**Never push directly to `main` without a pull request.**

### Scripts (once package.json exists)

```bash
npm run dev        # Start development server (hot reload)
npm run build      # Production build
npm run preview    # Preview production build locally
npm run test       # Run unit/integration tests
npm run test:e2e   # Run end-to-end tests
npm run lint       # Run ESLint
npm run format     # Run Prettier
npm run typecheck  # Run tsc --noEmit
```

### Before Committing

Run the following checks before creating any commit:

1. `npm run typecheck` — no TypeScript errors
2. `npm run lint` — no lint errors
3. `npm run test` — all tests pass
4. `npm run format` — code is formatted

---

## Code Conventions

### TypeScript

- Always use **strict mode** (`"strict": true` in tsconfig).
- Prefer `interface` over `type` for object shapes; use `type` for unions and primitives.
- Avoid `any`. Use `unknown` when type is uncertain, then narrow.
- Export types alongside their related implementations.
- Use `satisfies` operator for config objects when appropriate.

### React Components

- Use **functional components** exclusively.
- Co-locate component-specific styles, tests, and types in the same directory.
- Name component files with PascalCase: `LiquidityChart.tsx`.
- Keep components small and focused; extract logic to custom hooks.
- Avoid prop drilling beyond 2 levels — use context or state management.

### File Naming

| Artifact              | Convention                          |
|-----------------------|-------------------------------------|
| React components      | `PascalCase.tsx`                    |
| Hooks                 | `useFeatureName.ts`                 |
| Utilities/helpers     | `camelCase.ts`                      |
| Types                 | `featureName.types.ts`              |
| Test files            | `ComponentName.test.tsx`            |
| Constants             | `UPPER_SNAKE_CASE` (in `constants.ts`) |

### Imports

- Use absolute imports configured via `tsconfig.json` paths (e.g., `@/components/...`).
- Group imports: external libs → internal modules → relative imports → styles.
- Remove unused imports — never leave them.

---

## State Management Guidelines

- **Server state** (API data): TanStack Query (react-query) — cache, refetch, and invalidation built-in.
- **Client/UI state**: Component-local `useState`/`useReducer` first; lift to Zustand store only when shared across routes.
- **URL state**: Encode filter/sort/pagination in URL params via React Router.

---

## API & Data Fetching

- All API calls go through `src/services/` — never fetch directly from components.
- Use typed response interfaces in `src/types/`.
- Handle loading, error, and empty states explicitly in UI components.
- Use environment variables (prefixed `VITE_`) for API base URLs.

```ts
// Example service pattern
export async function fetchLiquidityPositions(date: string): Promise<LiquidityPosition[]> {
  const res = await fetch(`${import.meta.env.VITE_API_BASE_URL}/positions?date=${date}`);
  if (!res.ok) throw new Error(`Failed to fetch positions: ${res.status}`);
  return res.json();
}
```

---

## Testing Guidelines

- Write unit tests for all utility functions and custom hooks.
- Write integration tests for key user flows (filtering, date selection, export).
- Test components with React Testing Library; query by accessible roles/labels, not implementation details.
- Mock API calls with MSW (Mock Service Worker) in integration tests.
- Aim for meaningful coverage, not 100% line coverage.

---

## Environment Variables

Create a `.env` file based on `.env.example`. Never commit real credentials.

```bash
VITE_API_BASE_URL=https://api.example.com
VITE_APP_TITLE=Liquidity Dashboard
VITE_ENABLE_MOCK_DATA=false
```

---

## Git Commit Style

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]
```

**Types**: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`

**Examples**:
```
feat(chart): add liquidity waterfall chart component
fix(api): handle 401 response with token refresh
docs(claude): update CLAUDE.md with API conventions
chore: upgrade Vite to 5.x
```

- Subject line: imperative mood, ≤72 characters, no period at end.
- Reference GitHub issues: `Closes #12` or `Refs #34`.

---

## AI Assistant Guidelines

When working on this repository as an AI assistant:

1. **Read before editing** — always read existing files before modifying them.
2. **Minimal diffs** — only change what is asked; avoid reformatting unrelated code.
3. **No speculative features** — do not add features beyond what is explicitly requested.
4. **TypeScript first** — all new files must be TypeScript; no plain `.js` files in `src/`.
5. **Test coverage** — when adding or fixing a feature, add or update corresponding tests.
6. **Security** — never log or expose secrets; sanitize user inputs; avoid `dangerouslySetInnerHTML`.
7. **Accessibility** — use semantic HTML and ARIA attributes for all interactive elements.
8. **Branching** — develop on the branch specified in the task; never push to `main` directly.
9. **Commit and push** — after completing a task, commit with a descriptive message and push the branch.
10. **Ask before large refactors** — if a change would touch more than ~10 files or alter architecture, confirm intent first.

---

## Key Contacts & Resources

| Resource         | Location / Link                            |
|------------------|--------------------------------------------|
| Repository owner | jfollese                                   |
| Remote origin    | http://local_proxy@127.0.0.1:22921/git/jfollese/Liquidity-dash |
| Main branch      | `main`                                     |

---

*Last updated: 2026-02-27 — Repository is in initialization phase; update this file as the stack and structure are finalized.*
