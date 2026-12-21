I am building a Next.js (App Router) frontend that talks to a separate backend.

Help me create a project constitution that defines the permanent engineering standards for this project. These rules must apply to every feature that will ever be developed.

The constitution should focus only on long-term project principles. Do not include feature-specific requirements, business rules, or implementation details for any individual feature.

Use the following project standards when creating the constitution. Our top priorities are security, performance, bundle size, testing, and a feature-based code structure with explicit contracts and enforced import rules.

## Technology Stack

Pin exact versions in `package.json` and commit the lockfile. Re-check npm before installing; use the newest patch of each line below.

- Node.js 26 LTS (26.15.0 or newer 26.x), locked with `"engines": { "node": ">=26 <27" }` and a `.nvmrc` containing `26`
- pnpm as the only package manager; pin its version with the `packageManager` field in `package.json`; CI installs with `pnpm install --frozen-lockfile`
- Next.js 16.5.x (16.5.2 or newer, which includes the 15 Dec 2026 security patch), App Router only
- React and React DOM 19.3.x, with `@types/react` and `@types/react-dom` on the latest 19.x
- TypeScript 6.0.x (not 7.x: typescript-eslint, used by `eslint-config-next/typescript`, does not support TypeScript 7 yet)
- Tailwind CSS 4.3.x with `@tailwindcss/postcss`
- TanStack Query 5.x for client-side server state
- Axios (latest stable, pinned) as the single HTTP client
- React Hook Form 7.x (7.83 or newer; version 8 is still beta) with `@hookform/resolvers` 5.x
- Zod 4.6.x for all schemas and validation
- i18next with react-i18next for translations
- DOMPurify for sanitizing any HTML that is rendered
- next-themes for dark mode
- GSAP for animations, only if animations are needed, and always lazy loaded
- A server-side OpenID Connect integration with Keycloak (for example Auth.js with the Keycloak provider; the exact library is recorded in an ADR). `keycloak-js` is not used, because tokens must never be handled in browser JavaScript
- ESLint 10.x (flat config) with `eslint-config-next` on the same version as `next`, plus `eslint-plugin-jsx-a11y` and an import-boundaries rule. Expect some peer-dependency warnings with ESLint 10; resolve them explicitly in pnpm configuration rather than ignoring them silently
- Prettier 3.10.x
- Husky for Git hooks
- Vitest 5.1.x with React Testing Library 16.3.x and `@testing-library/dom` for unit and component tests
- Playwright 1.66.x for end-to-end tests
- Storybook 11.x with `@storybook/nextjs-vite`, used for design-system documentation only (no Storybook story tests)
- SonarQube in the CI/CD pipeline
- Lighthouse CI in the pipeline

## Architecture

The code is organised by feature, every module talks to others only through an explicit contract, and import rules are enforced by tooling, not by convention.

- Use this top-level layout under `src/`:
  - `app/` — routes and Next.js special files only (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, route handlers). Route files stay thin: they compose features and contain no business logic.
  - `features/<feature-name>/` — everything that belongs to one feature: containers, hooks, API calls and query definitions, Zod schemas, types, and feature-specific components.
  - `design-system/` — the shared design system: pure UI components, design tokens, and shared types (see Design System).
  - `shared/` — cross-feature, non-UI code: the HTTP clients, i18n setup, configuration, shared hooks, and helpers (date, time, currency, number formatting).
- Every feature has one public entry file that re-exports only its contract: the components, hooks and types other code is allowed to use. Nothing else in the feature may be imported from outside it.
- This public entry is the only allowed barrel file. It re-exports the contract only, never a whole folder. Inside a feature, and everywhere else, import from the file directly.
- Import rules (enforced by ESLint and failing the build when broken):
  - `app/` may import from `features/` (public entries only), `design-system/`, and `shared/`.
  - A feature may import from `design-system/`, `shared/`, and another feature's public entry only. Deep imports into another feature are forbidden.
  - Circular dependencies between features are forbidden.
  - `design-system/` must never import from `features/`, `app/`, or the data layer in `shared/` (HTTP clients, TanStack Query, auth).
  - `shared/` must never import from `features/` or `app/`.
