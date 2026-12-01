# SvelteKit 3

Canonical `@sveltejs/kit@3.*` reference (default). Legacy Kit 2 & 2->3 upgrades: `references/legacy-migration.md`; CLI/testing/libraries: `references/tooling.md`; Svelte 5 runes/templates/async: `references/svelte.md`.

## Requirements & Security Floors

- **Peers:** Node `22.17+`, Svelte `^5.57.1` (floor `5.59.2+`), Vite `^8.0.12` (CRITICAL RCE floor **`8.3.7+`**), `@sveltejs/vite-plugin-svelte` `7+`, optional `@opentelemetry/api ^1.0.0` (`tracing`).
- **TS 7 caveat:** Kit 3 peers `typescript: "^6.0.0"` though `typescript@latest` is `7.x`; `3.4.0+` rejects TS 7 without TS 6 cleanly (keep TS 6; dual-install `--tsgo`: `references/tooling.md`).
- **Kit `3.4.1+` floor:** Fixes stack-trace file-read DoS (`GHSA-ggm8-cv6q-2c35`), `src/params.js` server-only leak (`CVE-2026-128118`, `3.1.1+`), multi-param ReDoS (`route_params_slow` warning; multi-param optional/rest routes drop in Kit 4), `Vary: Accept` cache poisoning, `+server` CSRF gaps, and remote-form DoS.

| Adapter | Floor / Major | Notes |
|---|---|---|
| `adapter-auto` | `9.0.0+` | Auto-targets **Cloudflare Workers** (not Pages) |
| `adapter-cloudflare` | `8.0.2+` / `9.0.1+` | `9.x` **Workers-only** (Pages & `fallback` removed -> Wrangler `assets.not_found_handling`; rejects `paths.assets`; `wrangler ^4.162.0`) |
| `adapter-node` | `6.0.6+` | Fixes HIGH crash (`GHSA-h6r2-rmf2-rm62`); `ORIGIN=https://my.site node build` fallback when `paths.origin` unset (`6.0.2+`), `node --env-file=.env build`, `@polka/compression` (not `compression` — breaks streaming) |
| `static`/`vercel`/`netlify` | `4.0.1+`/`7.0.2+`/`7.1.0+` | Static & Vercel fix `CVE-2026-128121`; Netlify adds `nodeVersion` |

## Default Architecture & Server Safety

Default to `load` (reads), form actions (form mutations), `+server` (HTTP APIs/webhooks), `$app/state` (not `$app/stores`), and `./$types`. Remote functions are experimental opt-in only (see below).

- **No shared mutable server state:** Never keep per-user/request mutable state in top-level server modules (cross-request leaks). Use `event.locals`, cookies, DB/sessions, or `getRequestEvent()`; `createContext()` for subtree client state.
- **Pure `load`:** No writes/side effects in `load`; mutate via actions or `+server`.

## Configuration (`vite.config.ts`)

All Kit + Svelte config lives in `sveltekit({...})` in `vite.config.*`; `svelte.config.js` is unsupported (ignored; never split).

- `paths.origin`: preferred deployment origin (`adapter-node@6.0.2+` falls back to `ORIGIN` if unset).
- `csrf.trustedOrigins`: full-origin (`protocol + host`) allowlist for cross-origin forms (prod only; ignored by remote functions).
- `tracing`: top-level OpenTelemetry spans (`sveltekit.endpoint` for `+server`, `3.1.0+`); `output.linkHeaderPreload` controls preload `Link` headers.
- `router.resolution: 'server'` conflicts with `router.type: 'hash'` and `output.bundleStrategy: 'inline' | 'single'`.
- `csp.directives`: `'require-trusted-types-for': ['script']` needs `'svelte-trusted-html'` in `'trusted-types'` (+ `'sveltekit-trusted-url'` if `serviceWorker.register`) unless all pages set `csr: false`; `3.1.0+` adds `report-sha256`/`384`/`512`.
- Universal `config` overrides server-only `config`; `adapter.emulate` deprecated (`3.2.1+`); `vite.customPreview: true` (`3.4.0+`) disables Kit's Node preview; Vite DevTools dock (`3.3.0+`).
- `tsconfig.json` extends `$app/tsconfig`; project owns `include`; if `compilerOptions.types` is set, include `$app/types`.

