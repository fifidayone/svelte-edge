# Svelte 5 Core: Runes, Templates, Async, and Motion

Default to runes mode for new Svelte 5 components.

## Runes, Reactivity, Context, and Bindings

### `$state`, `$derived`, `$effect`, and Component Runes
- **`$state` traps:**
  - Never destructure `$state` objects (`let { name } = $state(...)`) — loses reactivity; read properties directly or via `$derived`.
  - Write `obj.items ??= []; obj.items.push(x);` as two statements; combining mutates the un-proxied RHS (`assignment_value_stale`).
  - `raw === proxy` is always `false` (`state_proxy_equality_mismatch`); compare same-kind or via `$state.snapshot()`.
  - `let local = $state(prop)` captures initial value only (`state_referenced_locally`); use `$derived` for live tracking or `$state.snapshot(prop)` for a one-time copy.
  - Helpers: `$state.raw(val)` (non-proxied, reassignment-only), `$state.snapshot(val)` (plain immutable clone), `$state.eager(val)` (**5.41+**, immediate UI feedback during async updates; ignores uncommitted `fork()` values on **5.58.1+**).
- **`$derived` / `$derived.by`:** prefer over `$effect` for computed values; synchronous reads only. Temporary override is for optimistic UI, not writable source state.
  - Mutating state inside `$derived`, `$inspect`, or templates throws `state_unsafe_mutation` **lazily** on first read (**5.59.2+**: refused writes leave proxies/classes unchanged).
  - Creating `$derived` inside `$effect` causes `derived_inert` on teardown — declare at top level or in `$effect.root`.
- **`$effect` variants:** escape hatch for browser side effects, subscriptions, and external sync (never to mirror Svelte state). Tracks **synchronous reads only** (not after `await` or inside `setTimeout`).

| Variant | Use |
|---|---|
| `$effect(fn)` | Post-DOM-update effect; returned cleanup runs before re-run and destroy. |
| `$effect.pre(fn)` | Pre-DOM-update timing (replaces `beforeUpdate`). |
| `$effect.root(fn)` | Manual scope outside components; **must** call returned cleanup. |
| `$effect.tracking()` | `true` inside a reactive tracking context (for helpers/libraries). |
| `$effect.pending()` | Update-time pending count under `experimental.async` (see Async below). |

- **`$props` / `$bindable` / `$host` / `$inspect`:**
  - Never mutate non-bindable props (`ownership_invalid_mutation`); use callback props or `$bindable()`.
  - `$props.id()` (**5.20+**): SSR/hydration-stable per-instance ID (`for`/`id`/`aria-*`).
  - `$bindable(fallback?)`: opt-in two-way binding; bound parents (`bind:value`) must still pass a non-`undefined` value.
  - `$host()`: custom-element host access (`CustomEvent`). Normal components use callback props — `createEventDispatcher` is deprecated.
  - `$inspect(...)` / `$inspect.trace('label')` (first statement in body): dev-only debugging.

### Reactivity Control, Scheduling, and Bindings
- `untrack(() => val)`: read without subscribing. `flushSync(() => work())`: flush synchronously and return result (tests/DOM reads). `tick()`: await DOM updates. `settled()` (**5.36+**): await updates plus triggered async work.
- `onMount(fn)`: browser-only once after mount (never SSR). `onDestroy(fn)`: runs before unmount and **during SSR**. Replace `beforeUpdate`/`afterUpdate` with `$effect.pre`/`$effect`.
- **Function bindings (5.9+):** `bind:value={get, set}`; readonly bindings pass `null` getter (`bind:clientWidth={null, onResize}`).
- **`bind:this`:** `undefined` until mount — read in `$effect`/handlers; under strict TS type as `T | undefined` (`let el: HTMLElement | undefined = $state();`).
- **`bind:files`:** needs a `FileList` (`DataTransfer` in browser only, never SSR); auto-updates on form reset (**5.58.1+**).
- **Form-reset defaults:** `defaultValue` (inputs) / `defaultChecked` (checkboxes, **5.6+**), `<select defaultValue={x}>` (**5.57+**, clean default for `{#each}` options; initial binding wins unless nullish).

### Reactive Classes & Shared State (`.svelte.ts` / `.svelte.js`)
Class instances are not proxied. In `.svelte` / `.svelte.ts`, put `$state`, `$state.raw`, or `$derived` on class fields (or first in constructor):

