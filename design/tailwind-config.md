# Tailwind CSS Configuration — myhres.net

Recommendations for customizing the Blowfish Hugo theme's Tailwind config.

## Overview

Blowfish uses Tailwind CSS with a default configuration. These customizations extend/override defaults to match the myhres.net design system.

---

## tailwind.config.js

```javascript
const defaultTheme = require('tailwindcss/defaultTheme')

module.exports = {
  darkMode: 'class',
  content: [
    './layouts/**/*.html',
    './content/**/*.md',
    './assets/**/*.js',
  ],
  theme: {
    extend: {
      // ========================================
      // COLORS
      // ========================================
      colors: {
        // Primary palette
        neutral: {
          950: '#0a0a0a', // --bg-primary
          900: '#111111', // --bg-secondary  
          850: '#1a1a1a', // --bg-tertiary
          800: '#27272a', // --border
          700: '#3f3f46', // --border-hover
          500: '#71717a', // --text-tertiary
          400: '#a1a1aa', // --text-secondary
          50:  '#fafafa', // --text-primary
        },
        // Accent color
        primary: {
          DEFAULT: '#3b82f6',
          50:  '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa', // hover
          500: '#3b82f6', // default
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
          950: '#172554',
        },
      },

      // ========================================
      // TYPOGRAPHY
      // ========================================
      fontFamily: {
        sans: ['Inter', ...defaultTheme.fontFamily.sans],
        mono: ['JetBrains Mono', 'Fira Code', ...defaultTheme.fontFamily.mono],
      },
      fontSize: {
        // Custom scale if needed
        '5xl': ['3rem', { lineHeight: '1.1' }],
        '6xl': ['3.75rem', { lineHeight: '1' }],
      },

      // ========================================
      // SPACING
      // ========================================
      spacing: {
        '18': '4.5rem',
        '22': '5.5rem',
        '26': '6.5rem',
        '30': '7.5rem',
      },

      // ========================================
      // BORDER RADIUS
      // ========================================
      borderRadius: {
        '4xl': '2rem',
      },

      // ========================================
      // BOX SHADOW
      // ========================================
      boxShadow: {
        'glow': '0 0 20px rgba(59, 130, 246, 0.15)',
        'glow-lg': '0 0 40px rgba(59, 130, 246, 0.2)',
      },

      // ========================================
      // ANIMATION
      // ========================================
      animation: {
        'fade-up': 'fadeUp 0.5s ease-out',
        'fade-in': 'fadeIn 0.3s ease-out',
      },
      keyframes: {
        fadeUp: {
          '0%': { opacity: '0', transform: 'translateY(20px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
      },

      // ========================================
      // TYPOGRAPHY PLUGIN
      // ========================================
      typography: ({ theme }) => ({
        DEFAULT: {
          css: {
            '--tw-prose-body': theme('colors.neutral.400'),
            '--tw-prose-headings': theme('colors.neutral.50'),
            '--tw-prose-lead': theme('colors.neutral.400'),
            '--tw-prose-links': theme('colors.primary.500'),
            '--tw-prose-bold': theme('colors.neutral.50'),
            '--tw-prose-counters': theme('colors.neutral.500'),
            '--tw-prose-bullets': theme('colors.neutral.500'),
            '--tw-prose-hr': theme('colors.neutral.800'),
            '--tw-prose-quotes': theme('colors.neutral.400'),
            '--tw-prose-quote-borders': theme('colors.primary.500'),
            '--tw-prose-captions': theme('colors.neutral.500'),
            '--tw-prose-code': theme('colors.primary.400'),
            '--tw-prose-pre-code': theme('colors.neutral.50'),
            '--tw-prose-pre-bg': theme('colors.neutral.900'),
            '--tw-prose-th-borders': theme('colors.neutral.800'),
            '--tw-prose-td-borders': theme('colors.neutral.800'),
            
            // Custom prose styles
            'h2': {
              marginTop: '3rem',
              marginBottom: '1rem',
            },
            'h3': {
              marginTop: '2rem',
              marginBottom: '0.75rem',
            },
            'a': {
              textDecoration: 'underline',
              textUnderlineOffset: '3px',
              '&:hover': {
                color: theme('colors.primary.400'),
              },
            },
            'code': {
              backgroundColor: theme('colors.neutral.850'),
              padding: '0.25rem 0.375rem',
              borderRadius: '0.25rem',
              fontWeight: '400',
            },
            'code::before': {
              content: '""',
            },
            'code::after': {
              content: '""',
            },
            'blockquote': {
              borderLeftWidth: '3px',
              borderLeftColor: theme('colors.primary.500'),
              fontStyle: 'italic',
            },
          },
        },
      }),
    },
  },
  plugins: [
    require('@tailwindcss/typography'),
  ],
}
```

---

## Blowfish Theme Overrides

### params.toml

```toml
# Color scheme
colorScheme = "custom"
defaultAppearance = "dark"
autoSwitchAppearance = false

# Typography
[typography]
  bodyFont = "Inter"
  headingFont = "Inter"
  codeFont = "JetBrains Mono"
```

### Custom CSS (assets/css/custom.css)

