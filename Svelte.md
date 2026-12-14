# 🧡 Svelte — The Complete Guide

> ✨ **The compiler framework that disappears — zero runtime overhead, pure performance**
> Created by Rich Harris · The framework that rethinks everything

---

## 📋 Table of Contents

1. [What is Svelte?](#what-is-svelte)
2. [Why Svelte?](#why-svelte)
3. [Installation & Setup](#installation--setup)
4. [Svelte File Structure](#svelte-file-structure)
5. [Reactivity](#reactivity)
6. [Props](#props)
7. [Template Syntax](#template-syntax)
8. [Events](#events)
9. [Bindings](#bindings)
10. [Lifecycle Functions](#lifecycle-functions)
11. [Stores](#stores)
12. [Transitions & Animations](#transitions--animations)
13. [Component Slots](#component-slots)
14. [Context API](#context-api)
15. [SvelteKit](#sveltekit)
16. [Best Practices](#best-practices)

---

## 🧠 What is Svelte?

**Svelte** is a **compiler-based JavaScript framework** that converts your components into highly efficient, imperative DOM manipulation code at **build time** — not at runtime.

> 💡 React, Vue, and Angular ship a runtime to the browser. Svelte **is** the runtime — it compiles itself away. The browser only receives lightweight vanilla JavaScript.

### 🔬 The Svelte Difference
```
React / Vue / Angular:
  Component Code → Ships to Browser → Runtime Framework → Updates DOM

Svelte:
  Component Code → Compiler → Efficient Vanilla JS → Ships to Browser → Updates DOM Directly
```

This means:
- 🪶 **Tiny bundle sizes** — no framework overhead in production
- ⚡ **Blazing performance** — direct DOM updates, no virtual DOM diffing
- 🧠 **Less boilerplate** — reactivity is just variables

---

## 🤔 Why Svelte?

| Feature | Benefit |
|---|---|
| 🪶 No Runtime | Near-zero bundle overhead |
| ⚡ No Virtual DOM | Direct DOM updates — extremely fast |
| ✍️ Less Boilerplate | Most concise syntax of any framework |
| 🧠 Intuitive Reactivity | `let count = 0` is reactive — just reassign! |
| 🎬 Built-in Transitions | Beautiful animations with zero deps |
| 📦 Small Bundles | Shipped code is minimal |
| 🏗️ SvelteKit | Full-stack with SSR, file routing, API routes |
| 😊 Developer Joy | Consistently top-ranked in developer happiness |

---

## 🚀 Installation & Setup

```bash
# Create a new SvelteKit project (recommended full framework)
npm create svelte@latest my-svelte-app

# Or plain Svelte with Vite
npm create vite@latest my-svelte-app -- --template svelte-ts

cd my-svelte-app
npm install
npm run dev
# → Opens at http://localhost:5173
```

```bash
# CLI options for SvelteKit:
# ✔ Which Svelte app template? › Skeleton project
# ✔ Add type checking with TypeScript? › Yes
# ✔ Add ESLint? › Yes
# ✔ Add Prettier? › Yes
# ✔ Add Playwright for E2E testing? › Yes
# ✔ Add Vitest for unit testing? › Yes
```

---

## 🧩 Svelte File Structure

A `.svelte` file has three optional sections:

```svelte
<!-- UserCard.svelte -->

<!-- 1️⃣ Script — Logic & State -->
<script lang="ts">
  import { createEventDispatcher } from 'svelte'

  export let name: string        // 📬 Props use `export`
  export let role: string = 'user'  // With default value
  export let avatar: string

  const dispatch = createEventDispatcher()

  let isActive = false

  function toggleActive() {
    isActive = !isActive
    dispatch('statusChange', { name, active: isActive })
  }

  // Reactive declaration ($:) — reruns when dependencies change
  $: greeting = `👋 Hello, ${name}!`
  $: badgeColor = isActive ? '#22c55e' : '#ef4444'
</script>

<!-- 2️⃣ Template — Markup -->
<div class="card" class:active={isActive}>
  <img src={avatar} alt={name} class="avatar" />
  <div class="info">
    <h2>{greeting}</h2>
    <span class="role">💼 {role}</span>
    <span class="dot" style="background:{badgeColor}" />
  </div>
  <button on:click={toggleActive}>
    {isActive ? '🔴 Deactivate' : '🟢 Activate'}
  </button>
</div>

<!-- 3️⃣ Styles — Scoped by default -->
<style>
  .card {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    transition: all 0.2s;
  }
  .card.active { border-left: 4px solid #22c55e; }
  .avatar { width: 60px; height: 60px; border-radius: 50%; }
  .dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; }
</style>
```

---

## ⚡ Reactivity

Svelte's reactivity is **the most intuitive** of any framework — it's just JavaScript variable assignment.

```svelte
<script lang="ts">
  // 🔄 Any variable is reactive — just reassign it!
  let count = 0
  let message = 'Hello!'
  let items: string[] = []

  function increment() {
    count++       // ✅ Svelte detects this and updates the DOM
  }

  function addItem(item: string) {
    items = [...items, item]  // ✅ Reassign to trigger reactivity
    // items.push(item)        // ❌ Mutation — Svelte might not detect this
  }

  function updateMessage() {
    message = 'World! 🌍'  // ✅ Simple assignment
  }

  // ─── Reactive Declarations ($:) ──────────────────────────────────────────
  // Recalculates whenever dependencies change (like computed in Vue)
  $: doubled = count * 2
  $: squared = count ** 2
  $: summary = `Count: ${count}, Doubled: ${doubled}`

  // Reactive statement — runs like an effect
  $: if (count > 10) {
    console.log('⚠️ Count is getting high!')
  }

  // Reactive block
  $: {
    console.log(`📊 Count changed to ${count}`)
    document.title = `Count: ${count}`
  }
</script>

<div>
  <h2>🔢 Count: {count}</h2>
  <p>📐 Doubled: {doubled} | Squared: {squared}</p>
  <button on:click={increment}>➕ Increment</button>
</div>
```

---

## 📬 Props

```svelte
<!-- Button.svelte -->
<script lang="ts">
  // Props are declared with `export let`
  export let label: string
  export let variant: 'primary' | 'secondary' | 'danger' = 'primary'
  export let size: 'sm' | 'md' | 'lg' = 'md'
  export let disabled: boolean = false
  export let loading: boolean = false

  // $$props — all passed props
  // $$restProps — all props not declared (spread to child)
</script>

<button
  class="btn btn-{variant} btn-{size}"
  {disabled}
  on:click
>  <!-- Pass event through with no handler -->
  {#if loading}
    ⏳ Loading...
  {:else}
    {label}
  {/if}
</button>

<!-- Usage in parent -->
<!-- <Button label="🚀 Submit" variant="primary" on:click={handleSubmit} /> -->
```

---

## 📝 Template Syntax

```svelte
<script>
  let user = { name: 'Alice', role: 'admin', score: 95 }
  let items = ['🍎 Apple', '🍌 Banana', '🍇 Grape']
  let isLoggedIn = true
  let promise = fetch('/api/data').then(r => r.json())
</script>

<!-- 📤 Interpolation -->
<h1>{user.name}</h1>
<p>{user.score > 90 ? '⭐ Excellent' : '👍 Good'}</p>

<!-- 🔀 if/else if/else -->
{#if user.role === 'admin'}
  <span>👑 Admin</span>
{:else if user.role === 'editor'}
  <span>✏️ Editor</span>
{:else}
  <span>👤 Viewer</span>
{/if}

<!-- 📋 each (loop) -->
{#each items as item, i (item)}
  <li>
    <span class="index">{i + 1}.</span>
    {item}
  </li>
{:else}
  <p>📭 No items found</p>
{/each}

<!-- ⏳ Await (handle async data inline!) -->
{#await promise}
  <p>⏳ Loading data...</p>
{:then data}
  <p>✅ Loaded: {data.title}</p>
{:catch error}
  <p>❌ Error: {error.message}</p>
{/await}

<!-- 🔑 key block — force re-render on value change -->
{#key userId}
  <UserProfile id={userId} />
{/key}
```

---

## 🖱️ Events

```svelte
<script>
  function handleClick(event) {
    console.log('🖱️ Clicked!', event)
  }

  function handleInput(event) {
    console.log('⌨️ Value:', event.target.value)
  }

  let text = ''
</script>

<!-- Basic event handling -->
<button on:click={handleClick}>Click Me</button>

<!-- Inline handler -->
<button on:click={() => console.log('🎉 Hi!')}>Hi</button>

<!-- Event modifiers -->
<button on:click|preventDefault={submit}>Submit</button>
<button on:click|stopPropagation={inner}>Inner</button>
<button on:click|once={runOnce}>Once Only</button>
<button on:click|self={handler}>Self Only</button>

<!-- Multiple handlers -->
<button on:click={log} on:click={track}>Track & Log</button>

<!-- Custom events (from child to parent) -->
<!-- Child: dispatch('message', { text: 'Hello' }) -->
<!-- Parent: -->
<ChildComponent on:message={(e) => console.log(e.detail.text)} />

<!-- Forwarding DOM events -->
<button on:click>...</button>  <!-- Forwards click to parent -->
```

---

## 🔗 Bindings

```svelte
<script>
  let name = ''
  let age = 0
  let isChecked = false
  let selectedColor = 'blue'
  let selectedFruits = []
  let textareaValue = ''
  let inputRef: HTMLInputElement
</script>

<!-- Two-way text binding -->
<input bind:value={name} placeholder="👤 Your name" />
<p>Hello, {name}!</p>

<!-- Number binding (auto-converts to number) -->
<input type="number" bind:value={age} />

<!-- Checkbox binding -->
<input type="checkbox" bind:checked={isChecked} />

<!-- Select binding -->
<select bind:value={selectedColor}>
  <option value="red">🔴 Red</option>
  <option value="blue">🔵 Blue</option>
  <option value="green">🟢 Green</option>
</select>

<!-- Multi-select binding -->
<select multiple bind:value={selectedFruits}>
  <option value="apple">🍎 Apple</option>
  <option value="banana">🍌 Banana</option>
</select>

<!-- Textarea binding -->
<textarea bind:value={textareaValue}></textarea>

<!-- Element reference binding -->
<input bind:this={inputRef} />
<button on:click={() => inputRef.focus()}>🎯 Focus Input</button>

<!-- Component binding (bind a child's exported value) -->
<!-- <CustomInput bind:value={myValue} /> -->
```

---

## ♻️ Lifecycle Functions

```svelte
<script>
  import { onMount, onDestroy, beforeUpdate, afterUpdate, tick } from 'svelte'

  let status = 'idle'
  let timer: ReturnType<typeof setInterval>

  // 🏁 Runs after component mounts in the DOM
  onMount(() => {
    console.log('🎉 Component mounted!')
    timer = setInterval(() => console.log('⏰ Tick'), 1000)

    // ♻️ Return a cleanup function (like useEffect cleanup)
    return () => clearInterval(timer)
  })

  // 🧹 Runs before component is destroyed
  onDestroy(() => {
    console.log('🗑️ Destroyed!')
    clearInterval(timer)
  })

  // 🔄 Before DOM updates
  beforeUpdate(() => {
    console.log('🔄 About to update...')
  })

  // ✅ After DOM updates
  afterUpdate(() => {
    console.log('✅ DOM updated!')
  })

  // ⏳ await tick() — wait for DOM to finish updating
  async function updateAndFocus() {
    items = [...items, newItem]
    await tick() // ⏳ Wait for Svelte to update DOM
    lastInput.focus() // ✅ Now the DOM reflects the new state
  }
</script>
```

---

## 🏪 Stores

Svelte stores provide reactive state that can be shared across components.

```typescript
// stores/cart.ts
import { writable, readable, derived, get } from 'svelte/store'

// 🔹 writable — read & write
export const count = writable(0)
export const user = writable<User | null>(null)
export const cartItems = writable<CartItem[]>([])

// Custom store with methods
function createCart() {
  const { subscribe, update, set } = writable<CartItem[]>([])

  return {
    subscribe,
    addItem: (item: CartItem) =>
      update(items => {
        const existing = items.find(i => i.id === item.id)
        if (existing) {
          return items.map(i => i.id === item.id ? { ...i, qty: i.qty + 1 } : i)
        }
        return [...items, { ...item, qty: 1 }]
      }),
    removeItem: (id: number) =>
      update(items => items.filter(i => i.id !== id)),
    clear: () => set([]),
  }
}
export const cart = createCart()

// 🔹 readable — read-only (like a data source)
export const time = readable(new Date(), (set) => {
  const interval = setInterval(() => set(new Date()), 1000)
  return () => clearInterval(interval)
})

// 🔹 derived — computed from other stores
export const totalItems = derived(cart, $cart =>
  $cart.reduce((sum, item) => sum + item.qty, 0)
)
export const totalPrice = derived(cart, $cart =>
  $cart.reduce((sum, item) => sum + item.price * item.qty, 0)
)
```

```svelte
<!-- Using stores in components -->
<script>
  import { cart, totalItems, totalPrice } from '../stores/cart'

  // 🔹 Subscribe with $ prefix — auto-subscribes AND unsubscribes!
  // $cart         → current cart value
  // $totalItems   → current total items
  // $totalPrice   → current total price
</script>

<div class="cart-summary">
  <span>🛒 {$totalItems} items</span>
  <span>💰 ${$totalPrice.toFixed(2)}</span>

  {#each $cart as item (item.id)}
    <div class="cart-item">
      {item.name} × {item.qty}
      <button on:click={() => cart.removeItem(item.id)}>❌</button>
    </div>
  {/each}

  <button on:click={cart.clear}>🗑️ Clear Cart</button>
</div>
```

---

## 🎬 Transitions & Animations

Svelte's built-in animation system is effortless and beautiful.

```svelte
<script>
  import { fade, fly, slide, scale, blur, crossfade } from 'svelte/transition'
  import { flip } from 'svelte/animate'
  import { cubicOut, elasticOut } from 'svelte/easing'

  let show = false
  let items = ['🍎 Apple', '🍌 Banana', '🍇 Grape']
</script>

<!-- Fade transition -->
{#if show}
  <div transition:fade={{ duration: 300 }}>
    👋 Hello!
  </div>
{/if}

<!-- Fly in from bottom -->
{#if show}
  <div in:fly={{ y: 50, duration: 400, easing: cubicOut }}
       out:fade={{ duration: 200 }}>
    🚀 Flying in!
  </div>
{/if}

<!-- Animated list -->
<ul>
  {#each items as item (item)}
    <li
      animate:flip={{ duration: 300 }}
      in:fly={{ x: -50, duration: 300 }}
      out:fade
    >
      {item}
    </li>
  {/each}
</ul>
```

---

## 🎁 Component Slots

```svelte
<!-- Card.svelte -->
<div class="card">
  <div class="card-header">
    <slot name="header">
      🃏 Default Header <!-- Fallback content -->
    </slot>
  </div>

  <div class="card-body">
    <slot /> <!-- Default slot -->
  </div>

  <div class="card-footer">
    <slot name="footer" />
  </div>
</div>

<!-- Usage -->
<Card>
  <svelte:fragment slot="header">
    <h2>🎉 Custom Header</h2>
  </svelte:fragment>

  <p>This is the main content in the default slot.</p>

  <svelte:fragment slot="footer">
    <button>🔗 Footer Action</button>
  </svelte:fragment>
</Card>
```

---

## 🏗️ SvelteKit

SvelteKit is the full-stack framework built on Svelte (like Next.js is to React).

```
src/
├── routes/
│   ├── +page.svelte          → /
│   ├── +layout.svelte        → Persistent layout
│   ├── about/
│   │   └── +page.svelte      → /about
│   ├── blog/
│   │   ├── +page.svelte      → /blog
│   │   ├── +page.server.ts   → Server-side data loading
│   │   └── [slug]/
│   │       ├── +page.svelte  → /blog/my-post
│   │       └── +page.server.ts
│   └── api/
│       └── users/
│           └── +server.ts    → API route
```

```typescript
// routes/blog/[slug]/+page.server.ts
export async function load({ params, fetch }) {
  const post = await fetch(`/api/posts/${params.slug}`).then(r => r.json())
  if (!post) throw error(404, 'Post not found')
  return { post } // Available as `data` in the component
}
```

```svelte
<!-- routes/blog/[slug]/+page.svelte -->
<script>
  export let data  // 🔗 Returned from +page.server.ts load()
  const { post } = data
</script>

<article>
  <h1>{post.title}</h1>
  <p>{post.content}</p>
</article>
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🔄 Reassign arrays | Use `arr = [...arr, newItem]` not `arr.push()` |
| 🏷️ Always use `key` | `{#each items as item (item.id)}` |
| 🏪 Svelte stores | For cross-component state — not prop drilling |
| ✍️ Reactive declarations | Use `$:` for derived values, not methods |
| 🎬 Built-in transitions | Use Svelte's animation system before reaching for libs |
| 📦 SvelteKit | Use for any real application (routing, SSR, etc.) |
| 🧩 Component size | Keep components small and focused |
| 🔒 TypeScript | Use `lang="ts"` in script blocks |
| 🎨 Scoped styles | Default scoped styles are great — use them |
| 📏 Use `tick()` | Await DOM updates when needed |

---

## 📚 Learning Resources

- 🌐 [Official Svelte Tutorial](https://learn.svelte.dev) — Interactive, in-browser
- 🌐 [Svelte REPL](https://svelte.dev/repl) — Experiment online
- 🌐 [SvelteKit Docs](https://kit.svelte.dev) — Full-stack docs
- 📺 YouTube: Fireship, Joy of Code, Brittney Postma

---

> 💡 **Pro Tip:** Svelte's reactivity feels almost magical because it removes the ceremony of `useState`, `useEffect`, etc. Just write variables and reassign them — the compiler handles the rest.

> 🚀 **Next Steps:** Move from plain Svelte to **SvelteKit** immediately. It adds everything you need for real apps: routing, SSR, API routes, form actions, and more.

---
*🧡 Svelte — Write less. Do more. Compile everything.*
