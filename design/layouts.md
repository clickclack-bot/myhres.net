# Page Layouts — myhres.net

## Global Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                         Navigation                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                                                                 │
│                         Main Content                            │
│                                                                 │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Container Widths:**
- **Prose content:** max-width 768px (articles, about page)
- **Grid content:** max-width 1280px (work listing, homepage)
- **Full-bleed:** 100% (hero sections, optional)

**Responsive Breakpoints:**
- **sm:** 640px
- **md:** 768px
- **lg:** 1024px
- **xl:** 1280px

---

## Homepage

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Nav                                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                          HERO SECTION                           │
│                         (min-h: 80vh)                           │
│                                                                 │
│                    Hi, I'm Ty                                   │
│              I build things for the web.                        │
│                                                                 │
│                  [ CTA ]    [ CTA ]                            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                      FEATURED WORK                              │
│                                                                 │
│     Selected Projects                            View All →    │
│                                                                 │
│     ┌──────────────────┐    ┌──────────────────┐               │
│     │   Project Card   │    │   Project Card   │               │
│     └──────────────────┘    └──────────────────┘               │
│     ┌──────────────────┐    ┌──────────────────┐               │
│     │   Project Card   │    │   Project Card   │               │
│     └──────────────────┘    └──────────────────┘               │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                       RECENT POSTS                              │
│                                                                 │
│     From the Blog                                View All →    │
│                                                                 │
│     ────────────────────────────────────────────────────────   │
│     Blog Post Title                              Feb 8, 2026   │
│     Brief excerpt...                                           │
│     ────────────────────────────────────────────────────────   │
│     Blog Post Title                              Feb 5, 2026   │
│     Brief excerpt...                                           │
│     ────────────────────────────────────────────────────────   │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Section Specs:**

### Hero
- **Min-height:** 80vh (centers content vertically)
- **Padding:** py-24 (96px)
- **Content alignment:** Left-aligned (personal feel) or centered
- **Max-width:** 768px for text content
- **Animation:** Staggered fade-up on load

### Featured Work
- **Padding:** py-24
- **Header:** Flex between title and "View All" link
- **Grid:** 2 columns on desktop, 1 on mobile
- **Items shown:** 4 (2x2 grid)
- **Gap:** 32px

### Recent Posts
- **Padding:** py-24
- **Style:** List format (not cards)
- **Items shown:** 3-5 most recent
- **Dividers:** 1px border between items

---

## About Page

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Nav                                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                        PAGE HEADER                              │
│                                                                 │
│     About                                                       │
│     A bit about me, what I do, and what I care about.          │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│        ┌─────────────┐                                         │
│        │             │    Hey, I'm Ty.                         │
│        │   Photo     │                                         │
│        │             │    I'm a developer based in [location]. │
│        └─────────────┘    I specialize in building web apps    │
│                           and tools that solve real problems.  │
│                                                                 │
│     ────────────────────────────────────────────────────────   │
│                                                                 │
│     Long-form bio content goes here. Multiple paragraphs       │
│     about background, interests, philosophy, etc.              │
│                                                                 │
│     ## What I Do                                               │
│                                                                 │
│     Details about work, specialties, approach.                 │
│                                                                 │
│     ## Beyond Code                                             │
│                                                                 │
│     Personal interests, hobbies, etc.                          │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                     CONNECT / CTA                               │
│                                                                 │
│     Want to work together?                                     │
│     [ Get in Touch ]                                           │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Section Specs:**

### Page Header
- **Padding:** pt-32 pb-16 (extra top padding for visual balance)
- **Title:** `--text-4xl`, `--font-bold`
- **Subtitle:** `--text-xl`, `--text-secondary`, mt-4

### Bio Section
- **Layout:** Photo floated right on desktop, stacked on mobile
- **Photo:** 200px x 200px, `--radius-lg` or `--radius-full`
- **Content:** Prose max-width 768px
- **Typography:** Standard prose styles (see design-tokens)

### Sections (What I Do, Beyond Code)
- **Heading:** `--text-2xl`, `--font-semibold`, mt-12 mb-4
- **Content:** Standard prose

### Connect CTA
- **Background:** `--bg-secondary` or subtle gradient
- **Padding:** py-16
- **Alignment:** Centered
- **Text:** `--text-2xl`
- **Button:** Primary style

---

## Work Listing Page

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Nav                                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                        PAGE HEADER                              │
│                                                                 │
│     Work                                                        │
│     A selection of projects I've worked on.                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│     [ All ]  [ Web Apps ]  [ Tools ]  [ Open Source ]          │
│                                                                 │
│     ┌──────────────────┐    ┌──────────────────┐               │
│     │                  │    │                  │               │
│     │   Project Card   │    │   Project Card   │               │
│     │                  │    │                  │               │
│     └──────────────────┘    └──────────────────┘               │
│                                                                 │
│     ┌──────────────────┐    ┌──────────────────┐               │
│     │                  │    │                  │               │
│     │   Project Card   │    │   Project Card   │               │
│     │                  │    │                  │               │
│     └──────────────────┘    └──────────────────┘               │
│                                                                 │
│     ┌──────────────────┐    ┌──────────────────┐               │
│     │                  │    │                  │               │
│     │   Project Card   │    │   Project Card   │               │
│     │                  │    │                  │               │
│     └──────────────────┘    └──────────────────┘               │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Section Specs:**

### Page Header
- **Same as About page**

### Filter Tabs (Optional)
- **Style:** Pill buttons or underlined tabs
- **Active state:** `--accent` background or underline
- **Spacing:** mb-12

