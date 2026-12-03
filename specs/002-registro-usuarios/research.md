# Research: Registro de Usuarios KynWallet

## Scope and existing constraints

- The application is a React 19 + TypeScript + Vite SPA with CSS Modules and no routing package.
- The current composition root creates demo accounts from `VITE_DEMO_USERS`, then injects authentication into the app. `InMemoryAuthGateway` currently receives a readonly account list.
- Existing UI primitives include text/password fields, checkbox, button, alert, social button, divider, and a brand panel.
- Vitest, Testing Library, jsdom, axe-core, ESLint, Prettier, TypeScript, and Vite are already configured. No new dependency is required.
- The clarified spec requires newly registered accounts to work in login for the current SPA session only. It also requires duplicate normalized email rejection, full name to contain first and last name, and a real terms document link.
- Figma frame `31:2` could not be read through the authenticated MCP account. Use the screenshot supplied in the conversation as the visual fallback.

## Decisions

### Navigation

**Decision**: Implement `/login` and `/register` using `history.pushState`, route state in the app, and a `popstate` listener.

**Why**: These are the only required routes, the project has no router today, and this supports back/forward navigation and the requested URL without a dependency.

**Rejected**: Adding a routing package or reloading the page. A router is unnecessary for two screens; full reloads would discard the required session-only new account.

### Session account sharing

**Decision**: Introduce an in-memory demo-account store in the composition root and inject the same instance into the existing auth adapter and the new registration adapter.

**Why**: The registration account must be visible to login until the SPA session ends. Sharing one mutable in-memory collection is the smallest change that preserves the current demo-account behavior and avoids persistence.

**Rejected**: `localStorage`, `sessionStorage`, or a backend. They contradict the clarified session lifetime or expand the task beyond its stated scope.

### Validation and error display

**Decision**: Keep deterministic field rules in the domain layer and map field errors to inline UI messages. The registration use case checks terms acceptance and delegates normalized email uniqueness/account creation to the registration port.

**Why**: This preserves Clean Architecture, allows direct unit tests, and gives field-level errors without relying on HTML-only validation.

**Rules from the clarified spec**: trimmed full name with first and last name (maximum 80 characters); trimmed and case-normalized email (maximum 254 characters); password of 8–128 characters; exact password confirmation; explicit acceptance of terms; reject duplicate normalized email and preserve the existing account.

### Terms URL

**Decision**: Treat the official terms URL as an explicit pre-implementation dependency. Do not invent a URL, link to `#`, or present a non-functional control.

**Why**: The clarification explicitly says the URL must be supplied before implementation.

### UI and responsive behavior

**Decision**: Reuse the current controls and design tokens. Provide registration-specific brand copy, hide/simplify the brand panel at the narrow breakpoint so the mobile view is form-only, and preserve the login layout.

**Why**: This follows frame `31:2` while minimizing changes to existing UI.

### Social sign-in

**Decision**: Keep Google and Apple as UI-only actions that show the exact “Próximamente” notice.

**Why**: The spec explicitly excludes real integrations.

## Open dependency

Obtain the canonical terms-and-conditions URL before implementation. This is the only unresolved product input identified during planning; no speculative value should be used.
