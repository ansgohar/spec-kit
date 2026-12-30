I am building a Next.js (App Router) frontend that talks to a separate backend. The product is a trading platform: users place orders, watch live market data, and manage funds, and some screens stay open for hours. Correct handling of money values, safe mutations, and the behaviour of long-running live screens are therefore permanent concerns, not feature details.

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
- shadcn/ui through the `shadcn` CLI 4.x (4.24.1, the latest stable at the time of writing, or a newer 4.x patch), run with a pinned version (for example `pnpm dlx shadcn@4.24.1 add <component>`), never `@latest`. shadcn/ui is not a runtime dependency: the CLI copies component source into the design system, and only the libraries those components need (for example their headless primitives, `class-variance-authority`, `clsx` and `tailwind-merge`) are added to `package.json`, pinned like every other dependency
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
- Storybook 11.x with `@storybook/nextjs-vite`, used for design-system documentation only (no Storybook story tests), plus the official docs addon `@storybook/addon-docs` pinned to the same version as `storybook`
- SonarQube in the CI/CD pipeline
- Lighthouse CI in the pipeline

## Architecture

The code is organised by feature, every module talks to others only through an explicit contract, and import rules are enforced by tooling, not by convention.

- Use this top-level layout under `src/`:
  - `app/` — routes and Next.js special files only (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, route handlers). Route files stay thin: they compose features and contain no business logic.
  - `features/<feature-name>/` — everything that belongs to one feature: containers, hooks, API calls and query definitions, Zod schemas, types, and feature-specific components.
  - `design-system/` — the shared design system: pure UI components, design tokens, and shared types (see Design System).
  - `shared/` — cross-feature, non-UI code: the HTTP clients, i18n setup, configuration, the storage module, shared hooks, and helpers (date, time, currency, number formatting).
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
- No UI is created in advance. Every UI component, page layout and visual state (including loading skeletons, empty states, error states, 404 and 500 pages, toasts/notifications, modals/dialogs, tables/lists, and the offline state UI) is built only when a screen design for it is provided or it is explicitly requested in a prompt. Its look comes from that design or request, never from guesses, and no extra components, variants or states are added beyond what was asked for.
- Placeholders until a design exists: when another rule in this constitution needs a piece of UI that has not been designed or requested yet (for example error and not-found pages, loading states, the offline state, the idle-timeout warning, or the pending state of a submit control), the behaviour is still implemented, but its UI is not designed. Use Next.js's built-in default where one exists; otherwise render a minimal placeholder: native semantic HTML with translated plain text, no invented layout, colours, icons or variants, and still accessible. Every placeholder is marked with one agreed comment tag (for example `// PLACEHOLDER: awaiting design`) so all of them can be found, and it is replaced by the design-system component once its design arrives. Placeholders are not added to the design system or to Storybook.
- Design system first: when a design or request for a new UI component arrives, the component is built in the design system first, using dummy data, before any feature uses it. The order is always: build (or extend) the component in the design system, write its JSDoc, add a Storybook story for every new state or option, check its component page (one sidebar entry, the correct import line, usage code, one section per case with correct JSX, and a complete API Reference), and only then import it into the feature. Features never build a UI component locally and move it into the design system later.
- Phased UI implementation: every UI implementation (a new page, screen or UI change) starts with Phase 1, which builds only the new or extended UI components the design needs, in the design system and Storybook, following the design-system-first order above (component with dummy data, JSDoc, a story for every state and option, its checked component page, tests). Phase 1 contains no feature, data or page code. The next phases complete the page: feature logic, hooks, API calls and schemas, composing the design-system components in the feature and route, and end-to-end tests. A later phase starts only when Phase 1 is complete, and every Spec Kit plan and task list for UI work follows this order. If the design needs no new or changed component, Phase 1 records that and the work continues with the page.
- Before creating a new component, check whether it looks like or behaves like an existing design-system component. If it does, update that component (for example with a new prop or variant) instead of creating a new one, and keep its existing behaviour working for every current use. This applies to tables and all other shared components. If it is not similar to any existing component, notify the developer before creating it: state that a new design-system component will be created, give its name, and name the existing components that were considered and why none fits. Then create it in the design system as part of Phase 1 (see Phased UI implementation). This includes adding a new shadcn/ui component.
- Every new design-system component gets one Storybook page with a story for each of its states and options, and every change to an existing component updates its stories and page in the same change.
- UI components are built with Tailwind CSS together with shadcn/ui: start from the matching shadcn/ui component when one exists, and style everything with Tailwind utility classes that use the design tokens. No other styling approach (CSS modules, CSS-in-JS, inline `style` objects, or another component library) is used without an ADR.
- shadcn/ui is the starting point for design-system components. Its `components.json` points every alias (components, `ui`, `lib`, `hooks`, `utils`) into `src/design-system` through the `@ds` alias, so generated code never lands in `features/`, `app/` or `shared/`. Features never run the shadcn CLI or import from a shadcn registry directly; they use the design-system component.
- Once generated, a shadcn component is our own code and follows every rule in this constitution: pure UI, a props interface, design tokens only, logical CSS properties for right-to-left, accessibility, a Storybook story, and tests. Generated code is reviewed and adapted before it is merged, not accepted as-is.
- Only the shadcn components the app actually uses are added. Re-running the CLI to update a component is a reviewed change that keeps our adaptations and existing behaviour.
- shadcn's theme variables live in the same Tailwind `@theme` CSS as every other token. Its dark-mode selectors use the `data-theme="dark"` attribute on `<html>`, not a `.dark` class (see UI and UX).
- The icon library shadcn suggests is not adopted by default; icons follow the icon decision recorded by ADR (see UI and UX).
- Design tokens (colours, spacing, typography, radii, shadows, breakpoints) are defined once, in CSS with Tailwind's `@theme`. That is the single source of truth; no token is hard-coded anywhere else, and no parallel JavaScript theme object duplicates it.
- Theme changes switch only the colour tokens and theme variables. Spacing, font sizes and other typography, radii and breakpoints are the same in every theme.
- Breakpoints follow the design. Until the design defines its own, Tailwind's default breakpoints are used; when they change, they are changed once in `@theme`.
- Once built, loading skeletons, empty states, error states, 404 and 500 pages, toasts/notifications, modals/dialogs, tables/lists, and the offline state UI each exist once in the design system and are reused everywhere. Features must not create their own variants.
- When skeletons are designed and built, they must match the layout of the real content so the page does not jump.
- Every design-system component is documented on its single Storybook page, with every variant and state, including dark mode, right-to-left, and mobile and desktop widths, shown as its own story (see Storybook: one page per component).

