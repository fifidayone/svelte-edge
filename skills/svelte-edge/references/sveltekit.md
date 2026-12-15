# SvelteKit 3 Reference (`@sveltejs/kit@3.5.3`)

Default full-stack guidance for SvelteKit 3 (`vite@^8.0.12`, `svelte@^5.57.1`,
Node `22.17+`, TypeScript `^6.0.0` or `7.1+`/`tsrs` sync on `3.5.0+`). For
`@sveltejs/kit@2.*` repos or upgrade chores, read `references/legacy-migration.md`.

## 1. Configuration, Subpath Imports & Project Structure

- **Single config in `vite.config.ts`:** `svelte.config.js` is **unsupported** in
  SvelteKit 3. Pass all Kit, compiler, and `vite-plugin-svelte` options directly
  at top-level of `sveltekit({ ... })` from `@sveltejs/kit/vite` inside
  `vite.config.ts` (Vite 8 uses Rolldown/Oxc: `build.rolldownOptions` and `oxc`,
  never `rollupOptions` or `esbuild`). Removed Kit 2 options: `vitePlugin`
  (options move to top-level `sveltekit({ ... })`), `prerender.origin` (use
  `paths.origin`), `experimental.tracing` (top-level `tracing`), `files.lib`,
  `preloadStrategy`, `experimental.handleRenderingErrors`, and `experimental.instrumentation`.

      import { sveltekit } from '@sveltejs/kit/vite';
      import adapter from '@sveltejs/adapter-auto';
      import { defineConfig } from 'vite';

      export default defineConfig({
        plugins: [
          sveltekit({
            adapter: adapter(),
            csrf: { trustedOrigins: [] }
          })
        ]
      });

