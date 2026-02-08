# Performance Budget - myhres.net

Target: Lighthouse 95+ across all categories for Hugo/Blowfish static site.

---

## 🎯 Lighthouse Score Targets

| Category | Target | Minimum |
|----------|--------|---------|
| Performance | 98+ | 95 |
| Accessibility | 100 | 95 |
| Best Practices | 100 | 95 |
| SEO | 100 | 95 |

---

## 📊 Core Web Vitals Targets

| Metric | Target | Maximum | Notes |
|--------|--------|---------|-------|
| **LCP** (Largest Contentful Paint) | < 1.5s | < 2.5s | Hero image/heading |
| **INP** (Interaction to Next Paint) | < 100ms | < 200ms | First click response |
| **CLS** (Cumulative Layout Shift) | < 0.05 | < 0.1 | Zero visible shifts |

### Secondary Metrics
| Metric | Target | Maximum |
|--------|--------|---------|
| FCP (First Contentful Paint) | < 1.0s | < 1.8s |
| TTFB (Time to First Byte) | < 200ms | < 600ms |
| Speed Index | < 2.0s | < 3.4s |
| Total Blocking Time | < 50ms | < 200ms |

---

## 📦 Asset Size Budgets

### Per-Page Budget
| Resource Type | Target | Maximum | Notes |
|---------------|--------|---------|-------|
| **HTML** | < 30 KB | 50 KB | Gzipped |
| **CSS (total)** | < 15 KB | 25 KB | Gzipped, purged Tailwind |
| **JS (total)** | < 20 KB | 40 KB | Gzipped |
| **Fonts** | < 50 KB | 80 KB | WOFF2 only |
| **Hero image** | < 100 KB | 150 KB | WebP/AVIF |
| **Total page weight** | < 300 KB | 500 KB | Initial load |

### Individual Asset Limits
| Asset | Maximum Size |
|-------|--------------|
| Single image (content) | 150 KB |
| Icon/logo SVG | 5 KB |
| Individual JS bundle | 30 KB gzipped |
| Web font file | 30 KB per weight |

---

## 🖼️ Image Optimization Specs

### Format Priority
1. **AVIF** - Primary (best compression)
2. **WebP** - Fallback (broad support)
3. **JPEG** - Legacy fallback only

### Hugo Image Processing
```toml
# config/_default/imaging.toml
[imaging]
  quality = 80
  resampleFilter = "Lanczos"

[imaging.exif]
  disableDate = true
  disableLatLong = true
```

### Responsive Images
```html
<!-- Hugo shortcode pattern -->
{{ $img := resources.Get .src }}
{{ $small := $img.Resize "480x webp" }}
{{ $medium := $img.Resize "800x webp" }}
{{ $large := $img.Resize "1200x webp" }}

<img 
  srcset="{{ $small.RelPermalink }} 480w,
          {{ $medium.RelPermalink }} 800w,
          {{ $large.RelPermalink }} 1200w"
  sizes="(max-width: 640px) 100vw, 
         (max-width: 1024px) 80vw, 
         800px"
  src="{{ $medium.RelPermalink }}"
  loading="lazy"
  decoding="async"
  alt="...">
```

### Image Requirements
- [ ] All images use `loading="lazy"` (except above-fold)
- [ ] All images have explicit `width` and `height`
- [ ] Hero/LCP images use `fetchpriority="high"`
- [ ] No images larger than 1920px wide
- [ ] Thumbnails capped at 400px

---

## 🔤 Font Loading Strategy

### Recommended Approach: System Font Stack + Single Accent
```css
/* Primary text - system fonts (zero load) */
font-family: system-ui, -apple-system, BlinkMacSystemFont, 
             'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;

/* Code blocks */
font-family: ui-monospace, 'Cascadia Code', 'Fira Code', 
             Consolas, monospace;
```

### If Custom Font Required
```html
<!-- Preload critical font weight only -->
<link rel="preload" 
      href="/fonts/inter-var-latin.woff2" 
      as="font" 
      type="font/woff2" 
      crossorigin>
```

### Font-Display Strategy
```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var-latin.woff2') format('woff2');
  font-display: swap; /* or optional for non-critical */
  font-weight: 100 900;
  unicode-range: U+0000-00FF; /* Latin subset */
}
```

### Font Checklist
- [ ] Maximum 2 font families
- [ ] Maximum 2-3 weights per family
- [ ] WOFF2 format only
- [ ] Subset to Latin characters
- [ ] `font-display: swap` or `optional`
- [ ] Preload only above-fold fonts

---

## 🚀 Caching Strategy

### Static Assets (Hashed filenames)
```
Cache-Control: public, max-age=31536000, immutable
```

### HTML Pages
```
Cache-Control: public, max-age=3600, stale-while-revalidate=86400
```

### Recommended Headers
```toml
# netlify.toml or hosting config
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/*.html"
  [headers.values]
    Cache-Control = "public, max-age=0, must-revalidate"
```

---

## 📈 Budget Monitoring

### CI/CD Integration
```yaml
# GitHub Actions performance check
- name: Lighthouse CI
  uses: treosh/lighthouse-ci-action@v10
  with:
    budgetPath: ./lighthouse-budget.json
    uploadArtifacts: true
```

### lighthouse-budget.json
```json
[{
  "path": "/*",
  "resourceSizes": [
    { "resourceType": "document", "budget": 50 },
    { "resourceType": "stylesheet", "budget": 25 },
    { "resourceType": "script", "budget": 40 },
    { "resourceType": "image", "budget": 200 },
    { "resourceType": "font", "budget": 80 }
  ],
  "resourceCounts": [
    { "resourceType": "third-party", "budget": 3 }
  ]
}]
```

---

## ⚠️ Performance Anti-Patterns to Avoid

- [ ] No render-blocking CSS/JS in `<head>`
- [ ] No unused CSS (Tailwind must be purged)
- [ ] No unoptimized images
- [ ] No layout shifts from late-loading content
- [ ] No synchronous third-party scripts
- [ ] No excessive DOM depth (< 1500 nodes)
- [ ] No long tasks (> 50ms)