### Storybook: one page per component (shadcn/ui-style layout)

Storybook stays documentation-only: components are tested with Vitest, never with Storybook story tests.

#### Setup

- Storybook uses `@storybook/nextjs-vite` and the official docs addon `@storybook/addon-docs`, both pinned to the same version as `storybook`.
- Docs mode is set in `.storybook/main.ts` with `docs: { docsMode: true }`, so it applies however Storybook is started (package script, direct CLI or editor extension). The `storybook` and `build-storybook` scripts also pass `--docs`.
- Each design-system component appears in the sidebar as exactly one entry. Clicking it opens the component's single page with every case. There are no per-story links and no separate "Docs" entry.
- The `autodocs` tag is set once, project-wide in `.storybook/preview.tsx`, never per story.
- The Storybook toolbar switches theme and text direction the same way the app does (see UI and UX). A story that fixes its theme or direction (for example a Dark or Right to left story) renders that way on the component page, in both the dev server and the static build. If a CSS minifier or optimiser in the Storybook build would rewrite theme colours so that a story-level theme stops working, it is turned off for the Storybook build only, never for the app build.

#### Page layout

Every component page uses one shared page template, defined once in `.storybook/`. Stories never build their own page layout. The page shows, in this order:

1. the component name and its description, taken from the component's JSDoc;
2. the main story's preview, with its code underneath;
3. **Usage**: a code block with the exact import line (for example `import { Button } from "@ds/components/button/button";`), then a code block with only the JSX for the main case;
4. one section per remaining story, in file order: a heading with the story name, the story's JSDoc sentence if it has one, the preview, then the JSX for that case with its own props;
5. **API Reference**: the props table, with type, default, description and a live control for every prop;
6. an "On this page" list beside the content, linking to every section.