### Project Grid
- **Columns:** 2 on desktop (lg+), 1 on mobile/tablet
- **Gap:** 32px (gap-8)
- **Cards:** Full project card component (see components.md)

### Empty State
- **Show if filter returns no results**
- **Message:** "No projects in this category yet."

---

## Blog Listing Page

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Nav                                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                        PAGE HEADER                              │
│                                                                 │
│     Blog                                                        │
│     Thoughts on development, design, and building things.      │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                       FEATURED POST                             │
│     ┌─────────────────────────────────────────────────────┐    │
│     │                                                     │    │
│     │    Featured Post Title                              │    │
│     │    Longer excerpt for the featured post...          │    │
│     │    Feb 8, 2026  •  10 min read                     │    │
│     │                                                     │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│     All Posts                                                   │
│                                                                 │
│     ────────────────────────────────────────────────────────   │
│     Post Title                                   Feb 5, 2026   │
│     Brief excerpt of the post content...                       │
│     [ Tag ]                                                    │
│     ────────────────────────────────────────────────────────   │
│     Post Title                                   Feb 1, 2026   │
│     Brief excerpt of the post content...                       │
│     [ Tag ]                                                    │
│     ────────────────────────────────────────────────────────   │
│                                                                 │
│     ← Previous   Page 1 of 5   Next →                          │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Section Specs:**

### Featured Post (Optional)
- **Background:** `--bg-secondary`
- **Padding:** p-8
- **Border-radius:** `--radius-xl`
- **Title:** `--text-3xl`, `--font-bold`
- **Show:** Latest post or editorially selected

### Post List
- **Max-width:** 768px (prose width)
- **Style:** List format with dividers
- **Items per page:** 10

### Pagination
- **Style:** Simple prev/next with page indicator
- **Position:** Centered, mt-12
- **Button style:** Ghost buttons

---

## Single Blog Post

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Nav                                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                       ARTICLE HEADER                            │
│                                                                 │
│     Feb 8, 2026  •  5 min read  •  [ Category ]                │
│                                                                 │
│     Article Title Goes Here and Can                             │
│     Span Multiple Lines                                         │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│     Article content begins here. This is prose content         │
│     with comfortable reading width and generous line           │
│     height for readability.                                    │
│                                                                 │
│     ## Heading Two                                             │
│                                                                 │
│     More content with **bold** and *italic* text.              │
│                                                                 │
│     ```javascript                                              │
│     const example = "code block";                              │
│     ```                                                        │
│                                                                 │
│     > Blockquote with some important quote or callout.         │
│                                                                 │
│     ### Heading Three                                          │
│                                                                 │
│     Final paragraphs and conclusion.                           │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│     ────────────────────────────────────────────────────────   │
│                                                                 │
│     ← Previous Post          Next Post →                       │
│       Post Title               Post Title                      │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Section Specs:**

### Article Header
- **Padding:** pt-32 pb-12
- **Meta:** `--text-sm`, `--text-tertiary`, flex with dot separators
- **Title:** `--text-4xl` (mobile: `--text-3xl`), `--font-bold`, mt-4

### Article Content
- **Max-width:** 768px
- **Typography:** Prose styles
  - Paragraphs: `--text-lg`, line-height 1.75
  - H2: `--text-2xl`, `--font-semibold`, mt-12 mb-4
  - H3: `--text-xl`, `--font-semibold`, mt-8 mb-3
  - Links: `--accent`, underline
  - Lists: Left padding, custom bullets
  - Blockquotes: Left border `--accent`, italic, `--text-secondary`

### Post Navigation
- **Border:** 1px top `--border`
- **Padding:** py-8
- **Layout:** Flex between prev/next
- **Style:** Small label + post title

---

## Single Project Page

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Nav                                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                       PROJECT HEADER                            │
│                                                                 │
│     Project Name                                                │
│     Brief one-liner about the project.                         │
│                                                                 │
│     [ Live Site ]  [ GitHub ]                                  │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│     ┌─────────────────────────────────────────────────────┐    │
│     │                                                     │    │
│     │              Hero Image / Screenshot                │    │
│     │                                                     │    │
│     └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│     Overview                                                    │
│     Detailed description of the project, the problem           │
│     it solves, and the approach taken.                         │
│                                                                 │
│     ────────────────────────────────────────────────────────   │
│                                                                 │
│     Tech Stack                                                  │
│     [ React ]  [ TypeScript ]  [ Tailwind ]  [ Vercel ]        │
│                                                                 │
│     ────────────────────────────────────────────────────────   │
│                                                                 │
│     Additional content, features, screenshots...               │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                         MORE PROJECTS                           │
│     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│     │   Project    │  │   Project    │  │   Project    │       │
│     └──────────────┘  └──────────────┘  └──────────────┘       │
├─────────────────────────────────────────────────────────────────┤
│                           Footer                                │
└─────────────────────────────────────────────────────────────────┘
```

**Section Specs:**

### Project Header
- **Title:** `--text-4xl`, `--font-bold`
- **Tagline:** `--text-xl`, `--text-secondary`, mt-2
- **Links:** mt-6, button style (icon + text)

### Hero Image
- **Width:** Full container width
- **Aspect:** 16:9 or 2:1
- **Border-radius:** `--radius-lg`
- **Shadow:** `--shadow-lg`

### Content Sections
- **Max-width:** 768px for prose
- **Section headings:** `--text-xl`, `--font-semibold`, `--text-tertiary`, uppercase

### Tech Stack
- **Style:** Pill badges, `--bg-secondary`, `--text-sm`
- **Layout:** Flex wrap, gap-2

### More Projects
- **Heading:** `--text-2xl`, centered
- **Grid:** 3 columns on desktop, mini cards
- **Exclude:** Current project
