# Metadata Templates - myhres.net

Copy-paste ready meta tags for each page type.

---

## Homepage

```html
<title>Tyson Myhres — AI Consultant & Engineering Leader</title>
<meta name="description" content="AI consultant and founder of Farrington Road. I help enterprises implement AI that actually works. Former engineering leader. Let's build something real." />

<!-- Open Graph -->
<meta property="og:title" content="Tyson Myhres — AI Consultant & Engineering Leader" />
<meta property="og:description" content="AI consultant and founder of Farrington Road. I help enterprises implement AI that actually works." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://myhres.net/" />
<meta property="og:image" content="https://myhres.net/og-home.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="Tyson Myhres — AI Consultant & Engineering Leader" />
<meta name="twitter:description" content="AI consultant and founder of Farrington Road. I help enterprises implement AI that actually works." />
<meta name="twitter:image" content="https://myhres.net/og-home.jpg" />

<!-- Canonical -->
<link rel="canonical" href="https://myhres.net/" />
```

### Structured Data (Homepage)
```html
<script type="application/ld+json">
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
</script>
```

---

## About Page

```html
<title>About Tyson Myhres | AI Consultant & Founder of Farrington Road</title>
<meta name="description" content="Tyson Myhres is an AI consultant and engineering leader who founded Farrington Road. Learn about his background, approach, and how he helps companies succeed with AI." />

<!-- Open Graph -->
<meta property="og:title" content="About Tyson Myhres | AI Consultant & Founder" />
<meta property="og:description" content="Tyson Myhres is an AI consultant and engineering leader who founded Farrington Road. Learn about his background and approach." />
<meta property="og:type" content="profile" />
<meta property="og:url" content="https://myhres.net/about" />
<meta property="og:image" content="https://myhres.net/og-about.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="About Tyson Myhres | AI Consultant & Founder" />
<meta name="twitter:description" content="Tyson Myhres is an AI consultant and engineering leader who founded Farrington Road." />
<meta name="twitter:image" content="https://myhres.net/og-about.jpg" />

<!-- Canonical -->
<link rel="canonical" href="https://myhres.net/about" />
```

### Structured Data (About)
```html
<script type="application/ld+json">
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
    "https://twitter.com/[handle]"
  ],
  "knowsAbout": ["Artificial Intelligence", "Machine Learning", "Engineering Leadership", "AI Strategy"]
}
</script>
```

---

## Services / Consulting Page

```html
<title>AI Consulting Services | Tyson Myhres</title>
<meta name="description" content="Enterprise AI consulting from strategy to implementation. I help companies evaluate, build, and deploy AI that delivers real results. Let's talk about your AI needs." />

<!-- Open Graph -->
<meta property="og:title" content="AI Consulting Services | Tyson Myhres" />
<meta property="og:description" content="Enterprise AI consulting from strategy to implementation. I help companies evaluate, build, and deploy AI that delivers real results." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://myhres.net/services" />
<meta property="og:image" content="https://myhres.net/og-services.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="AI Consulting Services | Tyson Myhres" />
<meta name="twitter:description" content="Enterprise AI consulting from strategy to implementation." />
<meta name="twitter:image" content="https://myhres.net/og-services.jpg" />

<!-- Canonical -->
<link rel="canonical" href="https://myhres.net/services" />
```

---

## Blog Post Template

Replace `{{variables}}` with actual values.

```html
<title>{{Post Title}} | Tyson Myhres</title>
<meta name="description" content="{{Post summary in 150-160 chars}}. Insights from AI consultant Tyson Myhres." />

<!-- Open Graph -->
<meta property="og:title" content="{{Post Title}}" />
<meta property="og:description" content="{{Post summary in 150-160 chars}}" />
<meta property="og:type" content="article" />
<meta property="og:url" content="https://myhres.net/blog/{{slug}}" />
<meta property="og:image" content="https://myhres.net/blog/{{slug}}/og-image.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />
<meta property="article:author" content="Tyson Myhres" />
<meta property="article:published_time" content="{{YYYY-MM-DD}}T00:00:00Z" />
<meta property="article:modified_time" content="{{YYYY-MM-DD}}T00:00:00Z" />
<meta property="article:section" content="{{Category}}" />
<meta property="article:tag" content="{{tag1}}, {{tag2}}, {{tag3}}" />

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="{{Post Title}}" />
<meta name="twitter:description" content="{{Post summary in 150-160 chars}}" />
<meta name="twitter:image" content="https://myhres.net/blog/{{slug}}/og-image.jpg" />

<!-- Canonical -->
<link rel="canonical" href="https://myhres.net/blog/{{slug}}" />
```

### Structured Data (Blog Post)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "{{Post Title}}",
  "author": {
    "@type": "Person",
    "name": "Tyson Myhres",
    "url": "https://myhres.net/about"
  },
  "publisher": {
    "@type": "Person",
    "name": "Tyson Myhres"
  },
  "datePublished": "{{YYYY-MM-DD}}",
  "dateModified": "{{YYYY-MM-DD}}",
  "image": "https://myhres.net/blog/{{slug}}/og-image.jpg",
  "url": "https://myhres.net/blog/{{slug}}",
  "description": "{{Meta description}}",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://myhres.net/blog/{{slug}}"
  }
}
</script>
```

---

## Project / Case Study Template

```html
<title>{{Project Name}} — Case Study | Tyson Myhres</title>
<meta name="description" content="{{One-line project summary}}. See how I helped {{client/industry}} achieve {{outcome}} with AI." />

<!-- Open Graph -->
<meta property="og:title" content="{{Project Name}} — Case Study" />
<meta property="og:description" content="{{One-line project summary}}. See how AI delivered real results." />
<meta property="og:type" content="article" />
<meta property="og:url" content="https://myhres.net/projects/{{slug}}" />
<meta property="og:image" content="https://myhres.net/projects/{{slug}}/og-image.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="{{Project Name}} — Case Study" />
<meta name="twitter:description" content="{{One-line project summary}}" />
<meta name="twitter:image" content="https://myhres.net/projects/{{slug}}/og-image.jpg" />

<!-- Canonical -->
<link rel="canonical" href="https://myhres.net/projects/{{slug}}" />
```

---

## Contact Page

```html
<title>Contact Tyson Myhres | AI Consulting Inquiries</title>
<meta name="description" content="Get in touch with Tyson Myhres for AI consulting, speaking engagements, or collaboration. I respond to all inquiries within 48 hours." />

<!-- Open Graph -->
<meta property="og:title" content="Contact Tyson Myhres" />
<meta property="og:description" content="Get in touch for AI consulting, speaking engagements, or collaboration." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://myhres.net/contact" />
<meta property="og:image" content="https://myhres.net/og-contact.jpg" />
<meta property="og:site_name" content="Tyson Myhres" />

<!-- Canonical -->
<link rel="canonical" href="https://myhres.net/contact" />
```

---

## OG Image Specs

Create these images:
| File | Use | Size |
|------|-----|------|
| `og-home.jpg` | Homepage | 1200x630 |
| `og-about.jpg` | About page | 1200x630 |
| `og-services.jpg` | Services page | 1200x630 |
| `og-contact.jpg` | Contact page | 1200x630 |
| `og-blog-template.jpg` | Blog fallback | 1200x630 |

**Design suggestions:**
- Clean background (solid color or subtle gradient)
- Name + title/tagline
- Optional headshot
- No small text (won't be readable in thumbnails)

---

*Last updated: 2026-02-08*