#### Code blocks

- Code blocks are dark, show line numbers and have a copy button.
- They show only the JSX a developer writes: never the story's imports, a `const Story = () => (...)` wrapper, `meta.story(...)` or `render:` plumbing.
- The main usage code follows the API Reference controls: changing a prop updates the code at once.
- Code longer than 10 lines starts folded behind a "View code" button.
- The import line is worked out from the story file's location and the component name, so a new component needs no setup. A story whose import does not follow that pattern (for example an icon set with many named exports) states its import line and example code through one documented story parameter. A page with no single component may hide API Reference through the same parameter.

#### Writing stories

- Every state, variant and option of a component is its own story, so it gets its own section with its own code. Theme cases (Light, Dark), direction cases (Right to left) and viewport cases (Mobile) are stories too.
- A story file's `component` is always the real design-system component, never a wrapper written inside the story. The props table, import line and code are generated from it.
- Each case is described by `args`, so its code shows exactly the props it uses. A custom `render` is used only when a case needs layout around the component (for example a width container), and the component itself still appears in the render.
- A showcase story built from a helper written inside the story file (for example all variants side by side) shows its preview only, because its code cannot be reused. Every case it displays also exists as its own args-based story.
- A controlled component (one that takes `value` and `onValueChange`, or similar) stays interactive by updating the story's args from a story decorator, so the code shown contains only the component.
- A prop whose example value is a React element (an icon, a button) has its API Reference control turned off with `argTypes: { <prop>: { control: false } }`. The row and its description stay.
- Every exported component, every prop in its props interface, and every story that needs explanation has a JSDoc comment written for someone using the component. HTML-like text (for example `<button>`) is written in backticks so it displays.

#### Workflow and quality gates

- The design-system-first order is: build or extend the component in the design system, write its JSDoc, add a story for every new state or option, check its page, and only then use it in a feature. Checking the page means confirming one sidebar entry, the correct import line, usage code, one section per case with correct JSX, and a complete API Reference.
- Every change to a design-system component updates its stories and page in the same change.
- `build-storybook --docs` runs in CI and must succeed. It checks that every story and page builds, not component behaviour.
- Pull request review checks that:
  - each changed component still has exactly one sidebar entry;
  - its page shows every state and option as its own section with correct JSX code;
  - no section shows story plumbing;
  - its JSDoc and API Reference are complete.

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
- When a new page is added, it is linked in the header and the footer wherever a similar link already exists. Navigation links follow the same permission gate and feature-flag rules as the page they point to.
- Use intercepting routes for modals that need their own URL.
- Keep the `proxy` (formerly middleware) small: only redirects, auth/session checks, locale detection, and security headers or CSP nonces.
- Every route segment that can fail has an `error.tsx` (so errors are caught, reported to error monitoring and can be retried), and the app has a `not-found.tsx`. Both render the design-system error pages once those are designed, and a placeholder until then (see Design System).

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
- Define TanStack Query keys and query functions per feature, in the feature's API folder, through a single key factory per feature. Components never build query keys inline. Every key for locale-dependent data includes the active locale.
- Run independent server requests in parallel with `Promise.all`.
- Use `Suspense` so the page streams content while slower parts load. Loading UI (`loading.tsx` and `Suspense` fallbacks) uses the design-system skeletons once they are designed; until then, fallbacks render nothing or a placeholder, never an invented skeleton.
- Timeouts and error display follow one shared policy; error, empty and loading states always use design-system components, or a placeholder until those are designed (see Design System).
- Retries follow one shared policy that treats reads and writes differently, because an automatic retry of a `POST` can place an order twice:
  - Only idempotent requests (`GET`) are retried automatically.
  - Mutations (`POST`, `PUT`, `PATCH`, `DELETE`) are never retried automatically unless they carry an idempotency key that the backend uses to deduplicate them (for orders, a client-generated `clientOrderId`). The key is created once per user intent and reused for every retry of that intent.
  - TanStack Query mutations default to `retry: 0`, and the HTTP interceptors never replay a mutation that has no idempotency key, including after a `401` session refresh.