- **Node subpath imports (`#lib`) over `$lib`:** Configure
  `"imports": { "#lib": "./src/lib/index.js", "#lib/*": "./src/lib/*" }` in
  `package.json` and import `#lib/...` everywhere (JS/TS, `.svelte` markup, and
  `<style>` blocks on Vite `8.4+`). Never introduce `$lib` in SvelteKit 3 code.
  - **Mandatory file extensions:** Because `#lib/*` is a real Node subpath
    import, extension-less imports fail (`Cannot find module`) - always include
    explicit extensions (`.js` preferred for Node/ESM portability, e.g.
    `#lib/data/homepage.js`, `#lib/counter.svelte.js`; `.ts` also resolves under
    `$app/tsconfig`'s `allowImportingTsExtensions`; components end in `.svelte`).
- **TypeScript config (`$app/tsconfig`):** Root `tsconfig.json` extends
  `"$app/tsconfig"` (replaces `.svelte-kit/tsconfig.json`) and **must explicitly
  set `include`/`exclude`** (`"include": ["src", "test", "*"]`,
  `"exclude": ["src/service-worker"]`) because `$app/tsconfig` omits them. Put
  service workers in a **separate** `src/service-worker/tsconfig.json` extending
  `"$app/tsconfig/service-worker"`. `@sveltejs/kit@3.5.0+` supports TS `7.1+`
  and `tsrs` during `svelte-kit sync` typegen and `tsconfig.json` validation.
- **Typed route params (`src/params.ts`):** Must export named **`params`** via
  `defineParams` from `@sveltejs/kit/params` (replaces `src/params/*.ts`;
  security floor `3.1.1+` for `CVE-2026-128118` server-code leak):

      import { defineParams } from '@sveltejs/kit/params';
      export const params = defineParams({
        hex: (value: string) => (/^[0-9a-f]{6}$/.test(value) ? value : undefined)
      });

  Matchers accept `(param: string) => T | undefined` or any Standard Schema; `defineParams` normalizes every entry into a `StandardSchemaV1` object (not a directly callable function - unit-test via `params.<name>['~standard'].validate(val)`).
- **Explicit environment variables (`src/env.ts`):** Must export named
  **`variables`** via `defineEnvVars` from `@sveltejs/kit/env` (`schema` accepts
  a validator function or any Standard Schema):

      import { defineEnvVars } from '@sveltejs/kit/env';
      export const variables = defineEnvVars({
        DATABASE_URL: { schema: (v) => { if (!v) throw new Error('Missing'); return v; } },
        APP_NAME: { public: true, static: true }
      });

  - Private by default -> import from **`$app/env/private`** (server-only);
    `public: true` -> import from **`$app/env/public`** (or `%sveltekit.env.APP_NAME%`
    in `app.html`, no `PUBLIC_` prefix required); `static: true` inlines at build time.
  - Import runtime flags (`browser`, `dev`, `building`, `version`) from **`$app/env`**.
  - Legacy `$env/static/*`, `$env/dynamic/*`, and `$app/environment` are
    deprecated shims (removed in Kit 4) - never use them in new Kit 3 code.

## 2. Routing, `load`, Form Actions & `+server` Endpoints

- **Server vs Universal `load`:**
  - `+page.server.ts` / `+layout.server.ts` run strictly on the server (DB,
    `$app/env/private`, cookies, auth checks). Always type with `./$types`
    (`PageServerLoad`, `Actions`, `RequestHandler`) and read route data in
    `+page.svelte` via `let { data, form }: PageProps = $props()`.
  - `+page.ts` / `+layout.ts` run on SSR and client; always use the `event.fetch`
    argument (inherits cookies on SSR, resolves relative URLs, deduplicates
    serialized responses).
  - **Invariants:** `load` must be **pure and idempotent** (no DB mutations or
    session writes). Avoid `await parent()` waterfalls unless child queries
    strictly depend on parent output. Returning unawaited nested promises from
    top-level server `load` keys streams data progressively to the client.
  - **Reactivity trap:** Destructuring `const { item } = data` at top-level
    `<script>` freezes `item` across client navigations - read `data.item` in
    markup or bind via `const item = $derived(data.item)`.
- **Form Actions (`+page.server.ts`) & progressive enhancement:**
  - Prefer named actions (`?/create`, `?/delete`) + `<form method="POST" use:enhance>`
    (`$app/forms`) for mutations requiring progressive enhancement.
  - Return `fail(400, { ... })` for validation errors (never leak passwords/tokens
    back into `form` payloads). Note that `redirect(303, url)` and `error(status, message)`
    **throw** internally - never wrap them in `try/catch` without rethrowing
    (`isRedirect(e)` / `isHttpError(e)` from `@sveltejs/kit`).
- **`+server.ts` API endpoints:** Use `json(data, init)` or standard `Response`
  for webhooks, external APIs, streaming SSE/binary downloads, and non-HTML
  clients. In SvelteKit 3, `204` responses strictly return **no body**.
- **Server-only boundary & `$app/server`:** Place secrets/DB clients inside
  `src/lib/server/**` or `*.server.ts` (`#lib/server/...` throws at build time if
  imported into client code). Use `getRequestEvent()` (`$app/server`) to read the
  active `RequestEvent` inside server helpers without prop-drilling `locals`/`cookies`,
  and use `read(assetUrl)` (`$app/server`, fixed dev `Content-Type` in `3.5.1+`)
  instead of `node:fs` for bundled static/route assets across portable runtimes.

## 3. App State, Navigation, Paths, Hooks & Security

- **App state (`$app/state`):** `$app/stores` is **removed** in SvelteKit 3.
  Import `page`, `navigating`, and `updated` directly from `$app/state` (backed by
  fine-grained Svelte 5 reactivity: `page.url`, `page.params`, `page.data`,
  `page.status`, `page.shallow`; `page.url` is readonly and `updated.current`
  updates automatically).
- **Paths & links (`$app/paths`):** `base`, `assets`, and `resolveRoute` are
  **removed**. Build route hrefs with `resolve('/blog/[slug]', { slug })` (leading
  `/` is for route IDs only; pathnames omit it, e.g. `resolve('blog/hello')`),
  static asset URLs with `asset('logo.svg')` (no leading `/`), and route matching
  with `match(url)` from `$app/paths`.
- **Navigation & shallow routing (`$app/navigation`):**
  - Use `refreshAll()` instead of deprecated `invalidateAll()` (preserves
    `page.state`), or target specific keys/URLs with `invalidate(...)`.
  - Shallow routing folds into `goto(url, { state, replace: true, reset: false, shallow: true, persistState: true })`
    (`replaceState` renamed to `replace`; `keepFocus`/`noScroll` folded into
    `reset: false`; `persistState` preserves `page.state` across reloads;
    inspect `page.state` from `$app/state` for modal/drawer routes). Note: `goto`
    rejects if the target URL does not resolve to a Kit route; use standard
    `window.location.href` for external navigations.
  - Export `export const snapshot: Snapshot<T> = { capture, restore }` in
    `+page.svelte` to preserve transient form/scroll UI state across history pops.
  - **Opt-in forked preloads (`experimental.forkPreloads`):** Off by default
    (`sveltekit({ experimental: { forkPreloads: true } })`; Kit `2.49.4+` / `3.0+`
    with Svelte `5.42+` `fork()`). Pre-renders preloaded navigations off-screen,
    but remains experimental (known edge cases such as redirects during destination
    rendering) - never enable or assume enabled unless opted in.
- **Service workers (`$app/service-worker` & `$app/manifest`):** `$service-worker`
  is **removed**. Import `immutable`, `assets`, and `prerendered` (all `{ path }[]`
  objects) from `$app/manifest` - map `immutable.map((a) => a.path)` directly for
  `cache.add`, `assets.map((a) => asset(a.path))`, and `prerendered.map((p) => resolve(p.path))`
  (do **not** pass `immutable`/`assets` to `resolve()`, which only accepts typed
  routes/pathnames). Import `version` from `$app/env`, `asset`/`resolve` from
  `$app/paths`, and typed `self` (`ServiceWorkerGlobalScope`) from
  `$app/service-worker` (inside `src/service-worker/index.ts` with
  `src/service-worker/tsconfig.json`).
- **Hooks, `transport`, errors & CSRF/CSP:**
  - `error(status, 'message', extra?)` requires a `string` 2nd argument (pass
    extra `App.Error` properties as the 3rd arg - passing an object as the 2nd
    arg is removed in Kit 3); **all** errors route through `handleError` in
    `src/hooks.server.ts` / `src/hooks.client.ts` with sourcemaps applied.
    Kit 3 removes top-level `status`/`message` from `handleError` input -
    discriminate on `input.kind` (`'app' | 'framework' | 'validation' | 'unknown'`)
    and read `input.error`. Never
    expose raw stack traces or DB errors to clients (`3.4.1+` patches `GHSA-ggm8-cv6q-2c35`).
  - In shared `src/hooks.ts`, export named **`transport`** (`import type { Transport, Reroute } from '@sveltejs/kit/hooks'; export const transport: Transport = { Custom: { encode: (v) => v instanceof Custom && [v.x], decode: ([x]) => new Custom(x) } }` - `encode` must return `false` for non-instances) for custom classes across SSR `load` and remote functions, plus pure/idempotent `export const reroute: Reroute`; use `init()` in server/client hooks for one-time async startup.
  - Configure CSRF via `csrf: { trustedOrigins: [...] }` in `sveltekit(...)`
    (replaces legacy `csrf.checkOrigin`). Use `csp` config (`mode: 'auto'`,
    supports `report-sha256`/`384`/`512` on `3.1+`) and `sequence(...)` (plus
    all hook types `Handle`, `HandleServerError`, etc.) from `@sveltejs/kit/hooks`
    to compose auth and headers. For OpenTelemetry, enable `tracing: { server: true }`
    (hooks read `event.tracing`) and place ESM setup in standalone
    `src/instrumentation.server.ts` (auto-loaded before app code - never compose
    in `sequence(...)` or import `src/env` / `$app/env/*` inside it).

## 4. Opt-in Remote Functions (`experimental.remoteFunctions`)

- **Gate & file convention:** Strictly opt-in via `experimental: { remoteFunctions: true }`
  inside `sveltekit({ ... })` in `vite.config.ts` (pair with
  `compilerOptions: { experimental: { async: true } }` when awaiting directly in
  components). Any file with a `remote` segment (`data.remote.ts`, `remote.ts`)
  outside `server/` directories becomes an RPC boundary - **having `*.remote.ts`
  files without the flag throws a build error**. Require `@sveltejs/kit@3.4.1+`
  (`CVE-2026-149506` remote-form array DoS fix & `query.live` nested refresh fix;
  `3.5.0+` fixes Firefox `window.fetch` warning when awaiting remote functions in `load`).
- **Four helpers (`from '$app/server'`):**
  - `query(schema?, fn)` (plus `query.batch` for N+1 batching - callback receives
    an arg array and returns a lookup `(input, index) => output` - and `query.live`
    using `async function*` for streaming): typed dynamic reads returning rich
    `devalue` types (`Date`, `Map`, `Set`). Cannot run on fully `prerender = true`
    pages; read via `await q()` (in `<svelte:boundary>`) or `q.loading`/`q.error`/`q.current`.
    Note: `query.live` has `.connected`/`.reconnect()` (no `.refresh()`; exclude
    `no-store` responses from service-worker caching).
  - `prerender(schema?, fn, { inputs?, dynamic? })`: build-time cached reads
    that live on CDN static assets, usable even inside otherwise dynamic routes
    (`inputs: () => [...]` enumerates prerendered args; `dynamic: true` allows
    runtime fallback for unlisted args).
  - `command(schema?, fn)`: imperative typed server mutations invoked from event
    handlers (refresh active queries via `.refresh()` or single-flight `.updates(...)`).
  - `form(schema?, async (data, issue) => { ... })`: progressive-enhancement form
    mutations (prefix sensitive fields like `_password` with `_` to prevent
    repopulation on validation failure; call `invalid('Form error', issue.name('Field error'))`
    from `@sveltejs/kit` - throws internally like `redirect()`; call
    `await myQuery().refresh()` for server-driven updates). Spread `<form {...myForm}>`
    directly (already includes `method`, `action`, and progressive enhancement -
    **never** mix `$app/forms` `use:enhance`); for custom submit/optimistic UI
    use `<form {...myForm.enhance(async (form) => { if (await form.submit().updates(myQuery())) form.element.reset(); })}>`
    (callback takes single `form` with no `.data` - read values via
    `form.fields.<name>.value()`, reset via `form.element.reset()`, optimistic
    via `myQuery().withOverride(...)`). Bind inputs via `<input {...myForm.fields.name.as('text')} />`
    (`<textarea>` uses `.as('text')`; single boolean checkbox uses `.as('checkbox')`,
    while `radio`/array `checkbox` take `.as('radio'|'checkbox', val, checked)`),
    `myForm.fields.name.issues()`, `myForm.fields.allIssues()`, `myForm.pending`,
    `myForm.result`, and `myForm.for(id)` in loops.
- **Mandatory auth & validation:** Remote functions compile to public HTTP
  endpoints! Always validate inputs with a Standard Schema (first argument) and
  enforce authentication/authorization inside every handler via `getRequestEvent()`.

For platform adapters, runtime bindings (Cloudflare, Bun, Node, Vercel, Netlify, Static), and adapter security floors, see `references/adapters.md`.
