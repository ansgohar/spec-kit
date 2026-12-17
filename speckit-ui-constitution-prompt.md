
<!--
SYNC IMPACT REPORT
==================
Version change: (unversioned template) → 1.0.0
Bump rationale: MAJOR — first ratified constitution; every placeholder replaced with
governing content derived from the team's "Next.js frontend best practices" checklist
(dated 2026-12-14, Abdalla Mahmoud).

Modified principles (template placeholder → new title):
  - [PRINCIPLE_1_NAME] → I. Component Contracts & Separation of Concerns
  - [PRINCIPLE_2_NAME] → II. Server-First Rendering
  - [PRINCIPLE_3_NAME] → III. Server-Side Data & Mutations
  - [PRINCIPLE_4_NAME] → IV. Performance Budget
  - [PRINCIPLE_5_NAME] → V. Security by Default (NON-NEGOTIABLE)

Added principles (beyond the 5 template slots):
  - VI. Resilient Rendering & Hydration Safety
  - VII. Accessible, Stable & Localized UI
  - VIII. SEO & Discoverability
  - IX. State Discipline

Added sections:
  - Project Structure & Styling Standards (was [SECTION_2_NAME])
  - Quality Gates & Development Workflow (was [SECTION_3_NAME])
  - Governance (filled)

Removed sections: none

Interpretations recorded:
  - "Put filters, tabs and search terms in the URL (security issue here)" → URL state
    retained, constrained to non-sensitive data and treated as untrusted input (Principle IX).
  - "middleware (called proxy in newer versions)" → this project runs Next.js 16.5.3,
    where the file is `proxy.ts`; the rule is written against `proxy`.
  - "get the secrets after authentication only from the backend or from the host" →
    Principle V, runtime secret retrieval rule.
  - "husky (lint, SonarQube, unit testing) before pushing to GitHub" → pre-push gate in
    Quality Gates section.

Templates reviewed (read at runtime; not modified by this command):
  ⚠ .specify/templates/plan-template.md — "Constitution Check" gate will now resolve against
    Principles I–IX; no edit required.
  ⚠ .specify/templates/spec-template.md — no constitution-specific fields; no edit required.
  ⚠ .specify/templates/tasks-template.md — task categories SHOULD cover a11y, i18n, SEO,
    error states and tests per this constitution; verify when generating tasks.

Follow-up TODOs: none. Ratification date set to first adoption (2026-12-17).
-->

# SDD UI Constitution

## Core Principles

### I. Component Contracts & Separation of Concerns

Logic and UI are kept apart, and components communicate only through their props.

- Logic (data shaping, effects, event orchestration) MUST live in custom hooks or container
  components; presentational JSX components MUST stay simple and free of business logic.
- Every component MUST declare a TypeScript `interface` for its props; that interface is the
  component's public contract.
- Consumers MUST interact with a component only through its props contract — no reaching
  into internals, refs to private state, or implicit globals.
- Composition via `children` MUST be tried before React Context to avoid prop drilling.
  Context is permitted only when composition demonstrably cannot solve the problem.

**Rationale**: Explicit contracts make components independently testable, replaceable and
reviewable, and keep the JSX layer trivial to reason about.

### II. Server-First Rendering

Components are React Server Components by default, and most MUST stay that way.

- `"use client"` MUST be applied at the smallest possible leaf. A page or layout MUST NOT
  become a Client Component because one element (e.g. a button) needs interactivity —
  extract that element into its own Client Component instead.
- Server Components that need to appear inside a Client Component MUST be passed in as
  `children` (or other slot props) so they remain server-rendered.
- Props crossing the server → client boundary MUST be small and serializable (plain data,
  no class instances, functions, or large payloads).
- Pages MUST be statically rendered unless they genuinely require request-time data.
- Shared UI (headers, sidebars, providers) MUST live in `layout.tsx` so it persists across
  navigation without re-rendering.
- Modals that need their own URL (e.g. a photo preview) MUST use intercepting routes.
- Internal navigation MUST use `next/link` to benefit from prefetching.
- `proxy.ts` (formerly middleware) MUST stay minimal and is limited to redirects, auth
  checks and locale detection.

**Rationale**: Server-first rendering ships less JavaScript, keeps secrets and heavy
dependencies off the client, and maximizes static rendering and caching.

### III. Server-Side Data & Mutations

Data is fetched on the server and changed through Server Actions.

- Data MUST be fetched in Server Components. Fetching in `useEffect` is prohibited except
  where no server alternative exists and the exception is justified in review.
