# Svelte 5 Reference (`svelte@5.61.1`)

Pure Svelte 5 runtime, compiler, reactivity, template, async, and motion rules.
Never mix legacy Svelte 3/4 syntax (`export let`, `$:`, `on:`, `<slot>`,
`createEventDispatcher`, `<svelte:component>`, `SvelteComponent`) in runes components.

## 1. Runes & State Architecture

- **`$state` & deep proxies:** `$state(init)` deeply proxies plain objects and
  arrays. Reassigning or mutating properties triggers granular updates. Class
  instances are **not** auto-proxied - declare reactive fields (`count = $state(0)`)
  inside the class instead.
- **`$state.raw` & `$state.snapshot`:** Use `$state.raw(largeData)` for large,
  immutable, or third-party objects (GeoJSON, ASTs, chart datasets, external SDK
  instances) updated only via whole-reference replacement. Use `$state.snapshot(proxy)`
  when passing state to `structuredClone`, `postMessage`, `indexedDB`, or external
  libraries expecting plain objects.
- **`$derived` & `$derived.by`:** Always compute derived values with `$derived(expr)`
  or `$derived.by(() => { ... })`. Since `5.25+`, `$derived` values can be
  temporarily overwritten by direct assignment for optimistic UI and automatically
  reset when upstream dependencies change - prefer writable `$derived` over
  `$state` + `$effect` sync bugs.
- **`$effect` discipline (last resort):** Use `$effect` **only** for DOM/external
  side effects (canvas, timers, IntersectionObserver, non-Svelte widgets) that
  cannot be expressed as `{@attach}` or event handlers.
  - **Never** synchronize state inside `$effect` (`$effect(() => { b = a * 2 })` -> use `$derived`).
  - Dependencies are tracked synchronously; values read **after** an `await` or
    inside `setTimeout` are **not** tracked.
  - Wrap reads that must not trigger re-runs in `untrack(() => ...)`.
  - Use `$effect.pre` only for pre-DOM-paint measurements (e.g., scroll capture).
  - `$effect` never runs during SSR - **however, `onDestroy` DOES run during SSR**;
    never access `window`/`document` inside `onDestroy` (return cleanup from
    `$effect`, `{@attach}`, or `onMount` instead).
- **Timing & batching:** State mutations are batched. Use `tick()` to await DOM
  updates, `settled()` (`5.36+`) to await all pending async/render work, and
  `flushSync(() => ...)` only when synchronous DOM measurement or third-party
  focus rules strictly require immediate commit. Since `5.61.0+`, `flushSync` warns
  (and becomes a no-op in Svelte 6) in invalid positions, and is ignored there in
  async mode.
- **Built-in reactive collections & media (`svelte/reactivity` & `.../window`):**
  - Prefer `SvelteMap`, `SvelteSet`, `SvelteURL`, `SvelteURLSearchParams`, and
    `SvelteDate` over manual `$state` reassignments on native collections.
  - Use `MediaQuery` (`new MediaQuery('(min-width: 768px)').current`) and
    `createSubscriber` for custom external event sources.
  - Import reactive viewport/network getters (`innerWidth`, `innerHeight`,
    `scrollX`, `scrollY`, `online`, `devicePixelRatio`) from
    `svelte/reactivity/window` (read via `.current`; `undefined` on SSR) instead
    of writing manual `window.addEventListener` `$effect` boilerplate.

## 2. Shared State, Modules & Context

- **`.svelte.ts` / `.svelte.js` rules:** Runes work inside `.svelte.ts` modules,
  **except** you **cannot directly export a reassigned `$state` variable** across
  modules (`export let x = $state(0); x = 1` fails). Export an object with
  reactive properties, getter/setter methods, or a class with `$state` fields.
- **SSR module-state trap:** Never store per-request or user-specific mutable
  `$state` at module scope in SSR apps - module singletons leak across concurrent
  users. Scope state to the component tree via context.
- **Type-safe Context (`createContext`, `5.40+`; 3rd `has` getter `5.57+`):**
  Prefer `createContext<T>()` from `svelte` over raw string-keyed
  `setContext`/`getContext`:

      import { createContext } from 'svelte';
      export const [getTheme, setTheme, hasTheme] = createContext<{ dark: boolean }>();

- **Stores (`svelte/store`):** Do **not** create `writable`/`derived` stores in
  new Svelte 5 code. Keep stores only when interfacing with external store-based
  libraries; inside `.svelte` files, `$store` auto-subscription remains valid.

