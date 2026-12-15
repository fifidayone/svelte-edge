# Legacy Maintenance & Migration Reference

On-demand guidance for maintaining `@sveltejs/kit@2.*` repositories and executing
upgrades: Svelte `4 -> 5`, SvelteKit `2 -> 3`, and `@sveltejs/adapter-cloudflare`
`7/8 -> 9 -> 10`. Never apply SvelteKit 3 conventions inside a Kit 2 repo unless
explicitly migrating.

## 1. Maintaining `@sveltejs/kit@2.*` (Legacy Mode)

When `package.json` pins `@sveltejs/kit@^2.*` (latest legacy baseline `2.70.4`):

- **Security caveat (CRITICAL):** `@sveltejs/kit@2.70.4` includes only the Oct 2026
  subset of patches; it **does not receive Nov 2026 advisories** (`GHSA-ggm8-cv6q-2c35` / `CVE-2026-149499`
  stack-trace source read, `CVE-2026-128118` params leak, `CVE-2026-149506`
  remote-form DoS). Flag upgrading to `@sveltejs/kit@3.4.1+` whenever those
  surfaces are exposed.
- **Kit 2 conventions to preserve (do NOT mix Kit 3 APIs here):**
  - Config lives in **`svelte.config.js`** (`kit: { adapter, alias, csrf, experimental }`)
    paired with `sveltekit()` (zero arguments) in `vite.config.ts`.
  - Keep **`$lib/...`** imports, **`.svelte-kit/tsconfig.json`** in `tsconfig.json`,
    **`src/params/<name>.ts`** (`export function match(param)`), **`$env/static/*`** /
    **`$env/dynamic/*`**, **`$app/environment`**, and **`$service-worker`**.
  - On Kit `2.12+` with Svelte 5, prefer `$app/state` over `$app/stores` (`$app/stores`
    is deprecated in `2.12+` and removed in `3.0`) and `resolve`/`asset` from
    `$app/paths` (`2.26+`), while keeping `svelte.config.js`.

## 2. Migrating Svelte 4 -> Svelte 5 (`npx sv migrate svelte-5`)

Run `npx sv migrate svelte-5` first, then manually audit what the codemod cannot
safely rewrite:

- **Props & two-way bindings:** `export let foo` becomes `let { foo } = $props()`.
  Audit every `$bindable()` added conservatively by the codemod - remove `$bindable()`
  unless parent components genuinely use `bind:prop`.
- **Reactivity (`$:` -> `$derived` / `$effect`):** The codemod often turns `$:`
  statements into `run(() => { ... })` (`svelte/legacy`) or `$effect`. Refactor
  derived computations into `$derived` / `$derived.by` and state mutations into
  event handlers or writable `$derived` (`5.25+`).
- **Events & Slots:** Convert `createEventDispatcher()` to typed callback props
  (`onsubmit?: (data: T) => void`), `on:click|preventDefault` to explicit
  `onclick={(e) => { e.preventDefault(); ... }}`, and `<slot>` / `let:item` to
  `{#snippet}` + `{@render children?.()}`.
- **Actions & Motion:** Migrate `use:action` with reactive parameters to
  `{@attach ...}` (`5.29+`), `spring`/`tweened` stores to `Spring`/`Tween` classes
  (`svelte/motion`), and `<svelte:component this={Comp}>` to direct `<Comp />`.
- **Imperative tests & entrypoints:** Replace `new Component({ target, props })`,
  `$set`, `$on`, and `$destroy()` with `mount`, `hydrate`, reactive prop objects,
  callback props, and `unmount`.
- **Template tags (`5.56+`):** Replace reactive `{@const x = expr}` inside blocks
  with `{const x = $derived(expr)}` (plain `{const x = expr}` is non-reactive!)
  once `svelte@^5.59.2` (`5.61.1` current) is installed.

## 3. Migrating SvelteKit 2 -> SvelteKit 3 (`npx sv migrate sveltekit-3`)

Prerequisites: Node `22.17+`, `svelte@^5.59.2` (`5.61.1` recommended), `vite@^8.3.7`
(`8.4.4` current), `typescript@^6.0.0` (or `7.1+` on Kit `3.5.0+`). Run
`npx sv migrate sveltekit-3 --tasks all --confirm` (`sv@1.9.0+`, non-interactive,
already includes `app-state`; note legacy `sv migrate svelte-5` delegates to
interactive `svelte-migrate@1`), then verify every breaking surface:

