# Legacy SvelteKit 2 & Migration Guide

Load **only** when maintaining a SvelteKit 2 project (`@sveltejs/kit@2.*`) or migrating Svelte 4→5, SvelteKit 2→3, or older remote functions. New projects default to Svelte 5 + SvelteKit 3 (`references/svelte.md`, `references/sveltekit.md`).

## SvelteKit 2 Legacy Delta (`@sveltejs/kit@2.*`)

### Shared Core Safety Recap

Timeless SvelteKit architecture lives in `references/sveltekit.md` — apply it on Kit 2 too:

- Default to `load`, form actions, `+server`, `$app/state` (never `$app/stores` in new Svelte 5 code), and `./$types` (`PageProps` adds `params` in `2.24+`).
- No per-user mutable state in top-level server modules — use `event.locals`, cookies, DB/sessions, or `getRequestEvent()` (`2.20+`). Keep `load` free of writes/side effects.
- In `load`: use `url.searchParams.get()`, attach `.catch(() => {})` to streamed promises, never rely solely on layout `load` for auth, and start fetches before `await parent()`.
- In `handleFetch`: forward cookies only to a hardcoded first-party allowlist via `event.cookies.get(...)`.
- In forms: `use:enhance` for POST `+page.server` actions only, update `event.locals` after auth cookie mutations, set explicit cookie flags (`httpOnly`, `secure`, `sameSite: 'lax'`, `path: '/'`), parse custom `onsubmit` with `deserialize()`, never POST to `?/` or `?/default`, and pass `form={form ?? undefined}` to optional child props.
- Use `read(asset)` (`2.4+`) from `$app/server`, and root-relative `href="/#section"` in shared layouts to avoid prerender crashes.

### SvelteKit 2 API Deltas (vs SvelteKit 3)

| Area | SvelteKit 2 API / Behavior | Notes |
|---|---|---|
| **Config** | `svelte.config.js` OR `sveltekit({...})` in `vite.config.*` (`2.62+`) | Passing options to `sveltekit(...)` ignores `svelte.config.js` (no outer `kit` key). Never split across both; preserve existing layout. |
| **Aliases & server** | `$lib` and `$lib/server` | `kit.files.lib` and `kit.alias` remain valid; never use `#lib`. |
| **Env vars (default)** | `$env/static/private\|public`, `$env/dynamic/private\|public`, `$app/environment` | Default on Kit 2. Keep private env and `$lib/server` out of client/shared code. |
| **Env vars (opt-in)** | `kit.experimental.explicitEnvironmentVariables: true` (`2.63+`) | `src/env.ts` + `defineEnvVars` from `@sveltejs/kit/env` (`2.70+`; `@sveltejs/kit/hooks` deprecated), `$app/env/private\|public`, `$app/env`. Opt-in only. |
| **Navigation & reload** | `invalidateAll()`, `pushState()`, `replaceState()`, `goto(url, { noScroll, keepFocus, replaceState })` | `invalidateAll()` resets `page.state`. Disable link options with `data-sveltekit-*-off`. Paths use `base`/`assets`/`resolveRoute` (or `resolve`/`asset` with leading `/` on `2.26+`) from `$app/paths`. |
| **Snapshots** | `export const snapshot = { capture, restore };` | Page/layout export in `+page.svelte`/`+layout.svelte` (not `snapshot()`). |
| **Service workers** | `$service-worker` (`build`, `files`, `prerendered`, `version`) | Not `$app/service-worker` or `$app/manifest`. |
| **Rendering errors** | `kit.experimental.handleRenderingErrors: true` (`2.54+` + Svelte `5.53+`) | Opt-in only (unconditional in Kit 3). Read passed `error` prop rather than `page.error`. |
| **Remote validation** | `handleValidationError` hook | Kit 2 only (replaced by `handleError` with `kind: 'validation'` in Kit 3). |
| **Prerender** | `.md`/`.mdx` precompression (`2.66+`); `prerender.handleInvalidUrl` (`2.67+`) | Use `handleInvalidUrl`, not `handleHttpError`, for unparseable URLs. |

### Security Floor, Backport Gap, & Generation Fence (Dec 2026)

