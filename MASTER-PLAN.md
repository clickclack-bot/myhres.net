# myhres.net — Personal Portfolio Site

## Project Overview

**Owner:** Tyson Myhres  
**Domain:** myhres.net  
**Goal:** Personal portfolio site with light blog elements  
**Target:** Deploy today (2026-02-08)

---

## Tech Stack Decision

### Recommended: Hugo + Cloudflare Pages

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| **Hugo** | Blazing fast, free hosting, Git-based workflow, great themes | Learning curve for non-devs | ✅ **Winner** |
| Ghost | Beautiful UI, built-in newsletter | Requires server, $9-31/mo hosted | Good but overkill |
| Next.js | Full control, React ecosystem | More complex than needed | Overkill for blog |

**Why Hugo:**
- Static = fast, secure, free hosting
- Cloudflare Pages = global CDN, automatic deploys from Git
- Markdown-based = easy for a developer
- Rich theme ecosystem

---

## Information Architecture

```
myhres.net/
├── /                    # Hero + intro + featured work
├── /about/              # Bio, background, skills
├── /work/               # Portfolio/projects showcase
├── /blog/               # Technical articles, thoughts
├── /speaking/           # Talks, podcasts (optional)
└── /contact/            # Contact form or links
```

---

## Design Brief

### Vibe
- **Professional but personal** — not corporate, not too casual
- **Clean, minimal** — let the work speak
- **Dark mode default** — matches developer aesthetic
- **Subtle personality** — hints of who Ty is

### Color Palette (Proposed)

| Role | Color | Hex |
|------|-------|-----|
| Background | Near Black | `#0a0a0a` |
| Surface | Dark Gray | `#141414` |
| Text Primary | Off White | `#e5e5e5` |
| Text Secondary | Gray | `#737373` |
| Accent | Electric Blue | `#3b82f6` |
| Accent Alt | Amber | `#f59e0b` |

### Typography
- **Headings:** Inter or Space Grotesk (modern, geometric)
- **Body:** Inter or System UI stack
- **Code:** JetBrains Mono or Fira Code

### Key Design Elements
- Subtle gradient backgrounds
- Generous whitespace
- Card-based project showcases
- Smooth scroll animations (subtle)
- Responsive from mobile-first

---

## Content Strategy

### Homepage Sections
1. **Hero** — Name, one-liner, CTA
2. **About snippet** — 2-3 sentences + link to full bio
3. **Featured Work** — 3-4 highlighted projects
4. **Latest Posts** — 2-3 recent blog entries
5. **Contact CTA** — Simple reach-out section

### Blog Categories (Suggested)
- Engineering Leadership
- AI/ML & Agentic Systems
- Software Architecture
- Career & Industry Thoughts

### Initial Content Needs
- [ ] Professional headshot
- [ ] Bio (short + long versions)
- [ ] 3-5 project descriptions
- [ ] 1-2 seed blog posts (can draft)

---

## Technical Infrastructure

### Hosting: Cloudflare Pages
- Free tier covers this easily
- Auto-deploy on push to `main`
- Global CDN
- Free SSL

### DNS: Cloudflare
- Point myhres.net to Cloudflare
- Enable proxy for CDN benefits

### Repository Structure
```
myhres.net/
├── archetypes/          # Hugo content templates
├── content/
│   ├── _index.md        # Homepage
│   ├── about.md         # About page
│   ├── work/            # Project posts
│   └── blog/            # Blog posts
├── layouts/             # Custom templates (if needed)
├── static/              # Images, files
├── themes/              # Hugo theme (submodule or vendored)
├── hugo.toml            # Site config
├── .github/
│   └── workflows/
│       └── deploy.yml   # CI/CD (optional, CF Pages handles it)
└── README.md
```

### Theme Options
1. **PaperMod** — Clean, fast, well-maintained
2. **Congo** — Modern, feature-rich
3. **Blowfish** — Tailwind-based, highly customizable
4. **Custom** — Build from scratch with Tailwind

**Recommendation:** Start with **Blowfish** (Tailwind, dark mode, customizable) or **PaperMod** (minimal, fast).

---

## Deployment Pipeline

```
┌─────────────┐     push      ┌──────────────────┐     auto      ┌─────────────────┐
│  Local Dev  │ ────────────▶ │  GitHub (main)   │ ────────────▶ │ Cloudflare Pages│
│  hugo serve │               │  tmyhres/        │               │  myhres.net     │
└─────────────┘               │  myhres.net      │               └─────────────────┘
                              └──────────────────┘
```

---

## Agent Team

| Agent | Role | Deliverable |
|-------|------|-------------|
| **Clickclack** | Orchestrator | Master plan, coordination, final integration |
| **Design Agent** | Visual Design | Color refinement, layout mockups, component specs |
| **Tech Agent** | Infrastructure | Hugo setup, theme config, deployment |
| **Content Agent** | Content Strategy | Bio drafts, project descriptions, blog outlines |

---

## Timeline (Today)

| Phase | Duration | Tasks |
|-------|----------|-------|
| 1. Setup | 30 min | Create repo, Hugo scaffold, theme install |
| 2. Design | 45 min | Customize theme, colors, typography |
| 3. Content | 45 min | Homepage, about, placeholder projects |
| 4. Deploy | 15 min | Cloudflare Pages setup, DNS config |
| 5. Polish | 30 min | Review, tweaks, final adjustments |

**Total: ~3 hours to live site**

---

## Success Criteria

- [ ] Site live at myhres.net
- [ ] Homepage with hero, about, featured work
- [ ] About page with bio
- [ ] Work/projects section (can be placeholder)
- [ ] Blog section ready (can be empty)
- [ ] Dark mode, responsive
- [ ] Fast (Lighthouse 90+)
- [ ] SSL enabled

---

## Next Steps

1. Confirm plan with Ty
2. Spawn sub-agents
3. Create repo `tmyhres/myhres.net`
4. Execute phases in parallel where possible
