# Implementation Notes - myhres.net

Specific technical recommendations for Hugo/Blowfish/Tailwind accessibility and performance.

---

## 🎨 Tailwind CSS Recommendations

### Purge Configuration (Critical for Performance)
```js
// tailwind.config.js
module.exports = {
  content: [
    './layouts/**/*.html',
    './content/**/*.md',
    './themes/blowfish/layouts/**/*.html',
  ],
  // Blowfish handles most of this, verify it's working
}
```

### Accessible Color Utilities
```css
/* Ensure Blowfish's dark mode colors meet contrast */
/* Override if needed in assets/css/custom.css */

/* Safe text colors for dark mode (neutral-800 bg) */
.text-safe-primary { color: #f5f5f5; } /* 13.5:1 ✓ */
.text-safe-secondary { color: #d4d4d4; } /* 9.5:1 ✓ */
.text-safe-muted { color: #a3a3a3; } /* 5.4:1 ✓ barely */

/* Dangerous: neutral-500 on neutral-800 = 3.9:1 ✗ FAILS */
```

### Focus Utilities
```css
/* assets/css/custom.css */

/* Visible focus for all interactive elements */
.focus-ring {
  @apply focus-visible:outline-2 
         focus-visible:outline-offset-2 
         focus-visible:outline-primary-500;
}

/* Remove default, add custom */
*:focus {
  outline: none;
}

*:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}

/* High contrast focus for dark mode */
.dark *:focus-visible {
  outline-color: #60a5fa; /* blue-400, visible on dark */
}
```

### Touch Target Sizing
```css
/* Minimum touch targets */
.touch-target {
  @apply min-h-[44px] min-w-[44px];
}

/* Apply to nav links, buttons */
nav a, button {
  @apply min-h-[44px] px-4 py-2 inline-flex items-center;
}
```

---

## 📄 HTML Semantic Structure

### Required Page Landmarks
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page Title - myhres.net</title>
</head>
<body>
  <!-- Skip Link (FIRST focusable element) -->
  <a href="#main-content" class="skip-link">
    Skip to main content
  </a>

  <header role="banner">
    <nav aria-label="Main navigation">
      <!-- Primary navigation -->
    </nav>
  </header>

  <main id="main-content" role="main">
    <article>
      <h1>Page Title</h1>
      <!-- Content -->
    </article>
  </main>

  <aside aria-label="Sidebar">
    <!-- Secondary content -->
  </aside>

  <footer role="contentinfo">
    <nav aria-label="Footer navigation">
      <!-- Footer links -->
    </nav>
  </footer>
</body>
</html>
```

### Heading Hierarchy
```html
<!-- CORRECT -->
<h1>Site/Page Title</h1>
  <h2>Major Section</h2>
    <h3>Subsection</h3>
    <h3>Subsection</h3>
  <h2>Another Section</h2>

<!-- WRONG - skips h2 -->
<h1>Title</h1>
  <h3>Subsection</h3>  <!-- ✗ -->
```

### Blog Post Template
```html
<!-- layouts/_default/single.html -->
<article>
  <header>
    <h1>{{ .Title }}</h1>
    <p class="text-safe-secondary">
      <time datetime="{{ .Date.Format "2006-01-02" }}">
        {{ .Date.Format "January 2, 2006" }}
      </time>
      <span aria-hidden="true">·</span>
      <span>{{ .ReadingTime }} min read</span>
    </p>
  </header>
  
  <div class="prose">
    {{ .Content }}
  </div>
  
  <footer>
    <!-- Tags, share buttons, etc. -->
  </footer>
</article>
```

---

## 🏷️ ARIA Labels Needed

### Navigation
```html
<!-- Multiple nav elements need labels -->
<nav aria-label="Main">...</nav>
<nav aria-label="Table of contents">...</nav>
<nav aria-label="Footer">...</nav>
<nav aria-label="Pagination">...</nav>
```

### Icon Buttons
```html
<!-- Icon-only buttons MUST have accessible names -->

<!-- Option 1: aria-label -->
<button aria-label="Open menu">
  <svg aria-hidden="true">...</svg>
</button>

<!-- Option 2: Visually hidden text -->
<button>
  <svg aria-hidden="true">...</svg>
  <span class="sr-only">Open menu</span>
</button>

<!-- Option 3: title (less reliable) -->
<button title="Open menu">
  <svg aria-hidden="true">...</svg>
