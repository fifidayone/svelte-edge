---
name: svelte-edge
description: >-
  Modern Svelte 5 (runes, snippets, attachments, async) and SvelteKit 3
  (plus SvelteKit 2 legacy) coding guidance, version gates, CLI workflows,
  and ecosystem selection. Use whenever reading, writing, debugging, testing,
  or migrating Svelte or SvelteKit code.
---

# Svelte Edge

Correction and architecture layer for Svelte 5 and SvelteKit. Inspect
`package.json` and `vite.config.*`/`svelte.config.*` first for versions, Kit
generation, and opt-in flags. Default to TypeScript unless the repo uses JS.

## Core Invariants

- **Generation coherence:** Default to Svelte 5 runes + SvelteKit 3 (use
  `references/legacy-migration.md` only for `@sveltejs/kit@2.*`). Preserve
  style on tiny legacy fixes; never mix generations (`export let`/`$props()`,
  `on:`/`onclick`, `<slot>`/snippets, `{@const}`/`{const}` on 5.56+,
  `createEventDispatcher`, `<svelte:component>`, `SvelteComponent`).
- **Stable-first:** Experimental flags (`experimental.async`,
  `experimental.customRenderer`, `remoteFunctions`, `forkPreloads`) are opt-in:
  state flag + min version; never treat absent flags as defaults or bugs.
- **Security & server safety:** No unsanitized user data in `{@html}`; no
  per-user mutable state in server modules; no writes or side effects in `load`.
- **Version honesty:** State min version/flag blockers instead of downgrading.
  Verify material edits with `npx sv check` + targeted tests.

## Reference Routing

| Mode / Trigger | Read |
|---|---|
| **Svelte 5:** runes (`$state`/`$derived`/`$effect`/`$props`/`$bindable`/`$host`), `untrack`/`flushSync`/`tick`, `bind:`, classes, `.svelte.ts`, `createContext`, `svelte/reactivity`, stores, `{const}`/`{let}`, `class={[...]}`, snippets, `{@attach}`, `svelte/elements`, hydration, `mount`/`hydrate`/`render`, async (`await`, `<svelte:boundary>`, `getAbortSignal`, `fork`, `hydratable`, `customRenderer`), motion (`Spring`/`Tween`, `prefersReducedMotion`, `transition:`/`animate:`) | `references/svelte.md` |
| **SvelteKit 3 (default):** `load`, actions, `+server`, SSR safety, `vite.config`, `#lib`, `src/params.ts`, `src/env.ts`, navigation, snapshots, service workers, adapters, errors, opt-in remote functions (`query`/`form`/`command`/`prerender`, `remote.ts`/`*.remote.ts`, `experimental.remoteFunctions`) | `references/sveltekit.md` |
| **CLI, testing & libraries:** `sv create/add/migrate/check`, flags, adapters, `devtools`, `ai-tools`, `svelte-check`/TS floors, Vitest/Playwright/Storybook, `.svelte.test.ts`, `$effect.root`, package shortlist (before hand-rolling modal, combobox, table, datepicker, dnd, toast) | `references/tooling.md` |
| **Legacy & migration (on-demand):** `@sveltejs/kit@2.*` (`kit.experimental.*`, `$lib`, `$env/*`, `svelte.config.js`), or migrating Svelte 4->5, Kit 2->3, Cloudflare Pages->Workers, or remote functions | `references/legacy-migration.md` |

## Baseline & Active Security Floors

Baseline (**2026-12-01**): `svelte` **5.59.2**, `@sveltejs/kit` **3.4.1**
(legacy **2.70.4**), `sv` **1.7.1**, `svelte-check` **4.7.9**,
`svelte-language-server` **0.18.8**, `vite` **8.4.0**,
`@sveltejs/vite-plugin-svelte` **7.3.2**.

| Area | Min Safe | Why |
|---|---|---|
| Vite (**CRITICAL**) | `8.3.7+` (`8.2.5+`/`8.1.7+`/`7.3.8+`/`6.4.6+`) | `__vite-browser-external` RCE (`CVE-2026-140097`) + Win `server.fs.deny` |
| `svelte-language-server` (**HIGH**) | `0.18.8+` | 3 untrusted-workspace execution advisories (Nov 30) |
| SvelteKit 3 (**HIGH**) | `3.4.1+` | Stack-trace read (`GHSA-ggm8-cv6q-2c35`), `src/params` leak (`CVE-2026-128118`), remote-form DoS (`CVE-2026-128120`). Peers: Svelte `^5.57.1`, Vite `^8.0.12`, TS 6, Node `22.17+` |
| SvelteKit 2 (legacy) | `2.70.4+` *(caveat)* | Oct 5/29 subset only; **lacks Nov 25 & remote-function backports** (upgrade to `3.4.1+` if exposed) |
| Svelte 5 & tags | `5.59.2+` (tags `5.56+`) | Spread XSS (`GHSA-p965-6jxv-r66x`), destructuring DoS (`GHSA-6mgr-mcq2-29qx`), `hydratable` (`5.55.7+`), `transformError` (`5.53.5+`) |
| Adapters (Kit 3) | `node 6.0.6+`, `vercel 7.0.2+`, `static 4.0.1+`, `cloudflare 8.0.2+` | `adapter-node` HIGH crash (`GHSA-h6r2-rmf2-rm62`); `cloudflare 9.0.1` Workers-only |