- Independent requests MUST run concurrently (e.g. `Promise.all`), never sequentially.
- Slow regions MUST be wrapped in `<Suspense>` and routes MUST provide `loading.tsx` so
  content streams progressively.
- Every data access MUST have an explicit, documented caching/revalidation strategy; authors
  MUST know when the data they render is fresh.
- Client-side data needs (live updates, infinite scroll) MUST use TanStack Query or SWR —
  not hand-rolled fetch-in-effect logic.
- Forms and mutations MUST use Server Actions, with `useActionState` for pending and error
  states and `useOptimistic` where immediate feedback improves UX.

**Rationale**: Server data access removes client waterfalls and loading spinners, and Server
Actions give one secure, progressively-enhanced path for writes.

### IV. Performance Budget

Ship less JavaScript, load heavy parts late, and use the built-in Next.js primitives.

- Heavy components (modals, charts, editors) MUST be lazy-loaded with `next/dynamic`.
- New dependencies MUST have their size checked (e.g. bundlephobia) before being added, and
  the justification recorded in the PR.
- Large barrel `index.ts` files MUST NOT be used; import from the defining module.
- Bundle size MUST be inspected with the Turbopack bundle analyzer and enforced by the CI
  budget (see Quality Gates).
- Images MUST use `next/image` (never raw `<img>`), with explicit dimensions or `fill` plus
  `sizes`; the above-the-fold hero image MUST be marked high priority; remote images MUST be
  restricted to trusted hosts via `remotePatterns`.
- Fonts MUST load through `next/font`.
- Third-party scripts MUST load through `next/script` with an appropriate strategy;
  analytics and chat widgets MUST load after the page is interactive.
- `memo`/`useCallback` MUST only be added for a measured gain; rely on the React Compiler by
  default.
- Slow updates (e.g. filtering large lists) MUST use `useTransition` or `useDeferredValue`;
  search inputs MUST be debounced; very long lists MUST be virtualized (e.g. TanStack
  Virtual).

**Rationale**: Core Web Vitals degrade silently; explicit rules keep JavaScript, layout
shift and main-thread work within budget.

### V. Security by Default (NON-NEGOTIABLE)

Secrets stay on the server, and every action verifies its caller.

- Only environment variables prefixed `NEXT_PUBLIC_` may reach the browser; nothing secret
  may ever carry that prefix.
- Modules that must never run on the client MUST `import "server-only"`.
- Every Server Action MUST perform its own authentication and authorization check; a check
  in `proxy.ts` alone is insufficient.
- Secrets MUST be obtained at runtime, after authentication, only from the backend or the
  hosting platform's secret store — never committed to the repository, hard-coded, or
  bundled.
- Security headers and a Content Security Policy MUST be configured in `next.config`.
- All input from users, URLs and search params MUST be validated on the server before use.

**Rationale**: A Server Action is a public HTTP endpoint and the client bundle is public;
defense must exist at every entry point, not only at the edge.

### VI. Resilient Rendering & Hydration Safety

Every route has an error state, and server and client render identical HTML.

- Every route segment MUST be covered by an `error.tsx` boundary, and the app MUST provide
  `not-found.tsx` for missing resources.
- Render paths MUST NOT read non-deterministic or browser-only values (`Date.now()`,
  `Math.random()`, `window`, `localStorage`) directly.
- Browser-only components MUST be loaded with `dynamic(..., { ssr: false })` from a Client
  Component.

**Rationale**: Hydration mismatches and unhandled errors produce broken, flashing pages that
are hard to diagnose in production.

### VII. Accessible, Stable & Localized UI

Everyone can use the app, and the page never jumps, flashes or breaks in another language.

- Interactive elements MUST be real `<button>` and `<a>`/`Link` elements — never clickable
  `<div>`s.
- Every meaningful image MUST have descriptive alt text; decorative images use `alt=""`.
- All functionality MUST be operable by keyboard alone, with visible focus.
- `eslint-plugin-jsx-a11y` rules MUST be enabled and passing.
- Loading skeletons MUST match the final content's dimensions so layout does not shift.
- Dark mode MUST load without a white flash (e.g. via `next-themes`).
- Locale MUST be part of the URL (e.g. `/en/...`, `/ar/...`).
- Styles MUST use logical CSS properties (e.g. `margin-inline-start`, Tailwind `ms-*`/`me-*`)
  so right-to-left layouts work without overrides.