- Every submit button prevents double submits and shows a clear pending state while the request is in flight. Double-submit prevention and the pending flag live in the shared form utility (logic only, no UI), not re-implemented per feature. The design-system button shows the pending state once it is designed; until then, the submit control is a native `<button>` that is disabled while pending.
- There is no optimistic final state for orders or any other action that moves money. The UI may show a pending state, but it shows the final outcome (for example placed, filled, rejected, completed) only after the server's response or a server event confirms it.
- Real-time data and file uploads will be decided later. When introduced, they must follow these same rules.

## Caching

- Never cache personal or confidential data in any shared cache: not in the Next.js server/data cache, not in a CDN, and not in browser storage.
- Personal data fetched on the server uses `no-store` (or the equivalent uncached path) and is rendered dynamically.
- Only general, non-confidential data (for example theme, language, and public reference data) may be cached on the server. Every cached item has an explicit revalidation time or tag.
- The TanStack Query cache is in memory only. It is never persisted to `localStorage`, `sessionStorage` or IndexedDB.
- Clear the entire TanStack Query cache on logout and on session expiry, in every open tab of the app, not only the current one (see the multi-tab rule in Authentication and Authorisation).
- Every team member must understand Next.js caching and revalidation; caching behaviour of a new route is stated in its spec.

## Forms and Validation

- All forms use React Hook Form through one central form utility in `shared/` that exposes everything a form needs (values, errors, change handlers, submit state). Features do not wire React Hook Form up differently.
- All validation uses Zod. A central validation module exports reusable building blocks (for example string, number, email, and object validators). Features compose these instead of writing new ones.
- A form's Zod schema is the single source of truth for both its validation and its TypeScript type (`z.infer`).
- Connect Zod to React Hook Form with `@hookform/resolvers`.
- Validation messages are translation keys, never hard-coded text.
- Client-side validation is for user experience only; the backend remains responsible for enforcing it.
- Money fields follow the rules in Money and Numeric Values: they are validated as strings, never as numbers.

## Money and Numeric Values

- Prices, amounts, quantities, balances, fees and rates come from the backend as strings and stay strings in the frontend. They are never turned into JavaScript numbers: no `Number(...)`, `parseFloat`, `parseInt`, unary `+value`, arithmetic, or `z.coerce.number()` on them. This is the most common way precision bugs come back.
- Calculations on money (totals, fees, conversions, rounding) happen on the backend. If a screen genuinely needs a numeric value (for example to plot a chart), the backend supplies it as a separate field for that purpose, or a decimal library is approved through an ADR.
- In Zod schemas, money fields are `z.string()` (with a format check where useful), never `z.number()` and never `z.coerce`. Amount inputs keep the user's text as a string and send it to the backend as a string.
- Money values use branded string types, for example `type DisplayAmount = string & { readonly __brand: "DisplayAmount" }`, created only by the Zod schema at the API boundary, so the compiler rejects using them as numbers or mixing them with plain strings.
- A lint rule fails the build when `Number(...)`, `parseFloat`, `parseInt`, unary `+` or `z.coerce.number()` is applied to a money value or used in money-related schemas. Any exception needs a documented review.
- Formatting depends on the locale, so the backend formats display amounts using the `Accept-Language` header that the interceptor sends on every request, and the frontend renders them as received. The backend uses the same numbering-system decision as the frontend formatters (see Internationalisation and Right-to-Left).
- Because cached values are already formatted for one locale, the active locale is part of the TanStack Query key for all locale-dependent data, and switching locale refetches it instead of showing values in the old format.

## State Management

- Server data lives in the TanStack Query cache. Everything else is local state, kept as close as possible to where it is used.
- No global store (Zustand, Redux or similar) is added without an ADR that shows why local state and the query cache are not enough.
- The URL may hold only the current page number for pagination. Filters, search terms, sorting, tabs and any other state never go into the URL. This rule is non-negotiable for security reasons.
- Pagination follows one pattern everywhere: page number in the URL, a fixed page size, and the page sent to the backend when needed.
- Never use `useEffect` to derive values; calculate them during render.
- Use stable `key` values in lists, never the array index.