| Kit 2 Surface | Kit 3 Replacement (`@sveltejs/kit@3.4.1+` / `3.5.3`) |
|---|---|
| `svelte.config.js` + `sveltekit()` | Delete `svelte.config.js`; move Kit & `vite-plugin-svelte` options top-level into `sveltekit({ ... })` in `vite.config.ts` (`vitePlugin` removed; `prerender.origin` -> `paths.origin`; `experimental.tracing` -> `tracing`; remove `@sveltejs/kit/node/polyfills`) |
| Vite 6/7 `rollupOptions` & `esbuild` | Vite 8 Rolldown/Oxc: `build.rolldownOptions` & `oxc` |
| `$lib/*` imports | `package.json` `"imports": { "#lib": "./src/lib/index.js", "#lib/*": "./src/lib/*" }` -> `#lib/*` with mandatory explicit extensions (`.js` preferred for ESM, e.g. `.svelte.js` for `.svelte.ts`; `.ts` also resolves under `$app/tsconfig`; `.svelte` for components; never extension-less) across JS/TS, `.svelte`, `.storybook/`, and `<style>` blocks (`sv@1.9.0` + Vite `8.4+`) |
| `.svelte-kit/tsconfig.json` | Root `tsconfig.json` extends `"$app/tsconfig"` with explicit `"include"`/`"exclude"` (`exclude: ["src/service-worker"]`); add separate `src/service-worker/tsconfig.json` extending `"$app/tsconfig/service-worker"` |
| `src/params/<name>.ts` (`match`) | Single `src/params.ts` via `export const params = defineParams({ ... })` (`@sveltejs/kit/params`) with explicit param types |
| `$env/static/*`, `$env/dynamic/*`, `$app/environment` | Declare in `src/env.ts` (`export const variables = defineEnvVars(...)` from `@sveltejs/kit/env`); read via `$app/env/private`, `$app/env/public`, and `$app/env` (`%sveltekit.env.VAR%` in `app.html`) |
| `$app/stores` (`$page`, `$navigating`, `$updated`) | `$app/state` (`page`, `navigating`, `updated.current`; `page.url` is readonly) |
| `base`, `assets`, `resolveRoute` (`$app/paths`) | `resolve('/route/[id]', { id })` (no leading `/` for pathnames) and `asset('file.png')` (no leading `/`) from `$app/paths` |
| `invalidateAll()`, `pushState`/`replaceState`, `goto` opts | `refreshAll()`, and `goto(url, { state, replace: true, reset: false, shallow: true, persistState })` (`replaceState` -> `replace`; `keepFocus`/`noScroll` -> `reset: false`) |
| `$service-worker` | `$app/manifest` (`immutable` -> `a.path`, `assets` -> `asset(a.path)`, `prerendered` -> `resolve(p.path)`; all `{ path }[]`) + `$app/env` (`version`) + `$app/service-worker` (`self`) |
| `csrf.checkOrigin: false` | `csrf: { trustedOrigins: ['https://...'] }` |
| `error(status, obj)`, hooks, `handleValidationError` & `204` | `error(status, 'msg', extra?)` requires string 2nd arg; hook types (`Handle`, `Reroute`, `Transport`, etc.) move to `@sveltejs/kit/hooks`; `handleError` removes top-level `status`/`message` (discriminate on `kind`, read `input.error`; `handleValidationError` folds into `kind: 'validation'`, runs for expected errors too); `204` has no body |

## 4. Migrating `@sveltejs/adapter-cloudflare` (`7/8 -> 9 -> 10`)

Cloudflare deployments shifted across two major architectural boundaries - inspect
both `package.json` and project root config files before editing:

- **Step A - `v7 / v8 -> v9` (Pages to Workers & `cloudflare:workers`):**
  1. Migrate Cloudflare Pages (`pages_build_output_dir`, `_routes.json`,
     `adapter-cloudflare-workers`) to **Cloudflare Workers Static Assets**
     (target `9.0.1+` for `#17863` build-machine file leak fix).
  2. Replace **all** `event.platform?.env`, `platform?.context.waitUntil`, and
     `platform?.caches` usages:
     - Bindings & background tasks: `import { env, waitUntil } from 'cloudflare:workers';`
     - Request metadata: `event.request.cf` (instead of `platform.cf`)
     - Cache API: global `caches`
  3. Move response header/redirect logic targeting SSR routes out of
     `static/_headers` and `static/_redirects` into `src/hooks.server.ts` or
     `+server.ts` (Workers Static Assets applies those files strictly to static assets).
- **Step B - `v9 -> v10.0.0+` (`wrangler.jsonc` to `cloudflare.config.ts` & Vite Plugin v2):**
  1. Upgrade to `@sveltejs/kit@^3.4.0` (`3.5.3` recommended),
     `@sveltejs/adapter-cloudflare@^10.0.1` (`#17863` is patched in `9.0.1+` &
     `10.0.0+`; bundles `@cloudflare/vite-plugin@^2.0.0`), and install `cf`
     (`1.1.0+`) explicitly (`npm i -D cf` - not bundled; requires Node.js
     `22.18+` & `"type": "module"` - not Bun; on npm 11 run
     `npm install-scripts approve workerd` if gated). Do **not** add
     `cloudflare()` separately in `vite.config.ts` `plugins`.
  2. Replace `wrangler.jsonc` / `wrangler.toml` with **`cloudflare.config.ts`**
     at the Vite project root (`npx cf migrate --bundler vite`;
     `import { bindings, defineConfig } from 'cf/config'`). Lingering `wrangler.*`
     files without `cloudflare.config.ts` throw.
  3. Add `.cloudflare` to `.gitignore`, add `cloudflare.config.ts` and
     `.cloudflare/types` to `tsconfig.json` `include`, and point ambient Worker
     binding types to `.cloudflare/types/index.d.ts` (generated via
     `cf workers types`, replacing `wrangler types` output).
  4. Remove deleted adapter options in `vite.config.ts`:
     - Delete `config` (auto-discovered from `cloudflare.config.ts`).
     - Replace `platformProxy: { persist, ... }` with `persistState` and
       `remoteBindings` (note: local binding state persists under `<path>/v3`).

## 5. Post-Migration Verification Checklist

1. Run `npx svelte-kit sync` (and `npx cf workers types` / build sync if on Cloudflare v10).
2. Run `npx sv check` (`svelte-check@4.7.9+`) with zero errors and zero legacy warnings (plus `npx tsc --noEmit -p src/service-worker/tsconfig.json` if a service worker exists).
3. Grep for leftover mixed-generation artifacts: `svelte.config.`, `\$lib/`,
   `\$app/stores`, `\$env/`, `platform\.env`, `export let `, `on:[a-z]+`, `<slot`,
   `createEventDispatcher`, `rollupOptions`.
4. Run unit/component tests (`vitest`) plus a real production build & preview
   smoke test (`vite build && vite preview` or `bun --bun run build`).