## Project Layout (`#lib`, `src/params.ts`, Server-Only)

- **`#lib` subpath imports:** `$lib` and `kit.files.lib` are gone. `package.json`: `"imports": { "#lib": "./src/lib/index.js", "#lib/*": "./src/lib/*" }` (drop `"#lib"` if no barrel).
- **`.js` extension trap:** Import `.ts` as `.js` (`'#lib/db.js'`; `.svelte` stays `.svelte`). Under `moduleResolution: "bundler"`, extensionless `#lib/db` fails `svelte-check`.
- **Server-only code:** Any `server/` segment outside `src/routes` is server-only. **`#lib/server`** (`src/lib/server`) is the Kit 3 home; never import it or `$app/env/private` from client/shared code.
- **Param matchers (`src/params.ts`):** `defineParams` (`@sveltejs/kit/params`): `export const params = defineParams({ integer: v.pipe(v.string(), v.toNumber()), fruit: (p: string) => (p === 'apple' ? p : undefined) });`. Infers parsed types; callable schemas aren't function matchers.

## Environment Variables (`src/env.ts`)

Declare in `src/env.ts` via `defineEnvVars` (`@sveltejs/kit/env`); import from `$app/env/private` or `$app/env/public`; use `$app/env` (`browser`, `building`, `dev`, `version`), not `$app/environment`.

```ts
export const variables = defineEnvVars({
	POSTGRES_URL: {}, PUBLIC_KEY: { public: true, schema: v.string() },
	BUILD_FLAG: { public: true, static: true, schema: v.pipe(v.optional(v.string(), ''), v.transform((s) => s === 'true')) },
	SECRET: { schema: building ? v.optional(v.string()) : v.string() },
	TOKEN: { schema: (x) => { if (!x || x.length < 32) throw new Error('invalid TOKEN'); return x; } }
});
```

Raw env vars are `string | undefined` (coerce booleans/numbers; function validators must `throw`). `static: true` inlines at build (`env_invalid` if missing); non-static checks at startup (`building` for runtime secrets). Never import `$env/*`.

## Types, `load`, Auth Races, Streaming & SSR `fetch`

- **`PageProps` & `form`:** `let { data, form, params }: PageProps = $props();` (`./$types`) and `page` (`$app/state`). `form` is `ActionData | null` (`null` on GET); pass `form={form ?? undefined}` to optional child props.
- **Server vs universal `load`:** `.server.ts` for secrets/cookies/server modules; `+page.ts`/`+layout.ts` when client-safe. Async `load` return checks `App.PageData` (`3.2.1+`).
- **Reruns & queries:** Reruns update `data` in place (use `{#key}` or reset state). Track `url.searchParams.get('k')` (not `url.search`/`url.href`) to avoid spurious reruns; value-count changes also rerun.
- **Streaming:** Attach `.catch(() => {})` to raw promises from server `load` so early rejections don't crash Node. Never stream auth/validation.
- **Layout auth & `await parent()`:** Layout `load` skips some client navs and runs concurrently with child `load`s — enforce auth in `hooks.server.ts` or `+page.server.ts`, never only layout `load`. Start independent fetches *before* `await parent()`.
- **SSR `fetch` & `handleFetch`:** Cookies auto-forward for same-origin and deeper subdomains only (not sibling `app.`->`api.` or parent domains). In `handleFetch`, check a hardcoded first-party allowlist and forward only the needed cookie via `event.cookies.get(...)`; never forward raw `Cookie` headers to request-derived/third-party URLs.

## Form Actions, `+server`, `read()`, `getRequestEvent()`