## Browser Storage

- Browser storage (`localStorage` and `sessionStorage`) is read and written only through one shared storage module in `shared/`. No other code accesses `localStorage` or `sessionStorage` directly; a lint rule fails the build when it does.
- The storage module keeps an allowlist of storage keys. A key that is not on the allowlist cannot be read or written.
- Every allowed key has its own Zod schema. Values are validated before they are written, and parsed when they are read; an invalid or missing value is discarded and replaced by the key's default.
- Only non-sensitive preferences (for example the chosen theme) may be stored. Tokens, personal data, confidential data and server data are never stored in the browser (see Caching and Authentication and Authorisation).
- A storage key written by a library (for example the theme key used by `next-themes`) is also registered on the allowlist with its schema, so the allowlist always lists every key the app uses.

## Authentication and Authorisation

- Authentication uses Keycloak through a server-side OpenID Connect flow (Authorization Code with PKCE).
- Access and refresh tokens are kept on the server and in `httpOnly`, `Secure`, `SameSite` cookies. They are never readable by browser JavaScript and never stored in `localStorage` or `sessionStorage`.
- A route guard protects every non-public route and redirects users who are not signed in.
- Authorisation is permission-based. A single permission gate component and hook decide what pages, actions and buttons a user sees. Permissions are never checked with ad-hoc role comparisons inside features.
- Hiding a button is a user-experience choice, not a security control; the backend enforces every permission.
- Session expiry is defined by the backend. The frontend refreshes the session when it can; when it cannot, it clears all client state and sends the user to sign in, preserving where they were when it is safe.
- An idle timeout signs the user out after a period of inactivity, with a visible warning shortly before (a placeholder until the warning is designed; see Design System). The duration is set by backend or security policy and recorded in an ADR, never hard-coded per feature. Activity in any open tab counts, so an active tab keeps the session alive for the others.
- Session state is synchronised across tabs with `BroadcastChannel`: logout, session expiry or idle timeout in one tab clears the TanStack Query cache and all client state in every tab and sends each tab to sign in. Messages carry only the event type, never tokens or personal data.
- Sensitive actions require step-up authentication (a fresh re-authentication through Keycloak, for example with a second factor) immediately before they run. Examples are withdrawals, creating or revealing API keys, and changing security settings. The list of sensitive actions is kept in one place, the backend enforces step-up, and the frontend only triggers the flow. After step-up, the action is never replayed automatically; the user confirms it again.
- Validate all redirect and callback URLs against an allowlist to prevent open redirects.

## Security

