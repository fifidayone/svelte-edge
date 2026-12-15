# SvelteKit 3 Platform Adapters & Runtime Bindings

Symmetric deployment matrix for SvelteKit 3 (`@sveltejs/kit@3.5.3`, Node `22.17+`).
For routing, `load`, form actions, hooks, and remote functions, see
`references/sveltekit.md`.

Configure adapters via `sveltekit({ adapter: adapter(...) })` in `vite.config.ts`
(or `npx sv add sveltekit-adapter="adapter:<target>"`). Pin explicit target
adapters over `@sveltejs/adapter-auto` (`10.0.0+`) in production repos for
deterministic builds and local runtime emulation.

- **Cloudflare Workers (`@sveltejs/adapter-cloudflare`):** Deploys to Cloudflare
  Workers Static Assets. Check `package.json` major version first - **never mix v9
  and v10 config styles**:
  - **`10.0.0+` (`10.0.1` current; `#17863` build-machine file leak patched in `9.0.1+` & `10.0.0+`):**
    Requires `@sveltejs/kit@^3.4.0` (`3.5.3` recommended - upgrade first if
    scaffolded with `sv create` `3.2.x`), `@cloudflare/vite-plugin@^2.0.0` (bundled
    as a direct adapter dependency), and `cf` (`1.1.0+`) installed explicitly (`npm i -D cf` - not bundled by the
    adapter/plugin; requires `"type": "module"` and Node.js `22.18+`, throws on
    Bun; on npm 11 run `npm install-scripts approve workerd` if gated; deploy
    with `npx cf deploy`). Switch via
    `npx sv add sveltekit-adapter="adapter:cloudflare"`; **never add `cloudflare()`
    separately in `vite.config.ts` `plugins`** (managed internally by
    `adapter-cloudflare@10`). Configured via **`cloudflare.config.ts`** at the
    Vite project root - lingering `wrangler.jsonc`/`wrangler.toml` without
    `cloudflare.config.ts` throws (convert via `npx cf migrate --bundler vite`);
    `cf workers types` / `cf dev` writes `.cloudflare/types/index.d.ts` - add
    `cloudflare.config.ts` and `.cloudflare/types` to `tsconfig.json` `include`
    and ignore `.cloudflare/` in `.gitignore`:

        import { bindings, defineConfig } from 'cf/config';
        export default defineConfig({
          worker: {
            name: 'my-app',
            compatibilityDate: '2026-12-01',
            env: { DB: bindings.d1({ name: 'app-db', id: 'local-app-db' }), KV: bindings.kv({ id: 'local-kv' }) }
          }
        });

    Adapter options `config` and `platformProxy` are **removed** - use `persistState`
    (stores local binding state under `<path>/v3`), `remoteBindings`, and `worker`
    (set `false` for static-only deploys; `10.0.1+` skips dev proxy when
    `worker: false` and restarts it on `cloudflare.config.ts`/secret edits) instead. Because `vite dev` still runs on Node rather
    than `workerd` (`#17749`), set explicit binding `id`s so `vite dev` and
    `vite preview` share local state (`#17969`), and verify env/JSON vars in
    `vite preview` (`vite dev` can leak `.env`/shell vars or stringify JSON
    vars, `#17968`).
  - **`9.x` (`9.0.1+` / `9.1.0`):** Configured via `wrangler.jsonc` (types via
    `wrangler types`); supports `config` and `platformProxy` options (`9.1.0` runs
    `vite preview` in `workerd`).
  - **Workers runtime APIs (`9.x` & `10.x` alike):** **`event.platform.env` is
    removed/obsolete** - access bindings (D1, KV, R2, Queues, AI, secrets) and
    lifecycle helpers directly via **`import { env, waitUntil } from 'cloudflare:workers'`**,
    geo/TLS metadata via `event.request.cf`, Worker cache via global `caches`, and
    bundled files via `read()` from `$app/server` (no `node:fs` unless specific
    `nodejs_compat` APIs apply). Custom exported Durable Objects / Workflows classes and `queue`/`scheduled`
    handlers are not supported directly in `adapter-cloudflare` (`#17749` - use
    a separate Worker + Service Binding). Note:
    `static/_headers` and `static/_redirects` apply to static assets only, not
    Worker-rendered responses.
- **Bun (`@sveltejs/adapter-bun@1.0.3+`):** Official standalone `Bun.serve` /
  `Bun.file` server (requires Bun `1.4+`) with `buildOptions: { compile: true }`
  single-executable support and `event.platform.server`. Production build **must**
  run under Bun (`bun --bun run build`, start via `bun ./build`). Caveat (`#17971`,
  still open in `1.0.3`): static routes are indexed at build time - deleting
  `build/client/**/*.map` files *after* `adapt` runs causes `500 ENOENT` instead of `404`.
- **Node (`@sveltejs/adapter-node@6.0.7+`):** Standalone Node `22.17+` server
  (`node build`). Security floor `6.0.6+` (`GHSA-h6r2-rmf2-rm62` / `CVE-2026-149505` crash fix);
  `6.0.7+` serves static assets `<=64 KiB` without stream overhead. Static asset
  manifest is sealed at build time (files dropped into `build/client` post-build
  are ignored) and uses top-level `paths.origin` in `sveltekit({ ... })` /
  runtime `HOST`, `PORT`, `ORIGIN`, `ADDRESS_HEADER`, `XFF_DEPTH`,
  `BODY_SIZE_LIMIT`, and `SHUTDOWN_TIMEOUT`.
- **Vercel (`@sveltejs/adapter-vercel@7.0.5+`):** Targets Vercel Node serverless
  functions (Fluid compute default, e.g., `runtime: 'nodejs24.x'`, ISR, `split`,
  `memory`, `maxDuration`, `@vercel/functions`). **Edge runtime is removed in v7.**
- **Netlify (`@sveltejs/adapter-netlify@7.1.1+`) & Static (`@sveltejs/adapter-static@4.0.1+`):**
  `netlify@7.1.1+` writes internal server files to `.netlify/v1/sveltekit` to
  prevent Frameworks API path collisions. For pure SSG/SPA (`adapter-static`), set
  `export const prerender = true` (or `fallback: '200.html'` / `'404.html'` for
  client-routed SPAs).