- **Actions:** `fail(status, data)` sets HTTP status; `form.error` is `App.Error | undefined`. Cross-origin POSTs without `Content-Type` are rejected.
- **`use:enhance`:** POST forms targeting `+page.server` actions only (not GET/`+server`). Cross-page actions navigate on success *and* failure; cannot navigate cross-origin unless redirected.
- **`event.locals` staleness:** After setting/deleting auth cookies in an action, update `event.locals` too (`handle` does not rerun before post-action `load`).
- **Cookies:** `httpOnly: true`, `secure: true` (HTTPS), `sameSite: 'lax'`, `path: '/'`. `cookies.parse(...)` parses raw headers; cookie v2 defaults apply (ASCII names, default `path: '/'`).
- **Custom fetch submit:** Without `use:enhance`, parse with `deserialize(await res.text())` (`$app/forms`), never `res.json()` (`devalue`).
- **Default action trap:** Plain `POST` to page path (no query string); `?/` 404s, `?/default` 500s (`default` reserved).
- **`+server`:** Raw HTTP handlers (supports `QUERY`) with no auto auth or blanket API CSRF; validate/authorize explicitly. Use `Response.json(...)`/`new Response(...)` (`json()`/`text()` deprecated).
- **`read(asset)` & `getRequestEvent()` (`$app/server`):** `read(asset)` returns a `Response` for bundled assets. `getRequestEvent()` reads active event in hooks, `+server`, and server helpers (for remote-function limits, see Remote Functions below).

## Navigation, Reloading & Snapshots

- **Shallow routing:** `goto('/photos/42', { shallow: true, state: { showModal: true }, persistState: true, replace: false, reset: false })`. Preserves scroll/focus (`reset: true` resets); reload persistence needs `persistState: true`; `goto` rejects external URLs (`window.location.href`).
- **State & links:** Type `page.state` on `App.PageState`; clone readonly `page.url` (`new URL(page.url.href)`); guard `navigation.delta` (`popstate` only); disable links via `data-sveltekit-*="false"` (not `"off"`); `data:` URLs are external; re-navigating to current URL reruns loads/queries.
- **Reloading:** `refreshAll()` reruns active loads/queries/remote functions without resetting `page.state` (`{ includeLoadFunctions: false }` skips loads); `invalidate('app:key')`; `preloadCode('/blog/[slug]')` takes Route ID (no `paths.base`); handle `{ type: 'error', status, error }` from `preloadData(...)`.
- **Snapshots:** Call `snapshot({ id?, capture, restore, reset? })` (`$app/navigation`) in init (multiple per component; replaces `export const snapshot`).

## Errors, Redirects & Rendering Boundaries

- `error(status, 'msg', details?)`: 2nd arg must be string; `details` requires extending `App.Error` in `app.d.ts` (else `never`). `App.Error` has `status: number`; `handleError` may return `{ status, message }`.
- `redirect(status, url, { external: true })`: external redirects throw unless `{ external: true }` or origin is in `csrf.trustedOrigins`.
- `invalid(...issues)` throws `ValidationError`. `ValidationError`, `isValidationError`, `RequestEvent`, `Cookies` import from `@sveltejs/kit`.
- All errors pass through `handleError`; internal stack traces (e.g. 404) are hidden. Routes have unconditional server rendering boundaries: nearest `+error.svelte` renders with `ErrorProps`, failed `<svelte:boundary>` resets on client nav.

## Prerendering, Service Workers & Runtime