```ts
export class Counter {
	count = $state(0);
	doubled = $derived(this.count * 2);
	reset = () => { this.count = 0; }; // arrow preserves `this` in onclick={counter.reset}
}
```

- **`this` & non-enumerability:** regular methods lose `this` when passed directly (`onclick={counter.reset}` binds button) — use arrow fields or `onclick={() => counter.reset()}`. Compiled `$state` fields are private + prototype accessors, so `Object.keys(instance)` omits them.
- **No reassignable `$state` exports:** compiler rewrites file-locally, leaving importers stale. Valid module patterns:

```ts
export const appState = $state({ count: 0 }); // 1. mutated $state object (singleton)

let count = $state(0); // 2. private $state + accessors (singleton)
export const getCount = () => count;
export const inc = () => (count += 1);

export function createCounter() { // 3. factory (per-consumer state)
	let n = $state(0);
	return { get count() { return n; }, inc: () => (n += 1) };
}
```

- Passing a primitive `$state` to a function passes its snapshot value — pass a getter `() => count` or object.
- **SSR safety:** never store per-user mutable state in shared server modules — see `references/sveltekit.md`.

### Context, `svelte/reactivity`, and Store Interop
- **`createContext<T>()` (5.40+):** define in a plain `.ts` module for typed subtree state. Since **5.57+**, returns 3-tuple `[get, set, has]` (`[get, set]` still works) to check presence without throwing.
- **`set_context_after_init`:** call `setContext`/setter synchronously during init, never in `$effect` or after `await` (enforced under `experimental.async` from **5.56.0+**, after SSR `await` from **5.57.1+**, unconditional in Svelte 6).
- **`MediaQuery`:** use only when JS needs it (prefer CSS); no SSR media state (hydration shift risk).
- **Reactive built-ins:** `SvelteDate`, `SvelteMap`, `SvelteSet`, `SvelteURL`, `SvelteURLSearchParams`. `SvelteMap` adds `getOrInsert(k, v)` and `getOrInsertComputed(k, (k) => v)` (**5.57+**).
- **`createSubscriber`:** wrap `EventTarget`/observer APIs into reactive `.current` getters (`subscribe()` in getter; return teardown).
- **`svelte/reactivity/window`:** reactive `.current` exports (`innerWidth`, `innerHeight`, `outerWidth`, `outerHeight`, `scrollX`, `scrollY`, `online`, `devicePixelRatio`, `screenLeft`, `screenTop`). Undefined in SSR — guard in strict TS (`(scrollY.current ?? 0) > 8`). Use `<svelte:window>` for other events/bindings.
- **`svelte/store` interop:** use runes/modules for new state; read legacy/Observable stores via `fromStore(store)` (`.current`) instead of `.subscribe()`.

## Templates, Snippets, Attachments, and Imperative API

### Declaration Tags (`{const}` / `{let}`, Svelte 5.56+)
Use `{const ...}` / `{let ...}` in new 5.56+ runes components; `{@const ...}` is legacy.

```svelte
{#each boxes as box (box.id)}
	{const area = box.width * box.height}
	<p>{area}</p>
{/each}
{#if editing}
	{let draft = $state($state.snapshot(user.name))}
	{const greeting = $derived(`Hello ${draft}`)}
	<input bind:value={draft} /><p>{greeting}</p>
{/if}
```

- Valid anywhere in markup; lexical scope covers later siblings/descendants (inner names may shadow). Plain `let`/`const` is **not** reactive — use `$state`/`$derived` when needed.
- Preserve `{@const}` only for tiny edits in legacy files or `< 5.56` targets. Toolchain floors: `references/tooling.md`.

