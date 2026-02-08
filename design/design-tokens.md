# Design Tokens — myhres.net

## Color Palette

### Dark Mode (Default)

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg-primary` | `#0a0a0a` | Main background |
| `--bg-secondary` | `#111111` | Cards, elevated surfaces |
| `--bg-tertiary` | `#1a1a1a` | Hover states, subtle backgrounds |
| `--accent` | `#3b82f6` | Links, buttons, highlights |
| `--accent-hover` | `#60a5fa` | Accent hover state |
| `--accent-muted` | `#3b82f6/20` | Accent backgrounds (20% opacity) |
| `--text-primary` | `#fafafa` | Headings, primary text |
| `--text-secondary` | `#a1a1aa` | Body text, descriptions |
| `--text-tertiary` | `#71717a` | Muted text, timestamps |
| `--border` | `#27272a` | Subtle borders, dividers |
| `--border-hover` | `#3f3f46` | Border hover state |

### Semantic Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `--success` | `#22c55e` | Success states |
| `--warning` | `#eab308` | Warnings |
| `--error` | `#ef4444` | Errors |
| `--info` | `#3b82f6` | Informational |

---

## Typography

### Font Family

```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', 'SF Mono', monospace;
```

### Type Scale

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `--text-xs` | 0.75rem (12px) | 1rem | 400 | Captions, labels |
| `--text-sm` | 0.875rem (14px) | 1.25rem | 400 | Secondary text |
| `--text-base` | 1rem (16px) | 1.5rem | 400 | Body text |
| `--text-lg` | 1.125rem (18px) | 1.75rem | 400 | Lead paragraphs |
| `--text-xl` | 1.25rem (20px) | 1.75rem | 500 | Section titles |
| `--text-2xl` | 1.5rem (24px) | 2rem | 600 | Card headings |
| `--text-3xl` | 1.875rem (30px) | 2.25rem | 600 | Page headings |
| `--text-4xl` | 2.25rem (36px) | 2.5rem | 700 | Hero subheading |
| `--text-5xl` | 3rem (48px) | 1.1 | 700 | Hero heading |
| `--text-6xl` | 3.75rem (60px) | 1 | 800 | Display (optional) |

### Font Weights

```css
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
--font-extrabold: 800;
```

---

## Spacing Scale

Base unit: `4px` (0.25rem)

| Token | Value | Pixels |
|-------|-------|--------|
| `--space-0` | 0 | 0px |
| `--space-1` | 0.25rem | 4px |
| `--space-2` | 0.5rem | 8px |
| `--space-3` | 0.75rem | 12px |
| `--space-4` | 1rem | 16px |
| `--space-5` | 1.25rem | 20px |
| `--space-6` | 1.5rem | 24px |
| `--space-8` | 2rem | 32px |
| `--space-10` | 2.5rem | 40px |
| `--space-12` | 3rem | 48px |
| `--space-16` | 4rem | 64px |
| `--space-20` | 5rem | 80px |
| `--space-24` | 6rem | 96px |
| `--space-32` | 8rem | 128px |

### Section Spacing

- **Section padding (mobile):** `--space-16` (64px) top/bottom
- **Section padding (desktop):** `--space-24` (96px) top/bottom
- **Container max-width:** 768px (prose), 1280px (full)
- **Container padding:** `--space-6` (24px) horizontal

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-none` | 0 | Sharp corners |
| `--radius-sm` | 0.25rem (4px) | Buttons, badges |
| `--radius-md` | 0.5rem (8px) | Cards, inputs |
| `--radius-lg` | 0.75rem (12px) | Large cards, modals |
| `--radius-xl` | 1rem (16px) | Feature cards |
| `--radius-2xl` | 1.5rem (24px) | Hero elements |
| `--radius-full` | 9999px | Avatars, pills |

---

## Shadows

Dark mode shadows use subtle light effects and color tinting:

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.5)` | Subtle elevation |
| `--shadow-md` | `0 4px 6px -1px rgba(0,0,0,0.5)` | Cards |
| `--shadow-lg` | `0 10px 15px -3px rgba(0,0,0,0.5)` | Dropdowns, modals |
| `--shadow-glow` | `0 0 20px rgba(59,130,246,0.15)` | Accent glow effect |

---

## Transitions

| Token | Value | Usage |
|-------|-------|-------|
| `--duration-fast` | 150ms | Micro-interactions |
| `--duration-normal` | 200ms | Standard transitions |
| `--duration-slow` | 300ms | Page transitions |
| `--ease-default` | cubic-bezier(0.4, 0, 0.2, 1) | General purpose |
| `--ease-in` | cubic-bezier(0.4, 0, 1, 1) | Enter animations |
| `--ease-out` | cubic-bezier(0, 0, 0.2, 1) | Exit animations |

---

## Z-Index Scale

| Token | Value | Usage |
|-------|-------|-------|
| `--z-base` | 0 | Default |
| `--z-dropdown` | 10 | Dropdowns |
| `--z-sticky` | 20 | Sticky header |
| `--z-overlay` | 30 | Overlays |
| `--z-modal` | 40 | Modals |
| `--z-toast` | 50 | Notifications |
