# 🎨 Tailwind CSS — The Complete Guide

> 💅 **A utility-first CSS framework for rapidly building modern UIs**
> Build custom designs without writing custom CSS

---

## 📋 Table of Contents

1. [What is Tailwind CSS?](#what-is-tailwind-css)
2. [Why Tailwind CSS?](#why-tailwind-css)
3. [Installation & Setup](#installation--setup)
4. [Core Concepts](#core-concepts)
5. [Layout & Flexbox](#layout--flexbox)
6. [Grid](#grid)
7. [Spacing](#spacing)
8. [Typography](#typography)
9. [Colors](#colors)
10. [Backgrounds & Borders](#backgrounds--borders)
11. [Effects & Shadows](#effects--shadows)
12. [Responsive Design](#responsive-design)
13. [Dark Mode](#dark-mode)
14. [Hover, Focus & State Variants](#hover-focus--state-variants)
15. [Animations & Transitions](#animations--transitions)
16. [Custom Configuration](#custom-configuration)
17. [Component Patterns](#component-patterns)
18. [With React / Vue / Angular](#with-react--vue--angular)
19. [Best Practices](#best-practices)

---

## 🧠 What is Tailwind CSS?

**Tailwind CSS** is a **utility-first CSS framework** that provides low-level, single-purpose CSS classes — called utilities — that you compose directly in your HTML to build any design.

> 💡 Instead of writing CSS, you apply pre-built utility classes. Instead of `.btn-primary { ... }`, you write `className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg"`.

### 🔬 Utility-First Philosophy
```html
<!-- 🔴 Traditional CSS approach -->
<button class="btn-primary">Submit</button>
<style>
  .btn-primary {
    background: #3b82f6; padding: 8px 16px;
    color: white; border-radius: 8px;
  }
</style>

<!-- 🟢 Tailwind utility-first approach -->
<button class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition-colors">
  Submit
</button>
```

---

## 🤔 Why Tailwind CSS?

| Feature | Benefit |
|---|---|
| ⚡ No context switching | Write styles without leaving HTML/JSX |
| 🎯 No naming anxiety | Never think of class names again |
| 🗑️ Automatic purging | Unused CSS is removed — tiny production files |
| 📱 Responsive built-in | `sm:`, `md:`, `lg:` prefixes for every utility |
| 🌙 Dark mode | `dark:` prefix for dark mode support |
| 🔧 Fully customizable | Extend via `tailwind.config.js` |
| 🏢 Design system | Built-in consistent spacing, colors, typography |
| 🚀 Fast prototyping | Build UIs at incredible speed |

---

## 🚀 Installation & Setup

### 📦 With Vite (React/Vue)
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './index.html',
    './src/**/*.{js,ts,jsx,tsx,vue,svelte}',
  ],
  theme: {
    extend: {}, // Extend default theme here
  },
  plugins: [],
}
```

```css
/* src/index.css */
@tailwind base;       /* 🏗️ Normalize + base styles */
@tailwind components; /* 🧩 Custom component classes */
@tailwind utilities;  /* ⚡ All utility classes */
```

### 📦 With Next.js
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 📦 Tailwind CLI (plain HTML)
```bash
npm install -D tailwindcss
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

### 🔧 Recommended VS Code Extensions
```
✅ Tailwind CSS IntelliSense — Autocomplete, linting, hover preview
✅ Prettier with tailwindcss plugin — Auto-sort class names
```

---

## 🏗️ Core Concepts

Tailwind classes follow a consistent naming convention:

```
{property}-{value}
{property}-{modifier}/{value}

Examples:
  p-4           → padding: 1rem
  text-blue-500 → color: #3b82f6
  bg-gray-100   → background: #f3f4f6
  w-1/2         → width: 50%
  hover:bg-blue-600 → background on hover
  md:flex       → display:flex on medium screens
  dark:text-white   → color on dark mode
```

### 📐 Spacing Scale
```
Tailwind uses a scale where 1 unit = 0.25rem (4px):
  0   →  0px
  1   →  4px
  2   →  8px
  3   →  12px
  4   →  16px    ← Most common
  5   →  20px
  6   →  24px
  8   →  32px
  10  →  40px
  12  →  48px
  16  →  64px
  20  →  80px
  24  →  96px
  32  →  128px
  64  →  256px
```

---

## 📦 Layout & Flexbox

```html
<!-- 🎯 Display -->
<div class="block">...</div>
<div class="inline-block">...</div>
<div class="hidden">...</div>          <!-- display: none -->
<div class="invisible">...</div>       <!-- visibility: hidden -->

<!-- 📐 Position -->
<div class="relative">
  <div class="absolute top-0 right-0">📍 Absolutely positioned</div>
</div>
<div class="fixed bottom-4 right-4">📌 Fixed bottom right</div>
<div class="sticky top-0">📎 Sticky header</div>

<!-- 💪 Flexbox -->
<div class="flex items-center justify-between gap-4">
  <!-- items-center     → align-items: center -->
  <!-- justify-between  → justify-content: space-between -->
  <!-- gap-4            → gap: 1rem -->
  <span>Left</span>
  <span>Right</span>
</div>

<!-- 🔁 Flex direction -->
<div class="flex flex-col gap-2">         <!-- Column -->
  <div>Item 1</div>
  <div>Item 2</div>
</div>
<div class="flex flex-row-reverse">       <!-- Row reversed -->

<!-- 🎯 Flex item control -->
<div class="flex">
  <div class="flex-1">Grows to fill space</div>   <!-- flex: 1 1 0% -->
  <div class="flex-none">Fixed size</div>          <!-- flex: none -->
  <div class="flex-auto">Natural + grow</div>      <!-- flex: 1 1 auto -->
  <div class="shrink-0">Never shrink</div>         <!-- flex-shrink: 0 -->
</div>

<!-- 🏃 Flex justify variations -->
<div class="flex justify-start">...</div>     <!-- left -->
<div class="flex justify-center">...</div>    <!-- center -->
<div class="flex justify-end">...</div>       <!-- right -->
<div class="flex justify-between">...</div>   <!-- space between -->
<div class="flex justify-around">...</div>    <!-- space around -->
<div class="flex justify-evenly">...</div>    <!-- space evenly -->

<!-- ↕️ Align variations -->
<div class="flex items-start">...</div>
<div class="flex items-center">...</div>
<div class="flex items-end">...</div>
<div class="flex items-stretch">...</div>
<div class="flex items-baseline">...</div>
```

---

## ◼️ Grid

```html
<!-- 📐 Basic Grid -->
<div class="grid grid-cols-3 gap-6">
  <div class="col-span-1">1/3</div>
  <div class="col-span-2">2/3</div>
</div>

<!-- 🎯 Responsive Grid -->
<div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
  <!-- 1 col mobile, 2 cols sm, 3 cols md, 4 cols lg -->
</div>

<!-- Auto columns -->
<div class="grid grid-cols-[repeat(auto-fill,minmax(200px,1fr))] gap-4">
  <!-- Automatically creates as many columns as fit -->
</div>

<!-- Grid spanning -->
<div class="grid grid-cols-6 grid-rows-3 gap-4">
  <div class="col-span-4 row-span-2">Main content</div>
  <div class="col-span-2">Sidebar top</div>
  <div class="col-span-2">Sidebar bottom</div>
  <div class="col-span-6">Footer</div>
</div>

<!-- Place items -->
<div class="grid place-items-center h-screen">
  <!-- 🎯 Perfect centering! -->
  <div>Centered Content</div>
</div>
```

---

## 📏 Spacing

```html
<!-- 📦 Padding -->
<div class="p-4">    <!-- all sides: 16px -->
<div class="px-6 py-3"> <!-- horizontal: 24px, vertical: 12px -->
<div class="pt-2 pr-4 pb-2 pl-4"> <!-- top right bottom left -->
<div class="p-[18px]"> <!-- arbitrary value -->

<!-- 📦 Margin -->
<div class="m-4">
<div class="mx-auto">   <!-- horizontal center! -->
<div class="mt-8 mb-4">
<div class="-mt-4">    <!-- negative margin -->
<div class="space-y-4"> <!-- gap between children vertically -->
<div class="space-x-2"> <!-- gap between children horizontally -->

<!-- 📐 Width & Height -->
<div class="w-full">    <!-- 100% -->
<div class="w-1/2">     <!-- 50% -->
<div class="w-64">      <!-- 256px (64 × 4) -->
<div class="w-screen">  <!-- 100vw -->
<div class="w-fit">     <!-- fit-content -->
<div class="min-w-0">   <!-- min-width: 0 -->
<div class="max-w-lg">  <!-- max-width: 32rem -->
<div class="max-w-screen-xl"> <!-- max-width: 1280px -->

<div class="h-full">
<div class="h-screen">  <!-- 100vh -->
<div class="h-32">      <!-- 128px -->
<div class="min-h-screen"> <!-- min-height: 100vh -->

<!-- 📦 Size (width + height together) -->
<div class="size-10">   <!-- w-10 h-10 = 40x40px -->
<div class="size-full"> <!-- w-full h-full -->
```

---

## ✍️ Typography

```html
<!-- 📏 Font Size -->
<p class="text-xs">   12px — Extra small</p>
<p class="text-sm">   14px — Small</p>
<p class="text-base"> 16px — Base (default)</p>
<p class="text-lg">   18px — Large</p>
<p class="text-xl">   20px — Extra Large</p>
<p class="text-2xl">  24px — 2XL</p>
<p class="text-3xl">  30px — 3XL</p>
<p class="text-4xl">  36px — 4XL</p>
<p class="text-5xl">  48px — 5XL</p>
<p class="text-6xl">  60px — 6XL</p>
<p class="text-9xl">  128px — 9XL</p>

<!-- ⚖️ Font Weight -->
<p class="font-thin">       100 — Thin</p>
<p class="font-light">      300 — Light</p>
<p class="font-normal">     400 — Normal</p>
<p class="font-medium">     500 — Medium</p>
<p class="font-semibold">   600 — Semibold</p>
<p class="font-bold">       700 — Bold</p>
<p class="font-extrabold">  800 — Extra Bold</p>

<!-- 🔡 Text Transform & Decoration -->
<p class="uppercase">    UPPERCASE</p>
<p class="lowercase">    lowercase</p>
<p class="capitalize">   Capitalize</p>
<p class="underline">    Underline</p>
<p class="line-through"> Strikethrough</p>
<p class="no-underline"> No underline</p>
<p class="italic">       Italic</p>

<!-- ↔️ Text Alignment -->
<p class="text-left">   Left aligned</p>
<p class="text-center"> Center aligned</p>
<p class="text-right">  Right aligned</p>
<p class="text-justify">Justified</p>

<!-- 📝 Line Height -->
<p class="leading-none">   line-height: 1</p>
<p class="leading-tight">  line-height: 1.25</p>
<p class="leading-normal"> line-height: 1.5</p>
<p class="leading-loose">  line-height: 2</p>

<!-- ✂️ Text Overflow -->
<p class="truncate">Long text that gets truncated...</p>
<p class="line-clamp-3">Text clamped to 3 lines...</p>

<!-- 🔤 Font Family -->
<p class="font-sans">  System sans-serif (default)</p>
<p class="font-serif"> Georgia, serif</p>
<p class="font-mono">  Monospace / code</p>
```

---

## 🎨 Colors

Tailwind includes a full color palette with 11 shades (50–950) for each color.

```html
<!-- 📝 Text Colors -->
<p class="text-gray-900">   Very dark text</p>
<p class="text-gray-600">   Muted text</p>
<p class="text-blue-500">   Blue text</p>
<p class="text-green-600">  Green text</p>
<p class="text-red-500">    Error text</p>
<p class="text-yellow-400"> Warning text</p>
<p class="text-white">      White text</p>
<p class="text-transparent">Transparent</p>

<!-- 🎨 Background Colors -->
<div class="bg-white">
<div class="bg-gray-50">    <!-- Very light gray -->
<div class="bg-gray-100">
<div class="bg-blue-500">
<div class="bg-blue-600 hover:bg-blue-700">  <!-- With hover -->
<div class="bg-gradient-to-r from-blue-500 to-purple-500">

<!-- Available colors: slate, gray, zinc, neutral, stone, red, orange,
     amber, yellow, lime, green, emerald, teal, cyan, sky, blue, indigo,
     violet, purple, fuchsia, pink, rose -->

<!-- Opacity modifiers -->
<div class="bg-blue-500/50">  <!-- 50% opacity background -->
<p class="text-black/70">     <!-- 70% opacity text -->
<div class="bg-black/20">     <!-- 20% overlay -->
```

---

## 🔲 Backgrounds & Borders

```html
<!-- 🔲 Border -->
<div class="border">              <!-- 1px border (default color) -->
<div class="border-2">            <!-- 2px border -->
<div class="border-b">            <!-- Bottom border only -->
<div class="border-t-4">          <!-- 4px top border -->
<div class="border-blue-500">     <!-- Colored border -->
<div class="border-dashed">       <!-- Dashed -->
<div class="border-dotted">       <!-- Dotted -->

<!-- 🟣 Border Radius -->
<div class="rounded">             <!-- 4px -->
<div class="rounded-md">          <!-- 6px -->
<div class="rounded-lg">          <!-- 8px -->
<div class="rounded-xl">          <!-- 12px -->
<div class="rounded-2xl">         <!-- 16px -->
<div class="rounded-3xl">         <!-- 24px -->
<div class="rounded-full">        <!-- 9999px — circle/pill -->
<div class="rounded-t-lg">        <!-- Top corners only -->
<div class="rounded-none">        <!-- Remove rounding -->

<!-- 🌄 Background Gradients -->
<div class="bg-gradient-to-r from-cyan-500 to-blue-500">    <!-- → Right -->
<div class="bg-gradient-to-br from-purple-500 to-pink-500"> <!-- ↘ Bottom-right -->
<div class="bg-gradient-to-t from-black to-transparent">    <!-- ↑ Up -->
<div class="bg-gradient-to-r from-green-400 via-blue-500 to-purple-600"> <!-- 3-stop -->

<!-- 🖼️ Background Image -->
<div class="bg-cover bg-center bg-no-repeat" style="background-image: url('...')">
```

---

## ✨ Effects & Shadows

```html
<!-- 🌑 Box Shadow -->
<div class="shadow-sm">    <!-- 2px subtle -->
<div class="shadow">       <!-- 4px default -->
<div class="shadow-md">    <!-- 6px medium -->
<div class="shadow-lg">    <!-- 10px large -->
<div class="shadow-xl">    <!-- 20px extra large -->
<div class="shadow-2xl">   <!-- 25px extra extra large -->
<div class="shadow-none">  <!-- Remove shadow -->
<div class="shadow-blue-500/50"> <!-- Colored shadow -->

<!-- 💫 Opacity -->
<div class="opacity-0">    <!-- Invisible -->
<div class="opacity-25">   <!-- 25% -->
<div class="opacity-50">   <!-- 50% -->
<div class="opacity-75">   <!-- 75% -->
<div class="opacity-100">  <!-- Fully visible -->

<!-- 🔵 Blur -->
<div class="blur">        <!-- 8px blur -->
<div class="blur-sm">     <!-- 4px blur -->
<div class="blur-lg">     <!-- 16px blur -->
<div class="blur-xl">     <!-- 24px blur -->
<div class="backdrop-blur-sm">  <!-- Backdrop blur! -->

<!-- 🎭 Filter -->
<img class="grayscale">         <!-- Convert to gray -->
<img class="brightness-150">    <!-- Increase brightness -->
<img class="contrast-125">      <!-- Increase contrast -->
<img class="saturate-150">      <!-- Increase saturation -->
<img class="sepia">             <!-- Sepia effect -->
<img class="invert">            <!-- Invert colors -->

<!-- ✂️ Overflow -->
<div class="overflow-hidden">    <!-- Clip content -->
<div class="overflow-auto">      <!-- Scroll when needed -->
<div class="overflow-scroll">    <!-- Always scroll -->
<div class="overflow-x-auto overflow-y-hidden">
```

---

## 📱 Responsive Design

Tailwind uses **mobile-first** breakpoints:

```
sm:   640px+   (small tablets)
md:   768px+   (tablets)
lg:   1024px+  (laptops)
xl:   1280px+  (desktops)
2xl:  1536px+  (large screens)
```

```html
<!-- 📱 Responsive layout example -->
<div class="
  flex flex-col      /* Mobile: stack vertically */
  md:flex-row        /* Tablet+: horizontal */
  gap-4
">
  <aside class="
    w-full            /* Mobile: full width */
    md:w-64           /* Tablet+: fixed sidebar width */
    shrink-0
  ">Sidebar</aside>

  <main class="flex-1">Content</main>
</div>

<!-- 📐 Responsive text -->
<h1 class="text-2xl sm:text-3xl md:text-4xl lg:text-5xl font-bold">
  Responsive Heading
</h1>

<!-- 📸 Responsive images / grid -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
  <!-- Cards -->
</div>

<!-- 👁️ Show/hide at breakpoints -->
<div class="hidden md:block">Only visible on md+</div>
<div class="block md:hidden">Only visible on mobile</div>
```

---

## 🌙 Dark Mode

```javascript
// tailwind.config.js
module.exports = {
  darkMode: 'class', // or 'media' for system preference
  // ...
}
```

```html
<!-- Toggle dark mode by adding/removing 'dark' class on <html> -->

<div class="
  bg-white text-gray-900     /* Light mode */
  dark:bg-gray-900 dark:text-white  /* Dark mode */
">
  <h1 class="text-blue-600 dark:text-blue-400">Hello! 👋</h1>
  <p class="text-gray-600 dark:text-gray-300">
    This text adapts to the theme.
  </p>
</div>

<!-- Toggle button (React example) -->
<button onClick={() => document.documentElement.classList.toggle('dark')}>
  🌙 Toggle Dark Mode
</button>
```

---

## 🎯 Hover, Focus & State Variants

```html
<!-- 🖱️ Hover -->
<button class="bg-blue-500 hover:bg-blue-600 text-white">Hover Me</button>
<a class="text-blue-600 hover:text-blue-800 hover:underline">Link</a>
<div class="hover:shadow-xl hover:scale-105 transition-all">Card</div>

<!-- 🎯 Focus -->
<input class="
  border border-gray-300
  focus:border-blue-500
  focus:ring-2 focus:ring-blue-500/20
  focus:outline-none
  rounded-lg px-4 py-2
" />

<!-- ✅ Active & Disabled -->
<button class="active:scale-95 transition-transform">Click</button>
<button class="disabled:opacity-50 disabled:cursor-not-allowed" disabled>Disabled</button>

<!-- 🏁 First/Last child -->
<ul>
  <li class="first:rounded-t-lg last:rounded-b-lg border-b last:border-b-0 p-3">Item</li>
</ul>

<!-- 🔀 Even/Odd rows -->
<tr class="even:bg-gray-50 odd:bg-white hover:bg-blue-50">...</tr>

<!-- 👆 Group hover — style children when parent is hovered -->
<div class="group flex items-center gap-3 p-4 hover:bg-blue-50 rounded-lg">
  <img class="group-hover:scale-110 transition-transform" />
  <span class="group-hover:text-blue-600 transition-colors">Username</span>
  <svg class="opacity-0 group-hover:opacity-100 transition-opacity">→</svg>
</div>

<!-- 👆 Peer — style sibling when input state changes -->
<input type="checkbox" class="peer" id="agree" />
<label class="peer-checked:text-green-600 peer-checked:font-bold" for="agree">
  I agree ✅
</label>
```

---

## 🎬 Animations & Transitions

```html
<!-- ⚡ Transition -->
<button class="
  bg-blue-500 hover:bg-blue-700 text-white
  transition-colors duration-200 ease-in-out
">Smooth Color</button>

<div class="
  hover:scale-105 hover:shadow-xl
  transition-all duration-300 ease-out
">Scale + Shadow</div>

<!-- 🏃 Built-in animations -->
<div class="animate-spin">🔄</div>       <!-- Spin forever -->
<div class="animate-ping">🔴</div>       <!-- Ping effect (notification badge) -->
<div class="animate-bounce">⬇️</div>     <!-- Bounce up/down -->
<div class="animate-pulse">⬛</div>      <!-- Fade in/out (loading skeleton) -->

<!-- 💀 Loading Skeleton -->
<div class="animate-pulse space-y-3">
  <div class="h-4 bg-gray-200 rounded w-3/4"></div>
  <div class="h-4 bg-gray-200 rounded w-1/2"></div>
  <div class="h-4 bg-gray-200 rounded w-5/6"></div>
</div>

<!-- 🎯 Transition specific properties -->
<div class="transition-transform duration-500 hover:translate-x-4">Slide right →</div>
<div class="transition-opacity duration-300 hover:opacity-50">Fade hover</div>
```

---

## ⚙️ Custom Configuration

```javascript
// tailwind.config.js
const { fontFamily } = require('tailwindcss/defaultTheme');

module.exports = {
  content: ['./src/**/*.{tsx,jsx,ts,js,vue,svelte}'],
  theme: {
    extend: {
      // 🎨 Custom colors
      colors: {
        brand: {
          50:  '#eff6ff',
          500: '#3b82f6',
          600: '#2563eb',
          900: '#1e3a8a',
        },
        success: '#22c55e',
        warning: '#f59e0b',
        danger:  '#ef4444',
      },
      // 📏 Custom spacing
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
        '128': '32rem',
      },
      // 🔤 Custom fonts
      fontFamily: {
        sans: ['Inter', ...fontFamily.sans],
        display: ['Poppins', 'sans-serif'],
        mono: ['Fira Code', ...fontFamily.mono],
      },
      // 🖥️ Custom screens
      screens: {
        'xs': '480px',
        '3xl': '1920px',
      },
      // 🎬 Custom animations
      animation: {
        'slide-in': 'slide-in 0.3s ease-out',
        'fade-in':  'fade-in 0.2s ease',
      },
      keyframes: {
        'slide-in': {
          '0%':   { transform: 'translateX(-100%)' },
          '100%': { transform: 'translateX(0)' },
        },
        'fade-in': {
          '0%':   { opacity: '0' },
          '100%': { opacity: '1' },
        },
      },
    },
  },
  plugins: [
    require('@tailwindcss/typography'),  // Prose styles
    require('@tailwindcss/forms'),        // Form reset
    require('@tailwindcss/aspect-ratio'),
    require('@tailwindcss/line-clamp'),
  ],
}
```

### 📝 Custom Component Classes
```css
/* src/index.css */
@layer components {
  /* 🔘 Reusable button */
  .btn {
    @apply px-4 py-2 rounded-lg font-medium transition-all duration-200;
  }
  .btn-primary {
    @apply btn bg-blue-600 text-white hover:bg-blue-700 active:scale-95;
  }
  .btn-secondary {
    @apply btn bg-gray-100 text-gray-700 hover:bg-gray-200;
  }

  /* 🃏 Card */
  .card {
    @apply bg-white dark:bg-gray-800 rounded-xl shadow-md p-6;
  }

  /* 🏷️ Badge */
  .badge {
    @apply inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium;
  }
}
```

---

## 🧩 Component Patterns

```html
<!-- 🃏 Card Component -->
<div class="bg-white dark:bg-gray-800 rounded-xl shadow-md overflow-hidden hover:shadow-xl transition-shadow">
  <img class="w-full h-48 object-cover" src="..." alt="..." />
  <div class="p-6">
    <h3 class="text-lg font-semibold text-gray-900 dark:text-white">Card Title</h3>
    <p class="mt-2 text-gray-600 dark:text-gray-300 text-sm line-clamp-2">Description</p>
    <div class="mt-4 flex items-center justify-between">
      <span class="text-blue-600 font-medium">$29.99</span>
      <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg text-sm transition-colors">
        Buy Now 🛒
      </button>
    </div>
  </div>
</div>

<!-- 🏷️ Badge -->
<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-300">
  ✅ Active
</span>

<!-- 🔔 Notification with badge -->
<button class="relative p-2">
  🔔
  <span class="absolute -top-1 -right-1 size-5 flex items-center justify-center bg-red-500 text-white text-xs font-bold rounded-full">
    3
  </span>
</button>

<!-- 📊 Progress Bar -->
<div class="w-full bg-gray-200 rounded-full h-2.5 dark:bg-gray-700">
  <div class="bg-blue-600 h-2.5 rounded-full transition-all duration-500" style="width: 65%"></div>
</div>

<!-- ⌚ Avatar -->
<div class="flex -space-x-2">
  <img class="size-10 rounded-full border-2 border-white" src="..." />
  <img class="size-10 rounded-full border-2 border-white" src="..." />
  <div class="size-10 rounded-full border-2 border-white bg-gray-200 flex items-center justify-center text-xs text-gray-600 font-medium">
    +3
  </div>
</div>
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🧩 Extract components | Use `@layer components` or React/Vue components for repeated patterns |
| 📏 Consistent scale | Stick to Tailwind's spacing scale — don't use arbitrary values often |
| 📱 Mobile-first | Write mobile styles first, add `md:` / `lg:` for larger screens |
| 🌙 Dark mode from day 1 | Add `dark:` variants while building, not as an afterthought |
| 🧪 Prettier plugin | Use `prettier-plugin-tailwindcss` to auto-sort classes |
| 🎨 Extend, don't override | Use `theme.extend` in config — don't remove defaults |
| 📦 Purge unused styles | Ensure `content` paths in config cover all template files |
| 🏷️ Semantic classes | Use `@apply` for truly reusable patterns, not convenience |
| 🔧 Use VSCode plugin | Tailwind CSS IntelliSense is essential for productivity |
| 📖 Read the docs | Tailwind's docs have a search — it's faster than memorizing |

---

## 📚 Learning Resources

- 🌐 [Official Tailwind Docs](https://tailwindcss.com/docs) — Excellent, searchable docs
- 🎓 [Tailwind UI](https://tailwindui.com) — Premium component library
- 🌐 [Headless UI](https://headlessui.com) — Accessible UI components for Tailwind
- 🌐 [shadcn/ui](https://ui.shadcn.com) — Free Tailwind components for React
- 📺 YouTube: Fireship, Kevin Powell, Traversy Media

---

> 💡 **Pro Tip:** Install the VS Code Tailwind IntelliSense extension immediately. It auto-completes every class name and shows you the actual CSS — this eliminates memorization.

> 🚀 **Next Steps:** Explore **shadcn/ui** or **Headless UI** for accessible, unstyled components that work perfectly with Tailwind CSS.

---
*🎨 Tailwind CSS — Design in the browser. Think in utilities.*
