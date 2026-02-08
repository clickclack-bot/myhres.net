# Component Specifications — myhres.net

## Navigation

### Desktop Nav

```
┌─────────────────────────────────────────────────────────────────┐
│  TY MYHRES                              Work  About  Blog  ···  │
└─────────────────────────────────────────────────────────────────┘
```

**Specs:**
- **Height:** 64px
- **Position:** Sticky, top: 0
- **Background:** `--bg-primary` with `backdrop-blur-md` (semi-transparent)
- **Border:** 1px bottom `--border` (appears on scroll)
- **Logo:** Text, `--text-xl`, `--font-bold`, `--text-primary`
- **Nav links:** `--text-sm`, `--font-medium`, `--text-secondary`
- **Link hover:** `--text-primary`, underline offset animation
- **Active link:** `--accent` color
- **Container:** max-width 1280px, centered, px-6

### Mobile Nav

- **Hamburger icon:** 24px, right-aligned
- **Menu:** Full-screen overlay, `--bg-primary`
- **Menu links:** `--text-2xl`, centered, stacked
- **Animation:** Fade in + slide down, 200ms

---

## Hero Section

### Homepage Hero

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                                                                 │
│     Hi, I'm Ty                                                  │
│     I build things for the web.                                 │
│                                                                 │
│     Brief one-liner about what I do and what I care about.     │
│                                                                 │
│     [ View Work ]  [ Get in Touch ]                            │
│                                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Specs:**
- **Min-height:** 80vh (desktop), 70vh (mobile)
- **Padding:** `--space-24` vertical
- **Greeting:** `--text-lg`, `--text-secondary`, mb-4
- **Heading:** `--text-5xl` (mobile: `--text-4xl`), `--font-bold`, `--text-primary`
- **Subheading:** `--text-xl`, `--text-secondary`, max-width 600px, mt-6
- **CTAs:** mt-8, gap-4
  - Primary: `--accent` bg, white text, px-6 py-3, `--radius-md`
  - Secondary: transparent, `--border` border, `--text-secondary`, same sizing
- **Animation:** Fade up on load, staggered (heading → subhead → CTAs)

---

## Project Cards