- Use the current OWASP Top 10 as a minimum baseline. Review it when OWASP publishes an update, and turn relevant risks into enforceable project rules.
- Only environment variables prefixed with `NEXT_PUBLIC_` may reach the browser, and those must never contain secrets. Remember they are baked in at build time.
- Commit an `.env.example` listing every variable with a safe placeholder. Real `.env` files and secrets are never committed.
- Secrets are obtained only after authentication, from the backend or from the hosting environment, never from code or the client bundle.
- Set security headers in `next.config` (or in `proxy` where a per-request nonce is needed): Content Security Policy, `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and `frame-ancestors` (clickjacking protection).
- The production CSP must not allow `unsafe-eval`, and must not allow `unsafe-inline` for scripts. Use nonces or hashes for required inline scripts (including the `next-themes` script that sets the theme before paint). Third-party origins are allowlisted explicitly.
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
- Whether to enable the React Compiler (supported by React 19 and Next.js 16) is decided once and recorded in an ADR. If it is enabled, do not add manual `memo`, `useMemo` or `useCallback` unless profiling shows the compiler is not enough. If it is not enabled, use them only where profiling shows a measurable gain.
- Use `useTransition` or `useDeferredValue` for slow updates, debounce search inputs, and virtualise very long lists.

## Performance Monitoring

- Track Core Web Vitals (LCP, CLS, INP) with `useReportWebVitals`.
- Run Lighthouse in the CI pipeline three times per audited page and use the average score. Protected routes are audited using a script that signs in first.
- Define minimum Lighthouse and Web Vitals thresholds and fail the pipeline when they are not met.
- Lighthouse only measures page load, not a trading screen that runs for hours. Long-running and live screens also have runtime budgets:
  - INP is measured on heavy interactive screens, both in the field (`useReportWebVitals`) and in Playwright tests that perform real interactions, not only on page load.
  - Live screens track a runtime metric such as update-to-paint latency (the time from a data update arriving to it being painted), with a defined threshold.
  - Memory and leak checks cover sessions that stay open for a long time: a soak test keeps live screens open and checks that heap size, DOM node count, listeners, timers and subscriptions stay stable. Every subscription, timer and listener is cleaned up when its component unmounts.
  - Runtime checks run in CI (soak tests at least before every release) and fail when thresholds are not met.

## Observability

- Error monitoring (for example Sentry; the tool is chosen by ADR) and correlation IDs are required before the first production release; they are not optional extras.
- The HTTP interceptors generate a correlation ID for every request from day one. It is included in the typed application error and in error reports, so any error a user sees can be traced to backend logs.
- Personal data, tokens and secrets are masked or removed before any event leaves the app (for example in the SDK's before-send hook), with server-side scrubbing as a second layer. Masking is covered by tests.
- The error monitoring client loads without blocking rendering. Analytics will be decided later; when added, it must load after the page is interactive, respect user consent, and never receive tokens or personal data.

## Internationalisation and Right-to-Left

- Supported locales: English (`en`, default and fallback), Arabic (`ar`), Russian (`ru`), French (`fr`), German (`de`) and Polish (`pl`).
- The locale is always in the URL (for example `/en/...`, `/ar/...`).
- Use i18next for every user-facing string, including validation messages, error messages, page titles and metadata. No hard-coded user-facing text.
- English is the source of truth and must contain every key. A missing key in another locale falls back to English for that key only.
- Set `lang` and `dir` as attributes on the `<html>` element for the active locale (never as CSS classes); Arabic renders right-to-left.
- Support right-to-left layouts with logical CSS properties (for example `ms-*`/`me-*`, `margin-inline-start` instead of `margin-left`). Never use left/right-specific spacing or positioning for layout.
- Format dates, times, numbers and currency produced by the frontend only through the shared helpers, which use `Intl` with the active locale. Money values formatted by the backend are rendered as received (see Money and Numeric Values).
- `Intl` with `ar` may display Arabic-Indic digits. The numbering system for each locale (for example `ar-u-nu-latn` for Latin digits in Arabic) is decided once in an ADR, applied only inside the shared formatters, and used by the backend as well. No component passes its own locale or numbering options to `Intl`.
- Numbers, prices, quantities, percentages, signs and currency symbols shown in right-to-left text are wrapped in `<bdi>` or an element with `dir="ltr"`, through a design-system component, so they do not reorder. That component has no visual design of its own and is created when the first screen that shows such values is built.
- Charts, order books, price ladders and other numeric grids keep a left-to-right layout in every locale; only the surrounding interface follows the active direction.
- Machine identifiers (codes, keys, enum values) never depend on locale.
- Test every supported locale and the right-to-left layout for each design-system component and main user flows.

## UI and UX

- Theme, language and text direction are set as attributes on the `<html>` element (`data-theme`, `lang`, `dir`), never as CSS classes. `next-themes` is configured with `attribute="data-theme"`, and Tailwind's `dark` variant is bound to that attribute (for example `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));`), so styles depend on the attribute rather than on a class.
- Only two themes exist: light and dark. There is no "system" option in the interface. On a user's first visit, the operating-system preference (`prefers-color-scheme`) sets the starting theme; after that the user switches between light and dark, and their choice is remembered through the storage module and used from then on.
- Dark mode is supported everywhere and loads without a flash of the wrong theme. Every colour token defines a value for light and dark; non-colour tokens do not change between themes (see Design System).
- The app works on all modern browsers, supporting the minimum standard versions agreed by the team and recorded in a `browserslist` configuration.
- Every page and every component works on both mobile and desktop. Layouts are mobile-first and follow the breakpoints set in the design; until the design updates them, Tailwind's default breakpoints are used.
- Detect offline and slow-network conditions in JavaScript and show the design-system offline state (a placeholder until it is designed); requests have timeouts and a clear retry path.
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

- Use the built-in Metadata API. Do not use `next-seo`.
- Every page sets a title and a description, both localised through translation keys. Fixed pages use the static `metadata` export; data-driven pages use `generateMetadata`.
- Provide `sitemap.ts` in the `app` folder and keep it up to date: adding, renaming or removing a public page updates the sitemap in the same change. Only public, indexable pages are listed.
- Add `robots.ts` only when paths need to be blocked from crawlers.
- Protected and personal pages are never indexed: they set `robots: { index: false }` through the Metadata API and are left out of the sitemap. Blocking a path in `robots.ts` alone does not stop it from being indexed.
- Provide Open Graph images for shareable pages once their design is provided or requested, and JSON-LD structured data where it applies.
- Metadata is localised, and alternate-language links are provided for every locale.
- One `h1` per page, with correct heading order.

## Clean Code Standards

- Simplicity over complexity is a MUST, not a preference. Code MUST use the simplest solution that meets the requirement and these standards. Code MUST NOT add abstractions, layers, generic helpers, configuration options or patterns for needs that do not exist yet. Any added complexity MUST be justified by a real, current need, written in the plan or pull request; otherwise the change is rejected in review.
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

## Commit Messages

- Every commit message has a subject line.
- A description (body) is optional. When one is added, it is separated from the subject by one blank line.
- A Husky `commit-msg` hook checks this format and rejects commits that do not follow it.

## Testing

- Vitest with React Testing Library is used for unit and component tests: helpers, validators, schemas, hooks, and design-system and feature components.
- Playwright is used for end-to-end tests of the main user flows across pages, including authentication, permission-based access, every supported locale, right-to-left layout (including how numbers and prices render in Arabic), dark and light mode, and both a mobile and a desktop viewport.
- Async Server Components cannot be unit tested; cover them with Playwright end-to-end tests.
- Storybook is documentation only; components are tested with Vitest, not with Storybook tests.
- When a design-system component or its stories change, its component page is checked in the same change: one sidebar entry, the correct import line, JSX-only usage code that follows the API Reference controls, one section per case with correct JSX and no story plumbing, and an API Reference with every prop described.
- Put unit and component tests next to the code they test (`*.test.ts` / `*.test.tsx`), and end-to-end tests in a dedicated `e2e/` folder.
- Test what the user sees and does, not implementation details. Tests of behaviour behind a placeholder use roles and translated text, not markup or styling, so they keep passing when the placeholder is replaced by the designed component.
- Tests must be readable, isolated, deterministic and self-contained, with no shared mutable state between tests and no real backend calls in unit or component tests.
- Every bug fix includes a test that would have caught it.
- When an existing design-system component is extended, its existing tests keep passing unchanged, proving that current behaviour is kept.
- Include security-focused tests: route protection, permission gates, no tokens reaching the client, sanitisation of rendered HTML, the URL holding only the page number, and the storage module rejecting keys that are not on the allowlist and values that fail their schema.
- Include correctness tests for money and mutations: mutations without an idempotency key are never retried, submit buttons block double submits, order outcomes are shown only after server confirmation, money values are never converted to numbers, and a locale switch refetches locale-dependent data.
- Include session tests: idle timeout, step-up on sensitive actions, and logout or session expiry in one tab clearing every open tab.
- Include theme tests: the first visit follows the system preference, the user's choice between light and dark is remembered, and the theme is set as the `data-theme` attribute on `<html>` with no flash of the wrong theme.
- Measure coverage with Vitest and enforce it in CI: at least 80% line coverage and 70% branch coverage across production code.
- Exclude only generated code and trivial boilerplate from coverage, and document every exclusion.
- Coverage thresholds are minimum safeguards, not goals; never lower them without a documented justification.

## Configuration and Deployment

- The app is self-hosted. DevOps owns the hosting and deployment setup; the app must stay deployable as a standard Node.js server and must not depend on any one hosting provider's features.
- All environment-specific values come from environment variables, never from committed code.
- Builds are reproducible: pinned Node.js and pnpm versions, a frozen lockfile, and the same commands locally and in CI.
- After any upgrade, run the build, lint and all tests before merging.

## CI Quality Gates

Every pull request must pass, in CI: install with a frozen lockfile, type check, lint, format check, unit and component tests with coverage thresholds, Playwright end-to-end tests, the production build, the Storybook static build (`build-storybook --docs`, which checks that every story and component page builds, not component behaviour), the bundle-size budget, Lighthouse thresholds, runtime performance thresholds for live screens (with memory soak tests at least before every release), the dependency vulnerability audit, and the SonarQube quality gate.

Pull request review also checks that: no UI was built without a screen design or an explicit request, and every placeholder carries the agreed tag; every new component that is not an extension of an existing one was announced to the developer before it was created; UI work followed the phase order, with new UI components built in the design system first (Phase 1) before the page was completed, and each changed component still has exactly one Storybook sidebar entry, its page shows every state and option as its own section with correct JSX code and no story plumbing, and its JSDoc and API Reference are complete; new pages are linked in the header and footer where similar links exist, set a title and description, and are added to the sitemap when public; and pages work on mobile and desktop.

## General Principles

"Simplicity over complexity" is mandatory for all code: the simplest solution that meets the requirement and these standards MUST be chosen, and every added piece of complexity MUST be justified. Make it its own numbered core principle in the constitution.

Create a constitution that enforces simplicity, consistency, maintainability, readability, testability, security, performance, and long-term scalability for a production-grade Next.js frontend.

The constitution must treat the feature-based architecture with explicit contracts, the enforced import rules, the pure-UI design system built design-system-first as Phase 1 of every UI implementation, no UI built before a screen design or explicit request, the server-first rendering model, money values kept as strings, and the safe-mutation rules (no automatic retries without an idempotency key, no double submits, no optimistic final state for orders), and simplicity over complexity as non-negotiable constraints. Every future feature generated by GitHub Spec Kit should automatically follow these standards without exception.

Write the constitution in Spec Kit's format: numbered core principles, each with clear MUST / SHOULD rules and a short rationale; then additional constraints, the development workflow and quality gates, and a governance section. The development workflow must include the rule that UI is built only from a screen design or explicit request (with placeholders until then), the phased order for UI work (Phase 1: new design-system components with a Storybook story for every state and option and a checked component page; next phases: completing the page), the design-system-first order within Phase 1, the rule to notify the developer before creating a new design-system component, and the commit message format. The governance section should cover how the constitution is amended (through an ADR and team review), how it is versioned (semantic versioning with a ratification date and a last-amended date), and how compliance is checked in every spec, plan and pull request.

## Optional Project Discovery

The project type and most engineering defaults are already defined above. Do not ask questions whose answers are already specified. Ask only about unresolved choices that would materially change a permanent project standard, and ask any needed questions together in one concise, structured list.

If clarification is useful, ask:

1. Which server-side Keycloak/OpenID Connect library should be used (for example Auth.js)?
2. What are the bundle-size budget, the minimum Lighthouse and Web Vitals thresholds, and the runtime thresholds for live screens (INP, update-to-paint latency, allowed memory growth)?
3. Which minimum browser versions should be supported?
4. Should the React Compiler be enabled?
5. Should Arabic show Latin digits (`ar-u-nu-latn`) or Arabic-Indic digits?
6. What is the idle timeout, and which actions need step-up authentication beyond withdrawals, API keys and security settings?
7. Which error monitoring tool should be used?

If the user does not answer or declines, retain the stated defaults, mark these items as "to be decided by ADR", and proceed without blocking constitution generation. Incorporate explicit answers where applicable, but identify conflicts with the established security, performance and architecture principles instead of silently creating contradictory requirements.