**Rationale**: Accessibility and RTL support are prohibitively expensive to retrofit; making
them defaults keeps every feature usable by every user from day one.

### VIII. SEO & Discoverability

Every page has metadata, and the site exposes a sitemap and robots file.

- Fixed pages MUST export static `metadata`; dynamic pages MUST implement
  `generateMetadata`.
- The `app` directory MUST contain `sitemap.ts` and `robots.ts`.
- Shareable pages MUST provide Open Graph images.
- Products, articles and similar content MUST include JSON-LD structured data.
- Each page MUST have exactly one `<h1>`, and heading levels MUST NOT skip.

**Rationale**: Search and social previews are product surface area; correct metadata and
semantic headings also directly benefit screen-reader users.

### IX. State Discipline

State stays local; shareable view state lives in the URL.

- State MUST live as close as possible to where it is used.
- Shareable, bookmarkable view state (filters, tabs, search terms) MUST be stored in URL
  search params — with these security constraints: search params MUST NOT contain secrets,
  tokens, PII or other sensitive data, and MUST be parsed and validated as untrusted input
  (schema-validated, never rendered unescaped or passed raw to queries).
- A global store (Zustand, Redux) MUST NOT be introduced without a documented need that
  local state, URL state, composition or context cannot meet.
- Derived values MUST be computed during render, not synchronized via `useEffect`.
- List `key`s MUST be stable identifiers, never array indexes.

**Rationale**: Local and URL state are simpler, shareable and survive reloads; but URLs are
logged, cached and shared, so they are never a safe place for sensitive data.

## Project Structure & Styling Standards

**Structure**

- Code MUST be organized by feature, not by file type.
- Components used across multiple features MUST live in a shared folder.
- Route groups `(group)` MUST be used to organize routes without affecting URLs.
- Non-route files inside `app/` MUST live in private folders (`_folder`).
- Imports MUST use path aliases (e.g. `@/components/...`) instead of deep relative paths
  (`../../../`).
- The team MUST maintain one written naming convention for files, components and hooks, and
  new code MUST follow it.

**Styling**

- Styling MUST use Tailwind CSS (the project default) or CSS Modules — one approach per
  feature, not mixed ad hoc.
- Runtime CSS-in-JS libraries MUST NOT be used; they are incompatible with Server
  Components.

**Tooling baseline**

- TypeScript `strict` mode MUST remain enabled.
- ESLint with the Next.js rule set plus Prettier MUST be configured and passing.

## Quality Gates & Development Workflow

**Testing**

- Components MUST be tested with Vitest and React Testing Library.
- Main user flows MUST be covered by Playwright end-to-end tests.

**Pre-push gate**

- Husky MUST run a pre-push hook that executes lint, a SonarQube analysis and the unit test
  suite; a push MUST be blocked if any of them fails.

**Continuous integration**

- CI MUST run Lighthouse and fail on regressions against agreed thresholds.
- CI MUST enforce a bundle-size budget and fail the build when it is exceeded.

**Production monitoring**

- Core Web Vitals (LCP, CLS, INP) MUST be tracked via `useReportWebVitals` or a monitoring
  tool.
- Runtime errors MUST be reported to an error-tracking service (e.g. Sentry).

**Review**

- Every pull request MUST be checked against this constitution; reviewers MUST cite the
  principle number when requesting changes.

## Governance

This constitution supersedes all other frontend practices for this project. Where a
guideline elsewhere conflicts with it, this document wins.

- **Amendments**: Proposed via pull request that modifies `.specify/memory/constitution.md`,
  states the motivation, and includes a migration plan for existing code where the change
  affects it. Amendments require approval from at least one maintainer.
- **Versioning**: Semantic versioning applies. MAJOR for removing or redefining a principle
  in a backward-incompatible way; MINOR for adding a principle or section or materially
  expanding guidance; PATCH for clarifications and wording fixes.
- **Compliance**: Every spec, plan and PR MUST be verified against these principles. The
  `/speckit-plan` Constitution Check gate MUST pass, or each deviation MUST be listed with
  its justification and the simpler alternative that was rejected.
- **Exceptions**: Any deliberate deviation MUST be documented inline (code comment
  referencing the principle) and in the PR description.
- **Runtime guidance**: Framework-version specifics MUST be checked against the installed
  Next.js docs in `node_modules/next/dist/docs/`, per `AGENTS.md`.

**Version**: 1.0.0 | **Ratified**: 2026-12-17 | **Last Amended**: 2026-12-17