### Card Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │                    Project Image                        │   │
│  │                      (16:9)                             │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Project Title                                          →      │
│  Brief description of the project, what it does,               │
│  and what technologies were used.                              │
│                                                                 │
│  [ Tag ]  [ Tag ]  [ Tag ]                                     │
└─────────────────────────────────────────────────────────────────┘
```

**Specs:**
- **Background:** `--bg-secondary`
- **Border:** 1px `--border`, hover: `--border-hover`
- **Border-radius:** `--radius-lg`
- **Padding:** `--space-6`
- **Image:** Aspect ratio 16:9, `--radius-md`, overflow hidden
- **Image hover:** Scale 1.02, transition 300ms
- **Title:** `--text-xl`, `--font-semibold`, `--text-primary`, mt-4
- **Arrow:** Inline, `--text-secondary`, translates right on hover
- **Description:** `--text-base`, `--text-secondary`, mt-2, line-clamp-2
- **Tags:** mt-4, flex wrap, gap-2
  - Tag style: `--bg-tertiary`, `--text-xs`, `--text-tertiary`, px-2 py-1, `--radius-sm`
- **Hover:** Subtle `--shadow-glow`, border brightens

### Grid Layout
- **Desktop:** 2 columns, gap-8
- **Mobile:** 1 column, gap-6

---

## Blog Cards

### Card Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  Feb 8, 2026  •  5 min read                                    │
│                                                                 │
│  Blog Post Title Goes Here                                     │
│  A brief excerpt or description of the blog post that          │
│  gives readers an idea of what to expect...                    │
│                                                                 │
│  [ Category ]                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Specs:**
- **Background:** Transparent (or subtle `--bg-secondary` on hover)
- **Border:** 1px bottom `--border` (optional, for list style)
- **Padding:** `--space-6` vertical
- **Meta:** `--text-sm`, `--text-tertiary`, flex, gap-2 with dot separator
- **Title:** `--text-2xl`, `--font-semibold`, `--text-primary`, mt-2
- **Title hover:** `--accent` color
- **Excerpt:** `--text-base`, `--text-secondary`, mt-2, line-clamp-2
- **Category:** mt-3, `--accent` color, `--text-sm`, `--font-medium`
- **Hover:** Title color change, slight x-translate

### List vs Grid
- **List style:** Full-width, stacked vertically, border separators
- **Grid style:** 2-3 columns on desktop, cards with backgrounds

---

## Footer

### Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│     TY MYHRES                                                  │
│     Building things on the internet.                           │
│                                                                 │
│     ───────────────────────────────────────────────────────    │
│                                                                 │
│     Navigation          Connect          Elsewhere             │
│     Home                hello@myhres.net GitHub                │
│     Work                                  Twitter              │
│     About                                 LinkedIn             │
│     Blog                                                       │
│                                                                 │
│     ───────────────────────────────────────────────────────    │
│                                                                 │
│     © 2026 Ty Myhres. All rights reserved.                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Specs:**
- **Background:** `--bg-primary` or slightly lighter `--bg-secondary`
- **Border:** 1px top `--border`
- **Padding:** `--space-16` top, `--space-8` bottom
- **Logo:** `--text-lg`, `--font-bold`, `--text-primary`
- **Tagline:** `--text-sm`, `--text-secondary`, mt-2
- **Columns:** 3-column grid on desktop, stack on mobile
- **Column headings:** `--text-sm`, `--font-semibold`, `--text-tertiary`, uppercase, tracking-wide
- **Links:** `--text-sm`, `--text-secondary`, hover: `--text-primary`
- **Copyright:** `--text-xs`, `--text-tertiary`, center or left aligned
- **Dividers:** 1px `--border`

---

## Code Blocks

### Inline Code

```html
<code>inline code</code>
```

**Specs:**
- **Background:** `--bg-tertiary`
- **Padding:** px-1.5 py-0.5
- **Border-radius:** `--radius-sm`
- **Font:** `--font-mono`, `--text-sm`
- **Color:** `--accent` (subtle) or `--text-primary`

### Code Block

```
┌─────────────────────────────────────────────────────────────────┐
│  filename.js                                          [ Copy ] │
├─────────────────────────────────────────────────────────────────┤
│  1  │  const greeting = "Hello, World";                        │
│  2  │  console.log(greeting);                                  │
│  3  │                                                          │
│  4  │  function sayHello(name) {                               │
│  5  │    return `Hello, ${name}!`;                             │
│  6  │  }                                                       │
└─────────────────────────────────────────────────────────────────┘
```

**Specs:**
- **Background:** `--bg-secondary`
- **Border:** 1px `--border`
- **Border-radius:** `--radius-lg`
- **Header (optional):** Filename, `--text-xs`, `--text-tertiary`, bg slightly darker
- **Copy button:** Right-aligned, icon only, `--text-tertiary`, hover: `--text-secondary`
- **Line numbers:** `--text-tertiary`, right-aligned, pr-4, border-right `--border`
- **Code:** `--font-mono`, `--text-sm`, `--text-primary`
- **Syntax highlighting:** Use theme-appropriate colors (e.g., One Dark, GitHub Dark)
- **Padding:** `--space-4`
- **Overflow:** horizontal scroll on mobile

### Syntax Colors (Dark Theme)
- **Keywords:** `#c678dd` (purple)
- **Strings:** `#98c379` (green)
- **Numbers:** `#d19a66` (orange)
- **Comments:** `#5c6370` (gray)
- **Functions:** `#61afef` (blue)
- **Variables:** `#e06c75` (red)

---

## Buttons

### Primary Button

**Specs:**
- **Background:** `--accent`
- **Text:** white, `--font-medium`
- **Padding:** px-6 py-3
- **Border-radius:** `--radius-md`
- **Hover:** Lighten bg, subtle shadow
- **Active:** Darken bg
- **Transition:** 150ms all

### Secondary Button

**Specs:**
- **Background:** transparent
- **Border:** 1px `--border`
- **Text:** `--text-secondary`
- **Padding:** px-6 py-3
- **Border-radius:** `--radius-md`
- **Hover:** `--bg-secondary`, `--text-primary`

### Ghost Button

**Specs:**
- **Background:** transparent
- **Text:** `--text-secondary`
- **Hover:** `--text-primary`, underline
- **Padding:** px-2 py-1

---

## Animations

### Fade Up
```css
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```
- **Duration:** 500ms
- **Easing:** `--ease-out`
- **Use:** Hero elements, section reveals

### Hover Lift
```css
.hover-lift:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}
```
- **Duration:** 200ms
- **Use:** Cards, buttons

### Link Underline
```css
.link-underline::after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: -2px;
  left: 0;
  background: var(--accent);
  transition: width 200ms ease;
}
.link-underline:hover::after {
  width: 100%;
}
```
- **Use:** Nav links, text links