- Separate logic from UI: logic lives in custom hooks or container components; presentational components only render what they receive through props.
- Every component has a TypeScript interface for its props. That interface is its contract, and other code uses the component only through it.
- Pass `children` to compose components before adding context. Use React context only when composition is not enough.
- Use path aliases (for example `@/features/...`, `@/shared/...`) instead of deep `../../../` paths. The design system has its own dedicated alias (for example `@ds/...`) that points to `src/design-system`, so that moving it into a separate package later only changes the alias mapping, not the imports.
- Use route groups `(folder)` to organise routes without changing the URL, and private folders `_folder` for non-route files inside `app/`.
- Major architectural decisions are recorded as ADRs. The project does not use micro-frontends.

## Design System

- The design system contains pure UI components only: no data fetching, no API calls, no global state, no auth, no feature logic, and no business rules. All behaviour comes in through props and callbacks.
- The design system may also export shared TypeScript types from its own `types` folder.
- Design tokens (colours, spacing, typography, radii, shadows, breakpoints) are defined once, in CSS with Tailwind's `@theme`. That is the single source of truth; no token is hard-coded anywhere else, and no parallel JavaScript theme object duplicates it.
- Loading skeletons, empty states, error states, 404 and 500 pages, toasts/notifications, modals/dialogs, tables/lists, and the offline state UI are each built once in the design system and reused everywhere. Features must not create their own variants.
- Skeletons must match the layout of the real content so the page does not jump.
- Every design-system component is documented in Storybook with its props, variants and states, including dark mode and right-to-left.
- Before creating a new component, reuse or extend an existing design-system component.

## Server and Client Components

- Components are Server Components by default. Add `"use client"` only to the smallest component that needs browser APIs, state or event handlers; never mark a whole page or layout as client because one part needs it.
- Pass Server Components into Client Components as `children` so they stay on the server.
- Pass only small, serialisable data from server to client components. Never pass secrets, tokens, or more data than the client needs.
- Files that must never run on the client import `"server-only"`.
- Never use `Date.now()`, `Math.random()` or `window` directly in render; load browser-only components with `dynamic(..., { ssr: false })`. The server and client must render the same HTML.

## Rendering and Routing

- Make pages static where possible; render dynamically only when the data requires it.
- Put shared UI such as headers, sidebars and providers in `layout.tsx` so it does not re-render on navigation.
- Use `next/link` for all internal links.
- Use intercepting routes for modals that need their own URL.
- Keep the `proxy` (formerly middleware) small: only redirects, auth/session checks, locale detection, and security headers or CSP nonces.
- Every route segment that can fail has an `error.tsx`, and the app has a `not-found.tsx`. Both use the design-system error pages.

## Data and Network Layer

- Server Actions are not used. All reads and mutations go through the HTTP layer described here.
- Fetch on the server by default (SSR in Server Components). Fetch on the client with TanStack Query only when there is a client-side reason (user interaction, live updates, infinite scroll, client-side effects). Never fetch in `useEffect`.
- There is one server-side HTTP client (in `shared/`, marked `"server-only"`) and one browser HTTP client, both built on Axios with shared interceptors. No other code calls `fetch` or creates its own Axios instance for backend APIs.
- The interceptors are the only place that:
  - sets the base URL, common headers, `Accept-Language`, and a correlation ID;
  - attaches the access token (server side only);
  - applies timeouts;
  - converts every error into one typed application error shape;
  - handles `401` by triggering session refresh or re-authentication.
- Because tokens live only on the server, browser requests go to same-origin Next.js route handlers (a backend-for-frontend). These handlers check the session, attach the access token, and forward the request to the backend. The browser never calls the backend with a token directly.
- Every route handler checks authentication and authorisation itself; the check in `proxy` is not enough on its own.
- Define TanStack Query keys and query functions per feature, in the feature's API folder, through a single key factory per feature. Components never build query keys inline.
- Run independent server requests in parallel with `Promise.all`.
- Use `Suspense` and `loading.tsx` so the page streams content while slower parts load.
- Retries, timeouts and error display follow one shared policy; error, empty and loading states always use design-system components.
- Real-time data and file uploads will be decided later. When introduced, they must follow these same rules.

## Caching

- Never cache personal or confidential data in any shared cache: not in the Next.js server/data cache, not in a CDN, and not in browser storage.
- Personal data fetched on the server uses `no-store` (or the equivalent uncached path) and is rendered dynamically.
- Only general, non-confidential data (for example theme, language, and public reference data) may be cached on the server. Every cached item has an explicit revalidation time or tag.
- The TanStack Query cache is in memory only. It is never persisted to `localStorage`, `sessionStorage` or IndexedDB.
- Clear the entire TanStack Query cache on logout and on session expiry.
- Every team member must understand Next.js caching and revalidation; caching behaviour of a new route is stated in its spec.

