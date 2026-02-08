# myhres.net — Comprehensive Proposal

**Prepared by:** Clickclack + Agent Team  
**Date:** 2026-02-08  
**Status:** Ready for Review

---

## Executive Summary

A 6-agent team has produced a complete blueprint for launching myhres.net — Ty's personal portfolio and blog. The site is already scaffolded in Hugo with the Blowfish theme, and all supporting documentation (design system, content drafts, deployment guides, SEO strategy, accessibility specs) is ready.

**Time to launch:** ~2-3 hours of integration work.

---

## What's Been Built

### 1. Live Hugo Site
- **Location:** `/home/openclaw/.openclaw/workspace/myhres-net/`
- **Repo:** https://github.com/clickclack-bot/myhres.net (needs transfer to tmyhres)
- **Stack:** Hugo 0.156.0 + Blowfish theme (Tailwind-based)
- **Features:** Dark mode, responsive, search enabled, blog-ready
- **Build time:** ~200ms, 18 pages

### 2. Documentation Package

| Category | Files | Key Contents |
|----------|-------|--------------|
| **Content** | 5 files | Bio drafts, homepage copy, 4 project templates, 12 taglines, 10 blog ideas |
| **Design** | 4 files | Color tokens, typography, component specs, page layouts, Tailwind config |
| **DevOps** | 4 files | Cloudflare setup, GitHub Actions CI, deployment checklist, monitoring |
| **SEO** | 4 files | Keyword strategy, meta templates, schema markup, content recommendations |
| **A11y/Perf** | 4 files | WCAG checklist, performance budgets, testing plan, implementation notes |

**Total:** 21 specification documents

---

## Recommended Tech Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Static Generator | **Hugo** | Fastest builds, mature ecosystem |
| Theme | **Blowfish** | Tailwind-based, dark mode, highly customizable |
| Hosting | **Cloudflare Pages** | Free, global CDN, auto-deploy from Git |
| DNS | **Cloudflare** | Integrated with hosting, DDoS protection |
| Analytics | **Cloudflare Web Analytics** | Privacy-respecting, free, no cookies |
| Monitoring | **Uptime Robot** | Free tier sufficient |

---

## Site Architecture

```
myhres.net/
├── /                    # Hero + featured work + latest posts
├── /about/              # Full bio, background, skills
├── /work/               # Project portfolio (filterable grid)
│   └── /work/{project}/ # Individual project pages
├── /blog/               # Technical articles
│   └── /blog/{post}/    # Individual posts
└── /contact/            # Contact CTA (or integrated footer)
```

---

## Design Direction

