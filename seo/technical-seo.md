# Technical SEO - myhres.net

Implementation specifications for search engine optimization.

---

## Meta Tags Template

### Title Tag Patterns

```
[Page Topic] | Tyson Myhres
[Page Topic] — AI Consultant & Founder | Tyson Myhres
```

**Examples:**
- Homepage: `Tyson Myhres — AI Consultant & Engineering Leader`
- About: `About Tyson Myhres | AI Consultant & Founder of Farrington Road`
- Blog Post: `Why Your AI Pilot Failed (And How to Fix It) | Tyson Myhres`
- Services: `AI Consulting Services | Tyson Myhres`

**Rules:**
- 50-60 characters max (Google truncates at ~60)
- Primary keyword near the front
- Brand name at end for consistency
- No keyword stuffing

### Meta Description Patterns

```
[Value prop/summary]. [CTA or qualifier]. [Credential/trust signal].
```

**Examples:**
- Homepage: `AI consultant and founder of Farrington Road helping enterprises implement AI that actually works. Former engineering leader. Let's build something real.`
- About: `Tyson Myhres is an AI consultant and engineering leader who founded Farrington Road. Learn about his background, approach, and how he helps companies with AI.`
- Blog: `[Post summary in 1-2 sentences]. Practical insights from an AI consultant who's done this before.`

**Rules:**
- 150-160 characters max
- Include primary keyword naturally
- Compelling but honest (affects CTR)
- Unique per page

---

## Open Graph / Twitter Cards

### Required OG Tags (All Pages)

```html
<meta property="og:title" content="[Title]" />
<meta property="og:description" content="[Description]" />
<meta property="og:type" content="website" /> <!-- or "article" for blog posts -->
<meta property="og:url" content="https://myhres.net/[path]" />
<meta property="og:image" content="https://myhres.net/og-image.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />
```

### Twitter Card Tags

```html
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:site" content="@[twitter_handle]" />
<meta name="twitter:creator" content="@[twitter_handle]" />
<meta name="twitter:title" content="[Title]" />
<meta name="twitter:description" content="[Description]" />
<meta name="twitter:image" content="https://myhres.net/og-image.jpg" />
```

### OG Image Specs
- **Dimensions:** 1200x630px (Facebook/LinkedIn) 
- **Format:** JPG or PNG
- **File size:** <1MB
- **Content:** Name, title, maybe headshot, clean background
- **Create variations:** One for homepage, one template for blog posts

### Blog Post Additional Tags

```html
<meta property="og:type" content="article" />
<meta property="article:author" content="Tyson Myhres" />
<meta property="article:published_time" content="2026-02-08T00:00:00Z" />
<meta property="article:modified_time" content="2026-02-08T00:00:00Z" />
<meta property="article:section" content="AI Strategy" />
<meta property="article:tag" content="AI, consulting, enterprise" />
```

---

## Schema.org Structured Data

### Person Schema (About Page / Site-wide)

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Tyson Myhres",
  "url": "https://myhres.net",
  "image": "https://myhres.net/images/tyson-myhres.jpg",
  "jobTitle": "AI Consultant",
  "worksFor": {
    "@type": "Organization",
    "name": "Farrington Road"
  },
  "description": "AI consultant and founder of Farrington Road, helping enterprises implement AI strategy.",
  "sameAs": [
    "https://linkedin.com/in/[profile]",
    "https://twitter.com/[handle]",
    "https://github.com/[username]"
  ],
  "knowsAbout": [
    "Artificial Intelligence",
    "Machine Learning",
    "Engineering Leadership",
    "AI Strategy",
    "Enterprise AI"
  ]
}
```

### Organization Schema (Farrington Road)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Farrington Road",
  "url": "https://farringtonroad.com",
  "founder": {
    "@type": "Person",
    "name": "Tyson Myhres"
  },
  "description": "AI consulting firm helping enterprises implement AI that works.",
  "areaServed": "Worldwide",
  "serviceType": "AI Consulting"
}
```

### Blog Post Schema (Article)

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "[Post Title]",
  "author": {
    "@type": "Person",
    "name": "Tyson Myhres",
    "url": "https://myhres.net/about"
  },
  "publisher": {
    "@type": "Person",
    "name": "Tyson Myhres"
  },
  "datePublished": "2026-02-08",
  "dateModified": "2026-02-08",
  "image": "https://myhres.net/blog/[slug]/og-image.jpg",
  "url": "https://myhres.net/blog/[slug]",
  "description": "[Meta description]",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://myhres.net/blog/[slug]"
  }
}
```

### WebSite Schema (Homepage)

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Tyson Myhres",
  "url": "https://myhres.net",
  "author": {
    "@type": "Person",
    "name": "Tyson Myhres"
  },
  "description": "Personal site of Tyson Myhres, AI consultant and founder of Farrington Road."
}
```

### Implementation
- Embed as `<script type="application/ld+json">` in `<head>`
- Validate with: https://validator.schema.org/
- Test rich results: https://search.google.com/test/rich-results

---

## Sitemap Configuration

### sitemap.xml Location
```
https://myhres.net/sitemap.xml
```

### Format

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://myhres.net/</loc>
    <lastmod>2026-02-08</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://myhres.net/about</loc>
    <lastmod>2026-02-08</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://myhres.net/services</loc>
    <lastmod>2026-02-08</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://myhres.net/blog</loc>
    <lastmod>2026-02-08</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <!-- Blog posts added dynamically -->
</urlset>
```

### Priority Guidelines
- Homepage: 1.0
- About, Services: 0.9
- Blog index: 0.8
- Individual posts: 0.7
- Category pages: 0.5

### Automation
- Generate sitemap at build time (static site generators do this)
- Or use a sitemap plugin if using a CMS
- Submit to Google Search Console after launch

---

## robots.txt

### Recommended Configuration

```
User-agent: *
Allow: /
Disallow: /api/
Disallow: /admin/
Disallow: /_next/
Disallow: /private/

Sitemap: https://myhres.net/sitemap.xml
```

### Notes
- Don't block CSS/JS (Google needs them to render)
- Don't block images (unless sensitive)
- `/_next/` only if using Next.js (internal files)
- Add staging subdomain blocks if applicable

### Staging/Dev Protection
If you have staging sites:
```
# For staging.myhres.net
User-agent: *
Disallow: /
```

---

## Additional Technical Requirements

### Canonical Tags
Every page needs a canonical:
```html
<link rel="canonical" href="https://myhres.net/[path]" />
```

### HTTPS
- Ensure all pages load via HTTPS
- Redirect HTTP → HTTPS
- No mixed content warnings

### Mobile
- Responsive design (required)
- Viewport meta tag:
```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### Performance
- Target <3s page load
- Optimize images (WebP, lazy loading)
- Minimize JavaScript
- Use CDN if possible

### Hreflang (Optional)
Only if creating multi-language versions:
```html
<link rel="alternate" hreflang="en" href="https://myhres.net/" />
```

---

*Last updated: 2026-02-08*