## 3. Props, Bindings, Events & Custom Elements

- **`$props()` & `$props.id()`:** Destructure props via `let { count = 0, children, ...rest }: Props = $props();`.
  Props are reactive getters - avoid destructuring nested fields at top level if
  they must stay reactive (`let { user } = $props()`, read `user.name` in template
  or `$derived`). Use `const id = $props.id()` (`5.20+`) for SSR-safe unique DOM IDs.
- **`$bindable()` & function bindings:** Parent `bind:prop` is **illegal** unless
  the child explicitly declares `let { value = $bindable('') } = $props()`.
  Default to one-way props + callback props (`onchange?: (v: string) => void`);
  reserve `$bindable` for genuine two-way form/control primitives.
  - Use **function bindings** (`5.9+`) to transform/validate without extra state:
    `<input bind:value={() => raw, (v) => (raw = v.trim())} />`.
  - Built-in element dimensions (`bind:clientWidth`, `bind:contentRect`) are
    read-only ResizeObserver bindings.
- **Events:** Use standard DOM attributes (`onclick`, `oninput`, `onkeydown`),
  never `on:click`. Modifiers (`|preventDefault`, `|stopPropagation`) do not
  exist - call `e.preventDefault()` explicitly. Pass component events as normal
  callback props (`onselect?: (item: Item) => void`).
  - *Note:* Native `onwheel`/`ontouchstart` are passive by default unless attached
    via `{@attach}` / `svelte/events` `on(node, 'wheel', fn, { passive: false })`.
- **Custom Elements (`$host()`):** When compiling Web Components
  (`<svelte:options customElement="my-el" />`), dispatch DOM `CustomEvent`s via
  `$host().dispatchEvent(new CustomEvent('change', { detail }))`.

## 4. Template Syntax, Snippets, Styling & Attachments

- **Modern template tags (`5.56+`):**
  - Inside blocks (`{#if}`, `{#each}`, `{#snippet}`, component children),
    **`{const x = expr}` is NOT reactive by itself** (unlike legacy `{@const}`) -
    wrap reactive computations in **`{const x = $derived(expr)}`** (or use
    `{let x = $state(init)}` for local block state) to avoid stale values and
    `state_referenced_locally` warnings; use plain `{const x = expr}` only for
    non-reactive values. Keep legacy `{@const}` only on `<5.56` repos (`{@debug}`
    is deprecated since `5.60.1+` - use `$inspect`).
  - Inside async templates (`experimental.async`), `{let x = await promise}` is also non-reactive - use **`{const x = $derived(await expr)}`** whenever `expr` reads reactive state.
  - Always key `{#each items as item (item.id)}` when items mutate or reorder.
- **Dynamic components & elements:** Components are dynamic by default - render
  `<Tag />` or `<item.Component />` directly (never `<svelte:component>`). Use
  `<svelte:element this={tagName}>` for dynamic HTML tag strings.
- **Snippets (`{#snippet}` / `{@render}`):** Replace all `<slot>` and `let:` patterns.
  - Default content becomes the `children?: Snippet` prop, rendered via `{@render children?.()}`.
  - Named/parameterized slots become typed props (`row: Snippet<[Item, number]>`),
    rendered via `{@render row(item, i)}`. Snippets can be exported from `<script module>`
    when they do not reference instance state.
- **Class arrays & style props (`5.16+` / `5.19+`):** Pass `clsx`-style arrays/objects
  directly to `class={[ 'btn', isActive && 'active', { disabled } ]}` without
  installing `clsx`. Pass component CSS custom properties via `--theme-color={color}`
  or element `style:color={color}`.
- **Attachments (`{@attach}`, `5.29+`) over `use:` actions:** Prefer `{@attach fn}`
  for element lifecycle, third-party DOM widgets, focus traps, and tooltips.
  - Signature: `(element: Element) => void | (() => void)`.
  - Unlike legacy `use:action`, attachments **automatically re-run** (cleaning up
    first) whenever reactive state read inside the factory or attachment changes,
    compose cleanly on components via `{...restProps}`, and can bridge legacy
    actions via `fromAction(action, () => params)` (`svelte/attachments`, pass a
    getter for params).
- **Typing wrappers (`svelte/elements`):** Type native element wrapper components
  by extending `HTMLButtonAttributes`, `HTMLInputAttributes`, or `SvelteHTMLElements['div']`
  from `svelte/elements`.

## 5. Async Svelte, Boundaries & Error Handling

