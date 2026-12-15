<div align="center">

<h1>svelte-edge</h1>

<p>
  <b>Models don't write bad Svelte. They write old Svelte.</b>
</p>

<p>
  <a href="https://github.com/fifidayone/svelte-edge/releases"><img src="https://img.shields.io/badge/version-v0.4.2-ff3e00?style=flat-square&labelColor=09090b&logo=github&logoColor=ffffff" alt="version"></a>
  <a href="https://svelte.dev"><img src="https://img.shields.io/badge/Svelte-5.59.2+-27272a?style=flat-square&labelColor=09090b&logo=svelte&logoColor=FF3E00" alt="Svelte 5.59.2+"></a>
  <a href="https://svelte.dev/docs/kit"><img src="https://img.shields.io/badge/SvelteKit_3-3.4.1+-ff3e00?style=flat-square&labelColor=09090b&logo=svelte&logoColor=FF3E00" alt="SvelteKit 3.4.1+"></a>
  <a href="https://svelte.dev/docs/kit"><img src="https://img.shields.io/badge/SvelteKit_2-maintenance_&_migration-27272a?style=flat-square&labelColor=09090b&logo=svelte&logoColor=FF3E00" alt="SvelteKit 2 maintenance and migration"></a>
  <a href="https://github.com/fifidayone/svelte-edge/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-27272a?style=flat-square&labelColor=09090b" alt="license"></a>
</p>

</div>

---

**svelte-edge** is a lightweight correction layer between a capable model and a moving framework. It doesn't try to teach Svelte from scratch — it pins generated code to verified version floors, keeps every component on a single syntax generation, and catches the API shifts, compiler traps, and security advisories that happened after training data froze.

## What it enforces

- **One generation per component** — Svelte 4 syntax never leaks into Svelte 5 code, and legacy files stay coherent when patched
- **SvelteKit 3 by default, Kit 2 when needed** — complete SvelteKit 3 architecture (`vite.config`, `#lib`, `src/env.ts`, `src/params.ts`, opt-in remote functions), a dedicated adapter reference (Cloudflare Workers `adapter-cloudflare@10`, Bun, Node, Vercel, Netlify, static), plus on-demand Kit 2 maintenance and migration guidance for older projects
- **Active security floors** — minimum safe versions for critical and high advisories across Svelte, SvelteKit, Vite, `svelte-language-server` / `svelte-check`, and official adapters
- **Stable first** — experimental features (`experimental.async`, `remoteFunctions`, `forkPreloads`, `customRenderer`) stay opt-in with explicit flags and version gates

## How it's structured

Designed around progressive disclosure so the agent loads only what the task needs (typically **1 read per work mode**, ~53 KB total across 6 files):

| File | What it covers |
|---|---|
| `SKILL.md` | Always-loaded router (~6 KB), core invariants, and active security floors |
| `references/svelte.md` | Svelte 5 runes and state architecture, shared state and context, props and bindings, template syntax, snippets, attachments, async Svelte, error boundaries, and motion |
| `references/sveltekit.md` | Complete SvelteKit 3 architecture (`vite.config`, `#lib`, `src/env.ts`, `src/params.ts`), routing, `load`, form actions, hooks and security, and opt-in remote functions |
| `references/adapters.md` | SvelteKit 3 deployment matrix for Cloudflare Workers (`adapter-cloudflare@10`, `cloudflare.config.ts`, `cloudflare:workers`), Bun, Node, Vercel, Netlify, and static, with runtime bindings and adapter floors |
| `references/tooling.md` | `sv` CLI, `svelte-check` / TS 6 & TS 7 (`--tsgo` / `tsrs`) gates, Vitest, Playwright, and Storybook |
| `references/legacy-migration.md` | On-demand Kit 2 maintenance (conventions to keep in `@sveltejs/kit@2.*` projects) and migration: Svelte 4→5, SvelteKit 2→3, and the `adapter-cloudflare` `7/8 → 9 → 10` upgrade |

## Install

```bash
npx skills add fifidayone/svelte-edge
```

Works with any agent, IDE, or CLI that supports `SKILL.md`.

## Baseline

**Validated December 16, 2026** — Svelte `5.61.1` · SvelteKit `3.5.3` (current stable) / `2.70.4` (legacy) · `sv` `1.10.0` · `svelte-check` `4.8.1` · `svelte-language-server` `0.19.1` · Vite `8.4.4` · `@sveltejs/vite-plugin-svelte` `7.3.3`.

## License

MIT — see [LICENSE](LICENSE).