### Template, Markup, and Hydration Traps
- **Classes & lists:** prefer `class={['card', { active, disabled }]}` (**5.16+**) over `class:`; default to keyed `{#each items as item (item.id)}` when order/identity can change.
- **Events & legacy enforcement:** use `onclick={fn}`/`onsubmit={fn}` — never `on:` or modifiers (`onclick|preventDefault` fails compile; call `event.preventDefault()` in handlers). On **5.58.1+**, `on()` sibling listeners still run if an earlier listener calls `stopPropagation()`. Mixing `export let` (`legacy_export_invalid`), `$:` (`legacy_reactive_statement_invalid`), or modifiers fails compile; `on:`, `<slot>`, and `<svelte:options immutable|accessors>` warn only — gate CI with `svelte-check --fail-on-warnings`.
- **`</script>` in strings:** parser closes `<script>` at the first literal `</script>`, even in strings (`js_parse_error`); escape/split (`'<\/script>'` or `'<' + '/script>'`).
- **Literal `{` in markup:** starts Svelte syntax — `{#each}` in prose fails compile; `{const x = 1}`/`{@html x}` parse as tags and render nothing. Escape: `{'{const x = 1}'}`.
- **Duplicate `<style>`:** one top-level `<style>` per component (`style_duplicate`); merge into the existing block.
- **`<select multiple>`:** `value` must be array, `null`, or `undefined`; other values log `select_multiple_invalid_value` in dev and keep current selection.
- **Void `<svelte:element>`:** renders nothing when `this` is nullish; children inside a dynamic void tag (`br`, `hr`, `img`) are ignored with dev warning `dynamic_void_element_content` (literal void tags with children fail compile: `void_element_invalid_content`).
- **Control flow & directives:** `{:else}` followed by `{:else}`/`{:else if}` fails compile (**5.57.2+**); optional chaining in directive names (`use:a?.b`) works in **5.59.2+**.
- **Hydration stash-restore:** changing `<img>` `src` or `{@html}` on hydration triggers `hydration_attribute_changed` / `hydration_html_changed`; stash the value, omit in SSR, and restore in `$effect()`.
- **Theming & images:** prefer CSS custom properties over prop explosion; use `@sveltejs/enhanced-img` for local build-time images and `<img>`/`<picture>` for remote/runtime images.

### Snippets & Dynamic Components
Use `{#snippet}` + `{@render}` over slots; use implicit `children` for one primary region and guard optionals (`{@render header?.()}`).

```svelte
<script lang="ts" generics="T extends { id?: string | number }">
	import type { Snippet } from 'svelte';
	let { items, row }: { items: T[]; row: Snippet<[T]> } = $props();
</script>
<ul>{#each items as item (item.id ?? item)}{@render row(item)}{/each}</ul>
```

- **Direct-child named-prop trap:** a `{#snippet}` directly inside `<Comp>...</Comp>` becomes a **named prop** on `Comp`, NOT `children` — fails type-check if `Comp` has no matching prop (common inside `{#each}` wrapping a component). Declare outside and pass explicitly (`icon={icon}`).
- **Typing & variants:** use `Snippet` / `Snippet<[T]>` from `'svelte'` + `generics="T"`. Exported snippets share fragments across modules; use `createRawSnippet` (**5.5+**) only in advanced libraries (param getters, `{ render, setup? }`; treat HTML like `{@html}`).
- **Dynamic components:** component values are dynamic in runes mode — render `<Selected label="Current" />` directly, never `<svelte:component>`. Type with `Component<Props>` from `'svelte'` (not deprecated `SvelteComponent`, `ComponentType`, `ComponentEvents`).

### Attachments & Typed DOM Wrappers (`{@attach}`, Svelte 5.29+)
Prefer `{@attach ...}` over `use:` for new reactive/composable DOM behavior (falsy values skip attachment). Reruns when `fn`, `arg`, or setup-read state changes; for expensive setup, keep setup outer and read changing values in a nested `$effect` or getter.

```svelte
<script lang="ts">
	import type { Attachment } from 'svelte/attachments';

	function clickOutside(onoutside: () => void): Attachment<HTMLElement> {
		return (node) => {
			function handle(event: MouseEvent) {
				if (event.target instanceof Node && !node.contains(event.target)) onoutside();
			}
			document.addEventListener('click', handle, true);
			return () => document.removeEventListener('click', handle, true);
		};
	}

	let open = $state(true);
</script>
{#if open}<div {@attach clickOutside(() => (open = false))}>menu</div>{/if}
```

- **Forwarding & typed wrappers:** `{@attach}` on a component passes as a symbol-keyed prop; spread `{...props}` onto the DOM element. Type wrappers with `svelte/elements` (`HTMLButtonAttributes`, `SvelteHTMLElements['div']`):

```svelte
<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { HTMLButtonAttributes } from 'svelte/elements';
	let { children, ...props }: HTMLButtonAttributes & { children?: Snippet } = $props();
</script>
<button {...props}>{@render children?.()}</button>
```