- **`<svelte:boundary>` (`5.3+` stable; `pending` requires `experimental.async`):**
  Catches rendering/effect errors via `failed` snippet and `onerror(error, reset)`.
  - **SSR rules:** A boundary with a `pending` snippet renders `pending` immediately during SSR and skips children/`hydratable()` (omit `pending` on SSR-critical content). By default, `render()` rethrows boundary errors on the server - pass `transformError` to `render(...)` to serialize a safe JSON object into `{#snippet failed(error, reset)}`.

      <svelte:boundary onerror={(e) => report(e)}>
        <Widget />
        {#snippet failed(error, reset)}
          <button onclick={reset}>Retry ({error instanceof Error ? error.message : 'Error'})</button>
        {/snippet}
      </svelte:boundary>

- **Async components & `await` expressions (`5.36+`, opt-in `compilerOptions.experimental.async: true`):**
  - Allows top-level `await` in `<script>`, `$derived(await fetch(...))`, and
    `{await promise}` / `{const data = $derived(await expr)}` (`5.56+`) directly in markup,
    coordinated by the nearest `<svelte:boundary>` `{#snippet pending()}` (avoid
    legacy `{#await}` blocks when `experimental.async` is enabled).
  - **Cancellation & eager feedback:** Call `getAbortSignal()` (`from 'svelte'`)
    synchronously **before** any `await` inside async `$derived` or `$effect`
    (`get_abort_signal_after_await` throws if called after `await`) so stale
    in-flight requests abort automatically. Use `$state.eager(value)` (`5.41+`)
    sparingly for immediate UI feedback before a pending `await` settles (e.g.,
    active nav link). Since `5.61.0+`, teardown functions can read the latest
    values with `$state.eager(...)` as well.
  - **`fork()` (`5.42+`) & `hydratable()` (`5.44+`, security floor `5.55.7+`):**
    Use `const f = fork(() => { state = next })` (`from 'svelte'`; `fork().commit()`
    inside an `$effect` or blocked flush context throws `fork_timing` since `5.61.0+`)
    outside effects to pre-evaluate upcoming async state transitions off-screen before
    `f.commit()` or `f.discard()`. Use `hydratable(key, () => promise)` to
    serialize async SSR results safely into HTML without double-fetching on
    hydration.
  - **Patch floor `5.60.2+`:** Always target `5.60.2+` when using `experimental.async`
    or `fork()` (fixes async hydration leaking past DOM boundaries and proxy
    `in`/`.length` checks inside active batches/forks; `5.59.2+` is mandatory for
    spread-attribute XSS `GHSA-p965-6jxv-r66x`).

## 6. Motion, Transitions & Imperative Lifecycle

- **Reactive motion (`svelte/motion`, `5.8+`) & a11y (`prefersReducedMotion`, `5.7+`):**
  Use class-based **`Spring`** and **`Tween`** (never legacy `spring()`/`tweened()` stores),
  and always respect `prefersReducedMotion.current` (also from `svelte/motion`):
  - *Reactive tracking (no `$effect` needed):*
    `const progress = Tween.of(() => pct, { duration: () => (prefersReducedMotion.current ? 0 : 250) });`
    (`Tween.of` takes an options object whose `duration` can be a function, not a
    getter function as 2nd arg) - read `progress.current` directly in markup.
  - *Imperative event-driven updates (pointer/drag/click):*
    `const coords = new Spring({ x: 0, y: 0 });` - inside `onpointermove`:
    `coords.set({ x: e.clientX, y: e.clientY }, { instant: prefersReducedMotion.current });`
- **Transitions & FLIP (`svelte/transition`, `svelte/animate`):** Transitions in
  Svelte 5 are local by default (`|local` is redundant); add `|global` only
  when parent block mounts should animate nested children. `animate:flip` works
  only on immediate children of a keyed `{#each}`.
- **Imperative mounting & SSR (`svelte` & `svelte/server`):**
  - Client: `const app = mount(App, { target, props })`, `hydrate(App, { target, props })`,
    and `unmount(app)` (never `new App({ target })` or `app.$destroy()`).
  - Server: `const { body, head } = render(App, { props })` (or `await render(...)`
    with `experimental.async`; `html` is deprecated) from `svelte/server`.
- **Custom Renderers (`5.59+`, `compilerOptions.experimental.customRenderer`):**
  Opt-in non-DOM renderer API (`createRenderer` from `svelte/renderer`); `5.60.0+`
  adds full `bind:this` support on custom host elements. Never assume enabled
  unless configured in `svelte.config.*` / `vite.config.*`.