- **Prerender:** Never use relative hash links (`href="#section"`) in shared layouts (crawler resolves against subpages like `/projects/01#section` and fails); use `href="/#section"`. Use `prerender.handleInvalidUrl` (not `handleHttpError`) for invalid URLs. Precompression covers `.md`/`.mdx`.
- **Service workers (`src/service-worker/index.ts`):** Import `self` (`ServiceWorkerGlobalScope`, only export) from `$app/service-worker`, `version` from `$app/env`, and `assets`/`immutable`/`prerendered`/`routes` (`{ page, endpoint }`; no `build`/`files`) from `$app/manifest`. `$app/paths` works; `type: 'module'` (no `importScripts`). TS SW needs `src/service-worker/tsconfig.json` extending `$app/tsconfig/service-worker`, excluded from root `tsconfig.json`.
- **Runtime:** `x-sveltekit-*` query params rejected; `getRequest()`/`setResponse()` (`@sveltejs/kit/node`) are sync; prod sourcemaps supported; dev static CORS uses Vite `server.cors.origin`; version polling defaults to 1h (`version.pollInterval: 3600000`) + responses/focus/visibility.
- **Typed paths:** `Path`/`AssetPath` omit leading `/` (`asset('foo.png')`, `resolve('blog/hello')`; route IDs keep leading `/`). `resolve()` rejects URLs (`3.2.0+`) and takes literals (cast via `$app/types` `RouteId`/`Path`/`AssetPath` when dynamic; `Path` is `never` with no routes).

## Generation Fences & Sync Noise

- **No Kit 2-only APIs in Kit 3:** `invalidateAll`, `pushState`, `replaceState`, `$service-worker`, `$lib`, `kit.csrf.checkOrigin`, `kit.prerender.origin`, `noScroll`, `keepFocus`, `data-sveltekit-*-off`, `alias`, `$env/*`, `$app/environment`, `@sveltejs/kit/node/polyfills`, `preloadStrategy`, `handleRenderingErrors`, `explicitEnvironmentVariables`, `base`/`assets`/`resolveRoute` (`$app/paths`), `export const snapshot`, `handleValidationError`, root `Page`/`Navigation*`/`ActionResult`/`SubmitFunction` (now in `$app/state`, `$app/navigation`, `$app/forms`).
- **No Kit 3-only APIs in Kit 2:** See `references/legacy-migration.md` (`refreshAll`, `goto({ shallow })`, `#lib`, `$app/manifest`, `$app/service-worker`, `paths.origin`, `$app/env/*`, `defineParams`, `snapshot()`, leading-slashless `Path`/`AssetPath`).
- **Sync noise:** `svelte-kit sync` tsconfig overwrite warnings against `$app/tsconfig.json` are harmless; `svelte-check` errors from `build/` are a `tsconfig.json` exclude gap (`references/tooling.md`).

## Remote Functions (Experimental Opt-In)

Experimental opt-in (Kit 3 primary; Kit 2 delta below); never treat as the baseline over `load`/actions/`+server`.

### Requirements, Build Guard & Security Floors

- Enable **both** flags: `compilerOptions.experimental.async: true` and `experimental.remoteFunctions: true` (Kit 2: `kit.experimental.remoteFunctions: true`).
- Remote modules match any `remote` segment (`remote.ts` or `*.remote.ts`/`.js`), live anywhere under `src` except **any `server/` directory** (actionable error `3.1.1+`; never in `+page.server.ts`), and can be exported by third-party libraries peering on `@sveltejs/kit`.
- **Build guard:** Kit 3 fails the build if remote modules exist without `experimental.remoteFunctions: true`; Kit `2.70.x` can silently pass and leak server code or no-op — always verify both flags.
- **Four flavours** (`$app/server`, plus `requested`, `RemoteQuery`, `RemoteForm`, `RemoteFormEnhanceInstance`, `RemoteFormEnhanceCallback`): `query` (`query.batch`, `query.live`), `form`, `command`, `prerender`.
- **Security floor (`3.4.1+`):** Patches quadratic CPU form DoS (`CVE-2026-128120`), remote-form memory exhaustion, SSR repeated-issue DoS, unbounded arrays (capped at **1,000 missing indexes**), private `query.batch` (`CVE-2026-128119`) & `query.live` collisions, and wrong HTTP method rejection (`3.4.0+`). Strictly same-origin (ignores `csrf.trustedOrigins`). Oct/Nov 2026 advisories are **not backported to `2.70.4`** — upgrade to `3.4.1+` for prod.

### Queries (`query`, `query.batch`, `query.live`)