- **Legacy action bridge (`fromAction`):** `import { fromAction } from 'svelte/attachments'; import { tooltip } from './legacy-actions.js';` -> `<button {@attach fromAction(tooltip, () => text)}>Hover</button>` (second arg returns the param directly — don't double-wrap).
- **`createAttachmentKey()`:** programmatic spread composition. Keep `use:` for ecosystem action interop or untouched legacy files. (On one element, `use:`, `{@attach}`, `bind:`, `on:`, `transition:`, `animate:` run in markup order — compiler behavior, not a contract.)

### Imperative & SSR API
Components are functions, not classes. Use `mount`, `hydrate`, and `unmount` from `'svelte'` (`const app = mount(App, { target, props }); await unmount(app, { outro: true });`).

- `hydrate` reuses SSR markup; `unmount(app, { outro: true })` awaits outros. Neither flushes effects synchronously — call `flushSync()` only for immediate DOM reads.
- **Synced union type (5.59.1+):** `mount` and `hydrate` share synced type parameters, so a union (`const fn = ssr ? hydrate : mount; fn(...)`) is directly callable.
- `bind:this` on a component exposes its `export`ed API, not `$set`/`$on`/`$destroy`; avoid `asClassComponent` outside strict legacy boundaries.
- **SSR `render()` (`svelte/server`):** returns `{ body, head }` (`html` deprecated: `html_deprecated`). Since **5.57+**, exports `RenderOutput`, `SyncRenderOutput`, `Csp`, `Sha256Source`.

## Async Svelte (Experimental Opt-In) & Custom Renderers

For SvelteKit remote functions (`remote.ts`/`*.remote.ts`), see `references/sveltekit.md`.

### Direct `await` (`compilerOptions.experimental.async`, Svelte 5.36+)
Opt-in experimental flag (never assume enabled). Unlocks top-level `await` in `<script>`, `{await expr}` in markup, and async `$derived(await ...)`:

```svelte
<script lang="ts">
	import { getAbortSignal } from 'svelte';
	let query = $state('svelte');
	let results = $derived(await search(query, getAbortSignal()));
</script>
<p>{(await getSummary()).title}</p>
```

- **`await_reactivity_loss`:** reading reactive state in an async function *after* an `await` loses tracking — pass values as args before awaiting (reliable **5.55.3+**).
- **5.57.2+:** fixes top-level `await` cleanup on destroyed components and event handlers after top-level `await`.

### `<svelte:boundary>` & `transformError`
```svelte
<svelte:boundary onerror={(err) => reportError(err)}>
	{#snippet pending()}<p>Loading…</p>{/snippet}
	{#snippet failed(_error, reset)}<p>Something went wrong.</p><button onclick={reset}>Try again</button>{/snippet}
	<UserPanel id={userId} />
</svelte:boundary>
```

- **SSR `pending` trap:** `pending` covers only the **first** async render (use `$effect.pending()` for updates). In SSR, a boundary with `pending` renders pending markup immediately — omit `pending` if SSR must block on data.
- **Error scope:** catches render/effect errors — and from **5.59.2+**, deferred `{#await}` branch errors. Does **not** catch event handlers, timers, or detached async work.
- **Never render raw `error.message`:** leaks server paths/internals; render generic UI in `failed` and report via `onerror`.
- **`onerror` + `reset()`:** **`await tick()` before `reset()`** inside `onerror(error, reset)` — sync `reset()` throws `svelte_boundary_reset_onerror`.
- **Framework boundaries:** unconditional on Kit 3 (`references/sveltekit.md`); opt-in `kit.experimental.handleRenderingErrors` on Kit 2.54+ (`references/legacy-migration.md`).
- **`transformError` (5.51+):** `render()`, `mount()`, and `hydrate()` accept `transformError` to return a serializable error for `failed` (Kit owns `render()`). Require **5.53.5+** if attacker-influenced data reaches it (`CVE-2026-27902`, SSR comment XSS).

### `getAbortSignal()`, `fork()`, `hydratable()`, and `customRenderer`
- **`getAbortSignal()`:** cancels in-flight work on dependency change or unmount. **BREAKING (5.58.1+):** under `experimental.async`, call `getAbortSignal()` **synchronously before `await`** (after `await` throws `get_abort_signal_after_await`; outside effect/derived throws `get_abort_signal_outside_reaction`).
- **`fork(...)` (5.42+):** advanced speculative-work API (preloading/optimistic prep), not default app code. **5.58.1+** hardens commits: superseded fork commits no longer throw, `$inspect`/`$state.eager` ignore uncommitted forks, hydration commits safely under concurrent updates.
- **`hydratable(key, fn)`:** low-level SSR data reuse (prefer Kit data APIs). Serializable returns; library-prefixed keys; injects into `<head>` (CSP needs nonce for dynamic SSR or hashes for prerendered HTML). Require **5.55.7+** for user data (`GHSA-f3cj-j4f6-wq85`, `CVE-2026-42573`); **5.59.2+** fixes promise-placeholder string collisions + `GHSA-p965-6jxv-r66x` / `GHSA-6mgr-mcq2-29qx`.
- **Experimental Custom Renderer (5.59.0+):** opt-in non-DOM renderers via `compilerOptions.experimental.customRenderer?: true | string | (({ filename }) => string | null)` and `<svelte:options customRenderer="..." />` (default-exporting `createRenderer`). Non-browser runtimes need `--conditions=svelte-custom-renderer` and `mount(..., { target, renderer })`. Do not enable for standard web apps.

## Motion, Transitions, and Animations

### `Spring`, `Tween`, and `prefersReducedMotion` (`svelte/motion`)
Prefer `Spring` and `Tween` (**5.8+**) over deprecated `spring`/`tweened` stores. `prefersReducedMotion` (**5.7+**) exposes reactive `.current: boolean`.

- `Spring.of(() => val, opts)` / `Tween.of(() => val, opts)` need an effect root (e.g. component init). `.set(val, opts)` returns a promise resolving when `current` catches up.
- **`SpringUpdateOptions`** uses `instant` and `preserveMomentum` (legacy `hard`/`soft` are store-only); **`TweenOptions`** uses `delay`, `duration`, `easing`, `interpolate`. Types (`TweenOptions`, `SpringOptions`, `SpringUpdateOptions`, `Updater`) export from `svelte/motion` in **5.55+**.
- **Reduced motion:** pass `instant: prefersReducedMotion.current` to `.set()`. `Tween.of` re-reads getters in `options` on each update, whereas `Spring` reads constructor options **once** — drive reactive reduced-motion snapping on `Spring` via `$effect`:

```svelte
<script lang="ts">
	import { Spring, Tween, prefersReducedMotion } from 'svelte/motion';
	let { target }: { target: number } = $props();

	const x = new Spring(0);
	$effect(() => { x.set(target, { instant: prefersReducedMotion.current }); });
	const y = Tween.of(() => target, {
		get duration() { return prefersReducedMotion.current ? 0 : 400; }
	});
</script>
<div style={`transform: translate(${x.current}px, ${y.current}px)`}>box</div>
```

Short-circuit element transitions identically: `transition:fly={{ y: prefersReducedMotion.current ? 0 : 20 }}`.

### Directives, Built-ins, and Custom Motion

| Directive | Behavior | Key Constraint |
|---|---|---|
| `transition:` | Bidirectional; reverses mid-flight | Enter & exit share one transition |
| `in:` / `out:` | Independent enter/exit effects | Does **not** reverse if interrupted |
| `animate:` | Reorder (`flip` from `svelte/animate`) | **Keyed** `{#each}` **immediate child**; index change only |

- **Local by default:** append `|global` (`transition:fade|global`) to trigger on outer block changes.
- **`svelte/transition`:** `fade`, `blur` (`amount`, `opacity`), `fly` (`x`, `y`, `opacity`), `scale` (`start`, `opacity`), `slide` (`axis: 'x' | 'y'`), `draw` (`speed`, `duration` — SVG `<path>`/`<polyline>` with `getTotalLength`), `crossfade` (`[send, receive]`). Common: `delay`, `duration`, `easing`.
- **`transition_slide_display`:** `slide` requires block/flex/grid layout; on `inline`, `inline-*`, `contents`, or `table` it does not animate and logs `transition_slide_display` in dev.
- **`svelte/easing`:** `(t: number) => number` (`linear`, `*In`/`*Out`/`*InOut` like `cubicOut`, `elasticOut`), interchangeable across transitions, animations, `Spring`, `Tween`.
- **Custom motion & events:** prefer `css` (off-main-thread Web Animations) over `tick`; `t` runs `0 → 1` (`in`) / `1 → 0` (`out`), `u = 1 - t`, `1` is resting state. Transition events: `onintrostart`, `onintroend`, `onoutrostart`, `onoutroend`.

```ts
import type { TransitionConfig } from 'svelte/transition';
import type { AnimationConfig } from 'svelte/animate';

type TransitionFn = (node: Element, params: unknown, options: { direction: 'in' | 'out' | 'both' }) => TransitionConfig;
type AnimationFn = (node: Element, geometry: { from: DOMRect; to: DOMRect }, params: unknown) => AnimationConfig;
```
