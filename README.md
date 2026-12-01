<div align="center">

<h1>svelte-edge</h1>

<p>
  <b>Models don't write bad Svelte. They write old Svelte.</b>
</p>

<p>
  <a href="https://github.com/fifidayone/svelte-edge/releases"><img src="https://img.shields.io/badge/version-v0.3.0-ff3e00?style=flat-square&labelColor=09090b&logo=github&logoColor=ffffff" alt="version"></a>
  <a href="https://svelte.dev"><img src="https://img.shields.io/badge/Svelte-5.59+-27272a?style=flat-square&labelColor=09090b&logo=svelte&logoColor=FF3E00" alt="Svelte 5.59+"></a>
  <a href="https://svelte.dev/docs/kit"><img src="https://img.shields.io/badge/SvelteKit_3-3.4_stable-ff3e00?style=flat-square&labelColor=09090b&logo=svelte&logoColor=FF3E00" alt="SvelteKit 3.4 stable"></a>
  <a href="https://svelte.dev/docs/kit"><img src="https://img.shields.io/badge/SvelteKit_2-legacy-27272a?style=flat-square&labelColor=09090b&logo=svelte&logoColor=FF3E00" alt="SvelteKit 2 legacy"></a>
  <a href="https://github.com/fifidayone/svelte-edge/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-27272a?style=flat-square&labelColor=09090b" alt="license"></a>
</p>

</div>

---

**svelte-edge** is a lightweight correction layer between a capable model and a moving framework. It doesn't try to teach Svelte from scratch — it pins generated code to verified version floors, keeps every component on a single syntax generation, and catches the API shifts, compiler traps, and security advisories that happened after training data froze.

## What it enforces

- **One generation per component** — Svelte 4 syntax never leaks into Svelte 5 code, and legacy files stay coherent when patched
- **SvelteKit 3 by default, Kit 2 when needed** — complete SvelteKit 3 architecture (`vite.config`, `#lib`, `src/env.ts`, `src/params.ts`, Workers-only `adapter-cloudflare@9`, opt-in remote functions), plus a focused Kit 2 reference for older projects
- **Active security floors** — minimum safe versions for critical and high advisories across Svelte, SvelteKit, Vite, `svelte-language-server`, and official adapters
- **Stable first** — experimental features (`experimental.async`, `remoteFunctions`, `forkPreloads`, `customRenderer`) stay opt-in with explicit flags and version gates

## How it's structured

Designed around progressive disclosure so the agent loads only what the task needs (typically **1 read per work mode**, ~66 KB total across 5 files):

| File | What it covers |
|---|---|
| `SKILL.md` | Always-loaded router (~4 KB), core invariants, and active security floors |
| `references/svelte.md` | Svelte 5 runes, declaration tags, snippets, `{@attach}`, DOM/hydration traps, async Svelte, and motion |
| `references/sveltekit.md` | Complete SvelteKit 3 architecture, server safety, adapters, and opt-in remote functions |
| `references/tooling.md` | `sv` CLI, `svelte-check` / TS 7 `--tsgo`, Vitest, Playwright, Storybook, and curated ecosystem shortlist |
| `references/legacy-migration.md` | Cold-path reference for `@sveltejs/kit@2.*` projects and Svelte 4→5 / SvelteKit 2→3 migrations |

## Install

```bash
npx skills add fifidayone/svelte-edge
```

Works with any agent, IDE, or CLI that supports `SKILL.md`.

## Baseline

**Validated December 1, 2026** — Svelte `5.59.2` · SvelteKit `3.4.1` (current stable) / `2.70.4` (legacy) · `sv` `1.7.1` · `svelte-check` `4.7.9` · `svelte-language-server` `0.18.8` · Vite `8.4.0` · `@sveltejs/vite-plugin-svelte` `7.3.2`.

## License

MIT — see [LICENSE](LICENSE).