## Forms and Validation

- All forms use React Hook Form through one central form utility in `shared/` that exposes everything a form needs (values, errors, change handlers, submit state). Features do not wire React Hook Form up differently.
- All validation uses Zod. A central validation module exports reusable building blocks (for example string, number, email, and object validators). Features compose these instead of writing new ones.
- A form's Zod schema is the single source of truth for both its validation and its TypeScript type (`z.infer`).
- Connect Zod to React Hook Form with `@hookform/resolvers`.
- Validation messages are translation keys, never hard-coded text.
- Client-side validation is for user experience only; the backend remains responsible for enforcing it.

## State Management

- Server data lives in the TanStack Query cache. Everything else is local state, kept as close as possible to where it is used.
- No global store (Zustand, Redux or similar) is added without an ADR that shows why local state and the query cache are not enough.
- The URL may hold only the current page number for pagination. Filters, search terms, sorting, tabs and any other state never go into the URL. This rule is non-negotiable for security reasons.
- Pagination follows one pattern everywhere: page number in the URL, a fixed page size, and the page sent to the backend when needed.
- Never use `useEffect` to derive values; calculate them during render.
- Use stable `key` values in lists, never the array index.

## Authentication and Authorisation

- Authentication uses Keycloak through a server-side OpenID Connect flow (Authorization Code with PKCE).
- Access and refresh tokens are kept on the server and in `httpOnly`, `Secure`, `SameSite` cookies. They are never readable by browser JavaScript and never stored in `localStorage` or `sessionStorage`.
- A route guard protects every non-public route and redirects users who are not signed in.
- Authorisation is permission-based. A single permission gate component and hook decide what pages, actions and buttons a user sees. Permissions are never checked with ad-hoc role comparisons inside features.
- Hiding a button is a user-experience choice, not a security control; the backend enforces every permission.
- Session expiry is defined by the backend. The frontend refreshes the session when it can; when it cannot, it clears all client state and sends the user to sign in, preserving where they were when it is safe.
- Validate all redirect and callback URLs against an allowlist to prevent open redirects.

## Security