- **Kit 2 floor (`2.70.4+`):** Covers non-prod `NODE_ENV` CSRF/origin enforcement (`2.70.0+`; `csrf.checkOrigin` defaults `true`, deprecated for `csrf.trustedOrigins`), `Accept` ReDoS (`2.70.2+`, `CVE-2026-66062`), `vite preview` traversal, self-fetch SSRF, `//` SSR module import (`CVE-2026-128116`), and `reroute` `URIError` (`CVE-2026-128117`). Adapter floors: `node >= 5.5.8`, `vercel >= 6.3.5`, `static >= 3.0.11`, `cloudflare >= 7.2.10`.
- **Unpatched 2.x warning:** Nov 25 advisories (`Vary: Accept` cache poisoning, multi-param ReDoS, `+server` CSRF gaps) and **all** Oct/Nov remote-function advisories (`CVE-2026-128120` form DoS, `query.batch`/`query.live` collisions, remote form memory/array DoS) are **not backported to 2.x** as of Dec 2026. Upgrade to SvelteKit `3.4.1+`, especially if using remote functions, public `+server` routes, or multi-param routes.
- **Generation fence (Kit 2):** Never emit Kit 3-only APIs in Kit 2 code: `refreshAll`, `goto({ shallow, persistState, reset })`, `$app/manifest`, `$app/service-worker`, `#lib`, `paths.origin`, leading-slashless `Path`/`AssetPath` (`asset('foo.png')` — Kit `2.26+` keeps leading `/`), `defineParams`, `snapshot()` from `$app/navigation`, `@sveltejs/kit/params`, `$app/forms`/`$app/state`/`$app/navigation` type imports, or universal-over-server `config` precedence.

## Migration Doctrine & Svelte 4 → 5

Migrate whole components coherently — never leave mixed-generation hybrids; keep legacy files legacy for tiny fixes. Verify each step with `npx sv check`, tests, and a production build.

```bash
npx sv migrate svelte-5
# SvelteKit 2.12+ only (skip if jumping directly to SvelteKit 3):
npx sv migrate app-state
```

- On `sv 1.x`, `svelte-5` delegates to `svelte-migrate@1` (`--tasks` ignored). VS Code also has **"Migrate Component to Svelte 5 Syntax"** per file.
- Automates: dependency bumps, `let`→`$state`, `$:`→`$derived`/`$effect`, `on:click`→`onclick`, `<slot>`→snippets + `{@render}`, `new Component(...)`→`mount(...)`.

### Manual `@migration` Cleanup

Resolve and delete every `@migration` comment left by the CLI:

| Pattern | Action |
|---|---|
| `run()` (`svelte/legacy`) | Ambiguous `$:` stopgap (runs once on server, `$effect.pre` on client). Replace computed values with `$derived`/`$derived.by`, browser side effects with `$effect`, then delete `run()`. |
| Event modifiers (`svelte/legacy`) | Replace `preventDefault(handler)` wrappers by inlining `event.preventDefault()` inside `onsubmit` / `onclick`. |
| `createEventDispatcher` | Untouched by CLI. Replace with typed callback props (`references/svelte.md`). |
| `beforeUpdate` / `afterUpdate` | Untouched by CLI. Map `beforeUpdate` → `$effect.pre(...)` and `afterUpdate` → `$effect(...)` (plus `await tick()` when waiting on DOM updates). |
| Slots → snippets | Audit converted named slots and `let:` slot props against `{#snippet}` / `{@render}` rules (`references/svelte.md`). |

## Migrating SvelteKit 2 → 3

Do not hand-roll a Kit 3 upgrade from Kit 2 prep steps (`vite.config` move, `$app/state`, or opt-in explicit env above). Run the task-based CLI migrator:

```bash
npx sv migrate sveltekit-3 --tasks all --confirm
# Non-interactive: add --no-git-check --install <pm> (or --no-install)
```

- Includes `$app/state` conversion (no separate `sv migrate app-state` needed).
- **Automated:** bumps `package.json` to Kit 3, TS 6 peer, matching adapter majors, and `#lib` `imports`; moves `svelte.config.js` into `sveltekit({...})` in `vite.config` and deletes it; retargets `tsconfig` to `$app/tsconfig`; rewrites `$lib/x` → `#lib/x.js`, folder matchers → `src/params.ts` (`defineParams`), `$env/static/*` → `$app/env/*` + generated `src/env.ts`, `$app/stores`/`$page` → `$app/state`/`page`, `pushState`/`replaceState` → `goto({ shallow, state, replace })`, external redirects → `{ external: true }`, hook types → `@sveltejs/kit/hooks`.

### Manual `MIGRATION_TASKS.md` & Unlisted Traps