```css
/* ========================================
   BASE OVERRIDES
   ======================================== */

:root {
  --color-neutral-50: 250 250 250;   /* #fafafa */
  --color-neutral-100: 245 245 245;
  --color-neutral-200: 229 229 229;
  --color-neutral-300: 212 212 212;
  --color-neutral-400: 163 163 163;  /* #a3a3a3 */
  --color-neutral-500: 115 115 115;  /* #737373 */
  --color-neutral-600: 82 82 82;
  --color-neutral-700: 64 64 64;     /* #404040 */
  --color-neutral-800: 38 38 38;     /* #262626 */
  --color-neutral-900: 23 23 23;     /* #171717 */
  --color-neutral-950: 10 10 10;     /* #0a0a0a */
  
  --color-primary-50: 239 246 255;
  --color-primary-100: 219 234 254;
  --color-primary-200: 191 219 254;
  --color-primary-300: 147 197 253;
  --color-primary-400: 96 165 250;   /* #60a5fa */
  --color-primary-500: 59 130 246;   /* #3b82f6 */
  --color-primary-600: 37 99 235;
  --color-primary-700: 29 78 216;
  --color-primary-800: 30 64 175;
  --color-primary-900: 30 58 138;
}

.dark {
  --color-neutral: var(--color-neutral-950);
}

/* ========================================
   TYPOGRAPHY
   ======================================== */

body {
  font-feature-settings: 'cv01', 'cv02', 'cv03', 'cv04';
  /* Inter stylistic alternates for cleaner text */
}

/* ========================================
   NAVIGATION
   ======================================== */

header {
  @apply backdrop-blur-md bg-neutral-950/80;
}

.nav-link {
  @apply text-sm font-medium text-neutral-400 
         hover:text-neutral-50 transition-colors duration-200;
}

.nav-link::after {
  content: '';
  @apply absolute bottom-0 left-0 w-0 h-0.5 bg-primary-500 
         transition-all duration-200;
}

.nav-link:hover::after {
  @apply w-full;
}

/* ========================================
   HERO
   ======================================== */

.hero {
  @apply min-h-[80vh] flex flex-col justify-center;
}

.hero-title {
  @apply text-5xl md:text-6xl font-bold text-neutral-50 
         animate-fade-up;
}

.hero-subtitle {
  @apply text-xl text-neutral-400 mt-6 max-w-xl
         animate-fade-up;
  animation-delay: 100ms;
}

/* ========================================
   CARDS
   ======================================== */

.project-card {
  @apply bg-neutral-900 border border-neutral-800 rounded-lg p-6
         hover:border-neutral-700 hover:shadow-glow
         transition-all duration-200;
}

.project-card:hover .project-image {
  @apply scale-[1.02];
}

.project-image {
  @apply rounded-md overflow-hidden transition-transform duration-300;
}

.blog-card {
  @apply py-6 border-b border-neutral-800 last:border-0;
}

.blog-card-title {
  @apply text-2xl font-semibold text-neutral-50
         hover:text-primary-500 transition-colors;
}

/* ========================================
   BUTTONS
   ======================================== */

.btn-primary {
  @apply bg-primary-500 text-white px-6 py-3 rounded-md font-medium
         hover:bg-primary-400 transition-colors duration-150;
}

.btn-secondary {
  @apply bg-transparent border border-neutral-700 text-neutral-400
         px-6 py-3 rounded-md font-medium
         hover:bg-neutral-900 hover:text-neutral-50 hover:border-neutral-600
         transition-all duration-150;
}

.btn-ghost {
  @apply text-neutral-400 hover:text-neutral-50 
         transition-colors duration-150;
}

/* ========================================
   CODE BLOCKS
   ======================================== */

pre {
  @apply bg-neutral-900 border border-neutral-800 rounded-lg;
}

pre code {
  @apply text-sm leading-relaxed;
}

code:not(pre code) {
  @apply bg-neutral-850 text-primary-400 px-1.5 py-0.5 rounded text-sm;
}

/* ========================================
   FOOTER
   ======================================== */

footer {
  @apply border-t border-neutral-800 bg-neutral-950;
}

.footer-heading {
  @apply text-xs font-semibold text-neutral-500 uppercase tracking-wider mb-4;
}

.footer-link {
  @apply text-sm text-neutral-400 hover:text-neutral-50 transition-colors;
}

/* ========================================
   UTILITIES
   ======================================== */

.text-gradient {
  @apply bg-gradient-to-r from-primary-400 to-primary-600 
         bg-clip-text text-transparent;
}

.hover-lift {
  @apply transition-transform duration-200 hover:-translate-y-0.5;
}

.section-padding {
  @apply py-16 md:py-24;
}

.container-prose {
  @apply max-w-3xl mx-auto px-6;
}

.container-wide {
  @apply max-w-6xl mx-auto px-6;
}
```

---

## Font Loading

### layouts/partials/head.html (or extend existing)

```html
<!-- Google Fonts: Inter -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<!-- JetBrains Mono for code -->
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

**Alternative: Self-hosted fonts (better performance)**

Download Inter and JetBrains Mono, place in `static/fonts/`, and use:

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/Inter-Variable.woff2') format('woff2');
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}
```

---

## Summary

| Setting | Value |
|---------|-------|
| Dark mode | `class` strategy, default dark |
| Primary color | `#3b82f6` (blue-500) |
| Background | `#0a0a0a` (near black) |
| Body font | Inter |
| Code font | JetBrains Mono |
| Border radius | `0.5rem` default cards |
| Animations | Subtle fade-up, hover lifts |

These configurations work with Blowfish's existing structure while giving myhres.net a distinct, polished look.