</button>
```

### External Links
```html
<a href="https://external.com" 
   target="_blank" 
   rel="noopener noreferrer">
  External Site
  <span class="sr-only">(opens in new tab)</span>
  <svg aria-hidden="true" class="inline w-4 h-4">
    <!-- external link icon -->
  </svg>
</a>
```

### Search
```html
<form role="search" aria-label="Site search">
  <label for="search-input" class="sr-only">Search</label>
  <input 
    id="search-input" 
    type="search" 
    placeholder="Search..."
    aria-describedby="search-hint">
  <span id="search-hint" class="sr-only">
    Press Enter to search
  </span>
</form>
```

### Theme Toggle
```html
<button 
  aria-label="Toggle dark mode"
  aria-pressed="true">
  <svg aria-hidden="true">...</svg>
</button>
```

---

## 🔗 Skip Links

```html
<!-- In <head> or layouts/partials/head.html -->
<style>
  .skip-link {
    position: absolute;
    top: -40px;
    left: 0;
    padding: 8px 16px;
    background: var(--color-primary-500);
    color: white;
    z-index: 100;
    transition: top 0.2s;
  }
  
  .skip-link:focus {
    top: 0;
  }
</style>

<!-- First element in <body> -->
<a href="#main-content" class="skip-link">
  Skip to main content
</a>

<!-- Target must exist -->
<main id="main-content" tabindex="-1">
  ...
</main>
```

### Multiple Skip Links (if needed)
```html
<div class="skip-links">
  <a href="#main-content">Skip to content</a>
  <a href="#main-nav">Skip to navigation</a>
  <a href="#search">Skip to search</a>
</div>
```

---

## 🎬 Reduced Motion

### Global Implementation
```css
/* assets/css/custom.css */

/* Respect user preference */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Safe default transitions */
@media (prefers-reduced-motion: no-preference) {
  a, button {
    transition: color 0.15s ease, background-color 0.15s ease;
  }
}
```

### JavaScript Check
```javascript
// For any JS animations
const prefersReducedMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;

if (!prefersReducedMotion) {
  // Run animations
}
```

### Blowfish-Specific
Check these Blowfish features for motion:
- [ ] Page transition animations
- [ ] Scroll-triggered animations
- [ ] Menu open/close animations
- [ ] Image lazy-load fade-in

---

## 📝 Content Authoring Guidelines

### Markdown Accessibility
```markdown
<!-- Images: Always include alt text -->
![Descriptive alt text here](image.jpg)

<!-- Links: Descriptive text, not URLs -->
[Read the documentation](https://docs.example.com)
<!-- NOT: https://docs.example.com -->

<!-- Headings: Don't skip levels -->
## Main Section
### Subsection
<!-- NOT: ## then #### -->

<!-- Tables: Include headers -->
| Header 1 | Header 2 |
|----------|----------|
| Data     | Data     |

<!-- Code: Specify language -->
```python
print("Hello")
```
```

### Front Matter Best Practices
```yaml
---
title: "Descriptive Page Title"  # Used in <title> and h1
description: "Concise summary for SEO and social sharing"
date: 2024-01-15
# For featured images
images:
  - /images/post-hero.jpg
---
```

---

## ⚡ Performance Implementation

### Critical CSS (if not using Blowfish default)
```html
<!-- Inline critical CSS -->
<style>
  /* Minimal above-fold styles */
</style>

<!-- Defer non-critical CSS -->
<link rel="preload" href="/css/main.css" as="style" 
      onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/css/main.css"></noscript>
```

### Hugo Image Processing
```html
<!-- layouts/shortcodes/img.html -->
{{ $src := .Get "src" }}
{{ $alt := .Get "alt" }}
{{ $img := resources.Get $src }}

{{ $webp := $img.Resize "800x webp q80" }}
{{ $avif := $img.Resize "800x avif q75" }}

<picture>
  <source srcset="{{ $avif.RelPermalink }}" type="image/avif">
  <source srcset="{{ $webp.RelPermalink }}" type="image/webp">
  <img 
    src="{{ $webp.RelPermalink }}" 
    alt="{{ $alt }}"
    width="{{ $img.Width }}"
    height="{{ $img.Height }}"
    loading="lazy"
    decoding="async">
</picture>
```

### Preconnect Critical Origins
```html
<!-- layouts/partials/head.html -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<!-- Add any other critical third-party origins -->
```