Work through `MIGRATION_TASKS.md` one task per commit (`https://svelte.dev/docs/kit/migrating-to-sveltekit-3`):

- **Fix removed config options first:** `svelte-kit sync` hard-fails with named errors (e.g. `config_option_removed_check_origin`) until removed keys are cleared.
- **`MIGRATION_TASKS.md` scope:** `$service-worker` replacement (`self` from `$app/service-worker`, `version` from `$app/env`, assets from `$app/manifest` — no `build`/`files` rename — plus separate SW TS project), `error(status, {...})` → `error(status, message)`, `invalidateAll` → `refreshAll` (preserves `page.state`), `json`/`text` → `Response.json`/`new Response`, `csrf.checkOrigin` removal, and `goto` destination audit.
- **Generated `src/env.ts` build trap:** all detected vars default to required at build time. Wrap runtime-only/optional vars with `building ? v.optional(...) : ...` or builds fail with `env_invalid`.
- **Deprecations left working:** page-level `export const snapshot` still compiles on Kit 3; migrate to `snapshot()` incrementally.
- **Three traps `svelte-check` catches that `MIGRATION_TASKS.md` omits:**
  1. `sequence<Handle>(...)` keeps its obsolete type arg — Kit 3 `sequence` takes none; drop `<Handle>`.
  2. Generated `src/params.ts` function matchers have implicit-`any` params — annotate `(param: string)`.
  3. Generated `"#lib"` barrel entry points to `src/lib/index.js` even if absent — create it or remove the bare `"#lib"` key in `package.json`.
- **String-literal mocks (`vi.mock` / `jest.mock`):** migrator rewrites `import` statements, **not** module strings. Grep the full repo (`*.test.*`, `*.spec.*`, setup files, fixtures) for `$app/stores`, `$app/environment`, `$env/`, `$lib`, and `$service-worker`.
- **npm dist-tag lockfile pitfall:** bare `npm install` does not re-resolve a dist-tag once pinned in `package-lock.json`. If `npm install` reports "up to date" on an old line, reinstall explicitly (`npm install @sveltejs/kit@latest @sveltejs/adapter-<name>@latest`).
- **Manual markers:** Search for and resolve `@migration-task` comments left by `sv migrate sveltekit-3` (legacy `svelte-5` uses `@migration`).
- **`@sveltejs/adapter-cloudflare@9` (Pages → Workers):** removed Cloudflare Pages and adapter `fallback` (Workers-only; `adapter-auto@9` also targets Workers). Remove `pages_build_output_dir`, adapter `routes`, and `_routes.json`; switch `wrangler pages` → `wrangler dev`/`deploy` + Workers Builds; move fallback routing to Wrangler `assets.not_found_handling`; drop `paths.assets` (rejected); configure `worker` if needed (`wrangler ^4.162.0`).
- **TypeScript 6 peer vs TypeScript 7:** npm `typescript@latest` is `7.x`, but `@sveltejs/kit@3.4+` still peers `typescript ^6.0.0` (errors on TS 7 alone). Keep `typescript@~6`; for opt-in TS 7 `svelte-check`, use the dual install in `references/tooling.md`.

## Remote Functions Breaking-Only Upgrade Checklist

Remote functions stay opt-in experimental (`references/sveltekit.md`); stable `load`, form actions, and `+server` remain the default target. Fix breaking items first:

1. **Kit `2.58+`:** pass required `limit` to every `requested(query, limit)` call and destructure `{ arg, query }`.
2. **Kit `2.61+`:** replace removed `someQuery(...).run()` with `await someQuery(...)` (never keep `.run()` fallbacks).
3. **Kit `2.61+`:** update `enhance(...)` callbacks — they now receive a **form-instance copy** instead of `{ form, data, submit }`; call `await form.submit()`.
4. **Kit `3.x` deltas:** adopt mandatory `form.fields.foo.as(...)`, remove `event.url`/`event.params`/`event.route` reads in queries, expect wrong HTTP methods to be rejected (`3.4.0+`), and upgrade to **`3.4.1+`** (Kit 2 `2.70.4` lacks remote-function security backports).

## Post-Migration References

- Runes, snippets, attachments, `{const}`/`{let}`, async, motion: `references/svelte.md`
- SvelteKit 3 & remote functions: `references/sveltekit.md`
- CLI (`sv`), testing, & ecosystem libraries: `references/tooling.md`