### Visual Identity
- **Mode:** Dark mode default (bg: #0a0a0a)
- **Accent:** Electric blue (#3b82f6)
- **Typography:** Inter (or system fonts for performance)
- **Vibe:** Professional but personal, clean, generous whitespace

### Key Components
- Sticky navigation with mobile hamburger
- Hero section with headline + CTA
- Project cards (image, title, tags, description)
- Blog cards (featured image, title, date, excerpt)
- Prose-width content (768px max)
- Subtle animations (fade-up on scroll, hover lifts)

### Critical Fix Required
⚠️ **Blowfish's default `neutral-500` text on `neutral-800` background fails WCAG AA contrast.** Override to `neutral-400` minimum.

---

## Content Ready for Integration

### Taglines (Top Picks)
1. *"Building AI that works in the real world."*
2. *"Less hype. More shipping."*
3. *"Building things that think."*

### Bio (Short Version)
> Tyson Myhres is the Founder and CEO of Farrington Road, an AI consultancy helping companies build intelligent, agentic systems. With a background in engineering leadership and software architecture, he specializes in turning AI research into production-ready tools.

### Projects to Feature
1. **Farrington Road** — AI consultancy
2. **Langua** — AI-powered language learning game
3. **[TBD]** — Past engineering leadership work
4. **[TBD]** — Open source / side projects

### Blog Launch Post (Recommended)
*"Why Your AI Pilot Failed (And What to Do Instead)"* — Opinionated, practical, differentiating.

---

## SEO Strategy

### Target Keywords
| Type | Keywords |
|------|----------|
| Brand | "Tyson Myhres", "Tyson Myhres AI" |
| Commercial | "AI consultant", "enterprise AI strategy" |
| Long-tail | "when to hire an AI consultant", "why AI pilots fail" |

### Technical SEO Checklist
- [ ] Homepage title: `Tyson Myhres — AI Consultant & Engineering Leader`
- [ ] Person + Organization schema markup
- [ ] OG images (1200x630) for all pages
- [ ] Sitemap submitted to Google Search Console
- [ ] Canonical tags on every page

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Lighthouse (all) | 95+ |
| LCP | < 1.5s |
| CLS | < 0.05 |
| Total page weight | < 300KB |
| Time to Interactive | < 2s |

### Quick Wins
- System font stack (no font loading delay)
- Tailwind CSS purging (unpurged = 300KB+ CSS)
- Hugo image processing for WebP/AVIF
- Lazy load below-fold images

---

## Deployment Plan

### Phase 1: Repo Transfer (5 min)
1. Transfer `clickclack-bot/myhres.net` → `tmyhres/myhres.net`
   - Or: Fork and push from tmyhres account

### Phase 2: Content Integration (45 min)
1. Replace placeholder content with drafts from `/content-drafts/`
2. Fill in [TBD] items (previous roles, location, interests)
3. Add headshot/profile photo
4. Review and tweak copy

### Phase 3: Design Customization (30 min)
1. Apply Tailwind config from `/design/tailwind-config.md`
2. Fix contrast issues per A11y recommendations
3. Verify dark mode looks correct
4. Add any custom CSS from component specs

### Phase 4: Cloudflare Pages Setup (15 min)
1. Connect GitHub repo to Cloudflare Pages
2. Configure build: `hugo --minify` → `public/`
3. Set environment variables: `HUGO_VERSION=0.140.2`
4. Add custom domain: myhres.net
5. Verify SSL

### Phase 5: DNS Configuration (10 min)
1. Add CNAME record: `myhres.net` → Cloudflare Pages URL
2. Enable Cloudflare proxy
3. Verify propagation

### Phase 6: Post-Launch (20 min)
1. Submit sitemap to Google Search Console
2. Set up Cloudflare Web Analytics
3. Configure Uptime Robot monitoring
4. Cross-browser testing
5. Mobile testing

**Total estimated time:** ~2-3 hours

---

## Decisions Needed from Ty

### Required
- [ ] Tagline selection (or new direction)
- [ ] Previous roles/companies to mention in bio
- [ ] Years of experience to cite
- [ ] Is Langua public? Description to use?
- [ ] Location to share (or omit?)
- [ ] Headshot photo

### Optional
- [ ] Personal interests for bio humanization
- [ ] Social links to include
- [ ] Contact preference (form, email, Calendly?)
- [ ] Any color/accent preferences different from blue?

---

## File Locations

All deliverables in `/home/openclaw/.openclaw/workspace/myhres-net/`:

```
myhres-net/
├── MASTER-PLAN.md           # Original brief
├── PROPOSAL.md              # This document
├── content-drafts/          # Content agent output
│   ├── about-draft.md
│   ├── homepage-draft.md
│   ├── projects-draft.md
│   ├── blog-strategy.md
│   └── taglines.md
├── design/                  # Design agent output
│   ├── design-tokens.md
│   ├── components.md
│   ├── layouts.md
│   └── tailwind-config.md
├── devops/                  # DevOps agent output
│   ├── cloudflare-setup.md
│   ├── github-actions.yml
│   ├── deployment-checklist.md
│   └── monitoring.md
├── seo/                     # SEO agent output
│   ├── seo-strategy.md
│   ├── technical-seo.md
│   ├── metadata-templates.md
│   └── content-recommendations.md
├── a11y-perf/               # A11y agent output
│   ├── accessibility-checklist.md
│   ├── performance-budget.md
│   ├── implementation-notes.md
│   └── testing-plan.md
└── [Hugo site files]        # Tech agent output
    ├── config/
    ├── content/
    ├── themes/blowfish/
    └── ...
```

---

## Next Steps

1. **Review this proposal** — Flag anything that needs adjustment
2. **Answer the decisions needed** — Especially tagline, bio details, and photo
3. **Approve repo transfer** — So we can deploy from tmyhres account
4. **Green light deployment** — I'll execute the deployment plan

Ready to ship when you are. 🦞

---

*Generated by Clickclack + 6 specialist agents*
