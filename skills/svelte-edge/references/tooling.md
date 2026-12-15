# Tooling & Testing Reference (`sv@1.10.0` / `svelte-check@4.8.1`)

CLI workflows, type-checking gates, and Svelte 5 testing patterns. Prefer
official `sv` workflows over ad-hoc setup.

## 1. Official `sv` CLI (`sv@1.10.0`)

Always run non-interactively in CI or automated tasks (`--no-install` when
batching changes; respect the repo's lockfile across `npm`, `pnpm`, `yarn`, `bun`, `deno`).

- **Scaffold (`npx sv create`):**
  `npx sv create <dir> --template minimal --types ts --add tailwindcss vitest playwright`
  - Templates: `minimal`, `demo`, `library`, `addon`.
  - Types: `--types ts` | `--types jsdoc` | `--no-types`.
  - Generated `.gitignore` (`sv@1.9.0+`) ignores `.svelte-kit`, `.cloudflare`, and build outputs.
  - **Template version lag:** `sv@1.10.0 create` still pins template versions (e.g.,
    `svelte@5.57.x`, `@sveltejs/kit@3.2.x`, `svelte-check@4.7.8`) below `SKILL.md`
    security floors and `adapter-cloudflare@10`'s `@sveltejs/kit >= 3.4.0` peer
    requirement - upgrade `svelte`, `@sveltejs/kit`, and `svelte-check` (and verify
    `vite >= 8.3.7`) to safe floors right after scaffolding.
- **Official add-ons (`npx sv add`):** Never hand-write configs for tools covered
  by official add-ons:
  - *Styling & UI:* `tailwindcss` (Vite plugin v4; supports plugins like typography/forms), `storybook`, `mdsvex`, `paraglide` (i18n).
  - *Data & Auth:* `drizzle` (SQLite/Postgres/MySQL + Docker/D1/Turso/Neon), `better-auth` (replaces legacy Lucia add-on).
  - *Quality & Testing:* `vitest` (unit + browser component setup), `playwright` (E2E), `eslint`, `prettier` (note: in `sv@1.9.0+`, `format`/`fmt` scripts invoke Prettier explicitly without falling back to an arbitrary global `prettier` binary).
  - *Adapters (`sveltekit-adapter`):* Supports all 7 official targets (`npx sv add sveltekit-adapter="adapter:<target>"`): `auto`, `node`, `cloudflare`, `vercel`, `netlify`, `static`, and `bun`; `sv@1.10.0+` defaults Cloudflare to
    `adapter-cloudflare@10` and drops the former `cfTarget` option.
  - *DX:* `devtools` (Svelte DevTools via `@sveltejs/vite-devtools-svelte`, replacing deprecated `inspector` option), `devtools-json` (Chrome DevTools workspace).
- **Migrations (`npx sv migrate`):** Run official codemods before manual edits
  (`sveltekit-3 --tasks all --confirm` is non-interactive (needs `svelte@5.59.2+` for
  trailing-comment parsing on `sv@1.10.0+`) and includes
  `app-state`; legacy `svelte-5` delegates to `svelte-migrate@1` and prompts
  interactively regardless of `--confirm`); see `references/legacy-migration.md`
  for post-codemod manual checks.

## 2. Type-Checking & TS 6 / TS 7 (`--tsgo` / `tsrs`) Gates

- **Primary verification command:** Run `npx sv check` (or `npx svelte-check --tsconfig ./tsconfig.json --fail-on-warnings`
  after `npx svelte-kit sync` in Kit projects); if `src/service-worker/tsconfig.json`
  exists, also run `npx tsc --noEmit -p src/service-worker/tsconfig.json` (excluded from root `tsconfig.json`).
- **Security floor:** Require `svelte-language-server@0.18.8+` (`0.19.1` current;
  moves `svelte` to `peerDependencies`) and `svelte-check@4.7.9+` (`4.8.1` current;
  bundles the language server with three HIGH untrusted-workspace execution fixes + `{const}`/`{let}` AST).
- **TypeScript 6 vs TypeScript 7 (`tsrs` / `7.1+`) compatibility:**
  - **Default (`typescript@^6.0.0`):** Pin `typescript@^6.0.0` (`typescript@7.0.x`,
    currently `latest` on npm, removed the JS compiler API and crashes
    `svelte-kit sync` and `svelte-check`; `tsconfig` `baseUrl` is also dropped).
    TS 6 defaults `types` to `[]` (no auto-loaded `@types/*`): install
    `@types/node` and add `"types": ["node"]` in `tsconfig.json` for `node:*`
    imports (`ts(2591)`).
  - **Opt-in TS `7.1+` / `tsrs` (only when requested or already in repo):** Still
    RC as of Dec 2026 (`7.1.1-rc` / `tsrs@7.1.0-rc.3`); on `@sveltejs/kit@3.5.0+`
    + `svelte-check@4.8.0+`, install `@sveltejs/ts-content-mapper` and add
    `"contentMappers": [{ "package": "@sveltejs/ts-content-mapper" }]` to
    `tsconfig.json` (pass `--tsgo` when checking with `tsrs`; never on pure TS 6).

## 3. Testing Runes, Components & Routes

- **Rune modules (`.svelte.test.ts`):** Name Vitest test files `*.svelte.test.ts`
  so the Svelte compiler transforms runes inside tests.
  - `$state` and `$derived` work directly inside `test(...)` bodies; call
    `flushSync()` (or `await tick()` / `await settled()`) when asserting
    synchronous DOM or batched reactive effects.
  - **`$effect` in tests requires `$effect.root`:** Calling `$effect` outside a
    component mount throws `effect_orphan`. Always wrap effect tests in
    `const cleanup = $effect.root(() => { ... });` and invoke `cleanup()` in
    `try / finally` or `onTestFinished(cleanup)`.
- **Component tests (`vitest-browser-svelte` preferred):**
  - Prefer **`vitest-browser-svelte`** (`const screen = await render(Comp, ...)`
    - **`render` is async** in Vitest 4+! - plus `page` / `userEvent` imported
    from **`vitest/browser`**, not legacy `@vitest/browser/context`, running on
    real Chromium via `@vitest/browser-playwright`) over `jsdom`/`happy-dom` -
    Svelte 5 attachments, ResizeObserver bindings, transitions, `<dialog>`/`popover`,
    and async boundaries rely on real browser APIs.
  - If maintaining an existing `@testing-library/svelte` (`^5.2.8+`) suite on
    `jsdom`, ensure `svelteTesting()` Vite plugin is active so client entrypoints
    resolve instead of SSR entrypoints.
- **SvelteKit unit & E2E testing:**
  - Unit-test pure server logic, `src/params.ts` matchers, and `+server.ts` /
    `load` functions by passing mocked `RequestEvent` inputs; avoid heavy mocks
    for full form progressive enhancement.
  - Use **`@playwright/test`** for end-to-end navigation, SSR -> hydration checks,
    CSRF/cookie auth flows, form actions, and adapter preview smoke tests (`vite preview`).