- Use the current OWASP Top 10 as a minimum baseline. Review it when OWASP publishes an update, and turn relevant risks into enforceable project rules.
- Only environment variables prefixed with `NEXT_PUBLIC_` may reach the browser, and those must never contain secrets. Remember they are baked in at build time.
- Commit an `.env.example` listing every variable with a safe placeholder. Real `.env` files and secrets are never committed.
- Secrets are obtained only after authentication, from the backend or from the hosting environment, never from code or the client bundle.
- Set security headers in `next.config` (or in `proxy` where a per-request nonce is needed): Content Security Policy, `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and `frame-ancestors` (clickjacking protection).
- The production CSP must not allow `unsafe-eval`, and must not allow `unsafe-inline` for scripts. Use nonces or hashes for required inline scripts. Third-party origins are allowlisted explicitly.
- Never render untrusted HTML. When HTML must be rendered, sanitise it with DOMPurify first; `dangerouslySetInnerHTML` is allowed only with sanitised input.
- Route handlers that change data and use cookie-based sessions must be protected against CSRF (for example `SameSite` cookies plus an Origin check or a CSRF token).
- Allow only trusted image domains with `remotePatterns`.
- Never log, display or send to third parties tokens, secrets or personal data.
- Check a dependency's size, maintenance and security before adding it; run a dependency vulnerability audit in CI and block releases above the agreed severity.

## Performance and Bundle Size

- Ship as little client JavaScript as possible: keep components on the server, and lazy load heavy client components (modals, charts, editors, GSAP animations) with `next/dynamic`.
- Define a bundle-size budget and fail the CI build when it is exceeded.
- Analyse the bundle with Turbopack's bundle analyzer regularly and on any dependency change.
- Check a package's size on bundlephobia before adding it; prefer small, tree-shakeable packages.
- Follow these tree-shaking rules:
  1. Use ES module syntax (`import`/`export`), never `require`/`module.exports`.
  2. Import only what you need (for example `import { debounce } from "lodash-es"`, not the whole library).
  3. Prefer packages that ship ES modules (check for `"module"` or `"exports"` in their `package.json`).
  4. Avoid barrel files (the only exception is a feature's contract entry, as defined above). Import shared helpers and shared components (from `shared/` and `design-system/`) directly from their own file in hot paths, never through a folder-level `index.ts`.
  5. Mark side-effect-free code with `"sideEffects": false` in our own packages' `package.json`, listing CSS files as exceptions.
  6. Add large icon or UI libraries to `optimizePackageImports` in `next.config`.
  7. Keep code out of module top level; code that runs on import cannot be removed.
  8. Confirm the result with the bundle analyzer.
- Use `next/image` for all images, with explicit sizes or `fill` with `sizes`, and mark the main above-the-fold image as high priority.
- Load fonts with `next/font`.
- Load third-party scripts with `next/script` and the right strategy; load analytics and chat widgets only after the page is interactive.
- Use `memo` and `useCallback` only where profiling shows a measurable gain.
- Use `useTransition` or `useDeferredValue` for slow updates, debounce search inputs, and virtualise very long lists.

## Performance Monitoring

- Track Core Web Vitals (LCP, CLS, INP) with `useReportWebVitals`.
- Run Lighthouse in the CI pipeline three times per audited page and use the average score. Protected routes are audited using a script that signs in first.
- Define minimum Lighthouse and Web Vitals thresholds and fail the pipeline when they are not met.
- Error monitoring (for example Sentry) and analytics will be decided later. When added, they must load after the page is interactive, respect user consent, and never receive tokens or personal data.

## Internationalisation and Right-to-Left

- Supported locales: English (`en`, default and fallback), Arabic (`ar`), Russian (`ru`), French (`fr`), German (`de`) and Polish (`pl`).
- The locale is always in the URL (for example `/en/...`, `/ar/...`).
- Use i18next for every user-facing string, including validation messages, error messages, page titles and metadata. No hard-coded user-facing text.
- English is the source of truth and must contain every key. A missing key in another locale falls back to English for that key only.
- Set `lang` and `dir` on the `<html>` element for the active locale; Arabic renders right-to-left.
- Support right-to-left layouts with logical CSS properties (for example `ms-*`/`me-*`, `margin-inline-start` instead of `margin-left`). Never use left/right-specific spacing or positioning for layout.
- Format dates, times, numbers and currency only through the shared helpers, which use `Intl` with the active locale.
- Machine identifiers (codes, keys, enum values) never depend on locale.
- Test every supported locale and the right-to-left layout for each design-system component and main user flows.

## UI and UX

- Dark mode is supported everywhere and loads without a flash of the wrong theme, using `next-themes`. Every token defines a value for light and dark modes.
- The app works on all modern browsers, supporting the minimum standard versions agreed by the team and recorded in a `browserslist` configuration.
- Responsive layouts follow the design and the design-system breakpoints, mobile-first.
- Detect offline and slow-network conditions in JavaScript and show the design-system offline state; requests have timeouts and a clear retry path.
- Feature availability (feature flags) comes from a backend API response. Features check availability through one shared hook; flags are never hard-coded.
- Animations respect `prefers-reduced-motion`.
- Icons: the icon approach (SVG components are under consideration) will be decided later. Whatever is chosen must be accessible and tree-shakeable.

## Accessibility

- Follow WCAG 2.2 level AA as the minimum standard.
- Use real buttons and links, never clickable `div`s.
- Every image has useful `alt` text (empty `alt` for decorative images).
- The whole app works with a keyboard, with visible focus states and correct focus management in modals.
- Colour contrast meets the standard in both light and dark modes.
- `eslint-plugin-jsx-a11y` rules are enabled and errors fail the build.

## SEO

- Use the built-in Metadata API: the static `metadata` export for fixed pages and `generateMetadata` for dynamic ones. Do not use `next-seo`.
- Provide `sitemap.ts` and `robots.ts` in the `app` folder, Open Graph images for shareable pages, and JSON-LD structured data where it applies.
- Metadata is localised, and alternate-language links are provided for every locale.
- One `h1` per page, with correct heading order.
- Protected and personal pages are never indexed.

## Clean Code Standards

- Names clearly express intent without needing a comment.
- Components and functions are small and do one thing. A long component is a signal to split it.
- Every module has a single responsibility.
- No magic numbers or strings: use named constants, enums or union types.
- No dead code: remove commented-out code, unused exports, unused imports and unreachable branches.
- Limit nesting with early returns and extraction.
- Do not duplicate logic: extract shared logic before it is used a second time.
- Comments explain why, not what.
- Prefer composition over inheritance and over configuration-heavy components.
- Do not add a library without a clear, documented need.
- Apply the Boy Scout Rule: leave every file slightly cleaner than you found it.

## TypeScript and Code Quality

- TypeScript `strict` mode is on. `any` is not allowed; use `unknown` and narrow it.
- Data from outside the app (API responses, URL parameters, storage) is typed and, where it affects behaviour, validated with Zod at the boundary.
- Follow the Next.js file conventions. Components use PascalCase, hooks start with `use`, and file-naming rules are agreed once and enforced by lint.
- Use ESLint (Next.js rules, accessibility rules, import-boundary rules) and Prettier. Lint and format errors fail the build.
- Husky runs lint, type checking and unit tests before pushing to the repository.
- SonarQube runs only in the CI/CD pipeline, and its quality gate must pass before merging.

## Testing

- Vitest with React Testing Library is used for unit and component tests: helpers, validators, schemas, hooks, and design-system and feature components.
- Playwright is used for end-to-end tests of the main user flows across pages, including authentication, permission-based access, every supported locale, right-to-left layout, and dark mode.
- Async Server Components cannot be unit tested; cover them with Playwright end-to-end tests.
- Storybook is documentation only; components are tested with Vitest, not with Storybook tests.
- Put unit and component tests next to the code they test (`*.test.ts` / `*.test.tsx`), and end-to-end tests in a dedicated `e2e/` folder.
- Test what the user sees and does, not implementation details.
- Tests must be readable, isolated, deterministic and self-contained, with no shared mutable state between tests and no real backend calls in unit or component tests.
- Every bug fix includes a test that would have caught it.
- Include security-focused tests: route protection, permission gates, no tokens reaching the client, sanitisation of rendered HTML, and the URL holding only the page number.
- Measure coverage with Vitest and enforce it in CI: at least 80% line coverage and 70% branch coverage across production code.
- Exclude only generated code and trivial boilerplate from coverage, and document every exclusion.
- Coverage thresholds are minimum safeguards, not goals; never lower them without a documented justification.

## Configuration and Deployment

- The app is self-hosted. DevOps owns the hosting and deployment setup; the app must stay deployable as a standard Node.js server and must not depend on any one hosting provider's features.
- All environment-specific values come from environment variables, never from committed code.
- Builds are reproducible: pinned Node.js and pnpm versions, a frozen lockfile, and the same commands locally and in CI.
- After any upgrade, run the build, lint and all tests before merging.

## CI Quality Gates

Every pull request must pass, in CI: install with a frozen lockfile, type check, lint, format check, unit and component tests with coverage thresholds, Playwright end-to-end tests, the production build, the bundle-size budget, Lighthouse thresholds, the dependency vulnerability audit, and the SonarQube quality gate.

## General Principles

Create a constitution that enforces consistency, maintainability, readability, testability, security, performance, and long-term scalability for a production-grade Next.js frontend.

The constitution must treat the feature-based architecture with explicit contracts, the enforced import rules, the pure-UI design system, and the server-first rendering model as non-negotiable constraints. Every future feature generated by GitHub Spec Kit should automatically follow these standards without exception.

Write the constitution in Spec Kit's format: numbered core principles, each with clear MUST / SHOULD rules and a short rationale; then additional constraints, the development workflow and quality gates, and a governance section. The governance section should cover how the constitution is amended (through an ADR and team review), how it is versioned (semantic versioning with a ratification date and a last-amended date), and how compliance is checked in every spec, plan and pull request.

## Optional Project Discovery

The project type and most engineering defaults are already defined above. Do not ask questions whose answers are already specified. Ask only about unresolved choices that would materially change a permanent project standard, and ask any needed questions together in one concise, structured list.

If clarification is useful, ask:

1. Which server-side Keycloak/OpenID Connect library should be used (for example Auth.js)?
2. What are the bundle-size budget and the minimum Lighthouse and Web Vitals thresholds?
3. Which minimum browser versions should be supported?

If the user does not answer or declines, retain the stated defaults, mark these items as "to be decided by ADR", and proceed without blocking constitution generation. Incorporate explicit answers where applicable, but identify conflicts with the established security, performance and architecture principles instead of silently creating contradictory requirements.