```svelte
<script lang="ts">import { getPosts } from './posts.remote';</script>
<p>{(await getPosts()).length} posts</p>
<button onclick={async () => console.log(await getPosts())}>Inspect</button>
```

- **Awaitable anywhere:** Templates, init, handlers, module scope, universal `load`, async callbacks. Identical calls share one active cache. `.run()` does not exist; never generate it.
- **Cache & server `load`:** Keys use serialized args (object/Map/Set entries sort automatically; use arrays when order matters). Results awaited in server `load` are not redundantly serialized into the page payload (`3.3.1+`).
- **Prerendered pages:** `query` cannot run on fully prerendered pages (`export const prerender = true`, e.g. `adapter-static`); use `prerender` remote functions (build-time public static data only — never private data).
- **`query.batch` & `query.live`:** `query.batch` batches concurrent calls (`requested(...)` supported). `query.live` yields `AsyncIterable` streams (async-iterable with `connected` & `reconnect()`, no `refresh()`); SSR consumes first yield and closes; client consumers share one connection; SSE keep-alive + explicit `Accept` header; cancel via generator `request.signal`; nested queries re-run per iteration (`3.4.1+`). Exclude `Cache-Control: no-store` streams from SW caching; reserve for long-lived streams.

### Remote Forms, Commands & Context

- **Mandatory `.as(...)` (Kit 3):** Build every field & action button via `myForm.fields.foo.as(...)` (hand-built objects fail validation). `.as('radio'|'checkbox', val, checked)` takes a 3rd `checked` arg for post-submit reset.
- **Validation & `enhance`:** `validate({ all })` checks untouched fields; `field.touched()` reports dirtiness; instances expose `submit()` (boolean validity) & `submitted`. `enhance` receives a form-instance copy (`RemoteFormEnhanceInstance`/`RemoteFormEnhanceCallback`), not `{ form, data, submit }`, and does not auto-reset (`form.element.reset()`).
- **Fields & files:** Prefix sensitive fields with `_` (`_password`) so they never echo on validation reload. Make checkbox booleans optional/defaulted (unchecked absent from `FormData`). `3.4.1+` allows `undefined` in `RemoteFormInput` arrays and literal `true` in schemas, rejecting >1,000 missing indexes. Use `enctype="multipart/form-data"` for files; `command` accepts `File` directly.
- **`getRequestEvent()`, errors, redirects & tracing:** No response headers (except cookies in `form`/`command`); on Kit 3, `event.url`/`params`/`route` are **inaccessible in `query` bodies**. Invalid args hit `handleError` with `kind: 'validation'` (no `handleValidationError` on Kit 3); avoid `unchecked`. `redirect(...)` works in `query`/`form`/`prerender` — **forbidden in `command`**. Hydratable transport handles rich non-JSON types natively; emits `sveltekit.remote.call.file` OpenTelemetry span (`3.4.0+`).

### Single-Flight Mutations & Kit 2 Delta

- **Single-flight refresh:** Server-driven: `getPosts().refresh()`, `getPost(id).set(val)` (in `form`/`command`/query), or `getStream(id).reconnect()`. Client-requested: `.updates(...)` on client, accepted via `requested(queryFn, limit)` (yields `{ arg, query }`; `.refreshAll()`/`.reconnectAll()`) — **always bound `limit`** to prevent DoS; unaccepted refreshes error on Kit 3 unless explicitly ignored or accepted.
- **Kit 2 delta (`@sveltejs/kit@2.*`):** Available `2.27+` (awaitable/`query.live`/current `enhance` `2.61+`; `command` `File` `2.64+`; proto-pollution `2.69.1+`; origin check `2.70.0+`). Inside `query`, `getRequestEvent()` exposes the **calling page's** `route`/`params`/`url` — never trust `event.route.id` for remote auth. Hand-built fields tolerated (prefer `.as(...)`); `handleValidationError` exists; unaccepted `.updates(...)` does not throw. (Unpatched Dec 2026 security gap above.)
