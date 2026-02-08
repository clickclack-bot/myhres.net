# Testing Plan - myhres.net

Accessibility and performance testing workflow for Hugo/Blowfish site.

---

## 🔧 Accessibility Testing Tools

### Automated (Use All Three)

| Tool | Purpose | When to Use |
|------|---------|-------------|
| **axe DevTools** | Comprehensive WCAG checking | Every PR, catches ~40% of issues |
| **WAVE** | Visual error overlay | Quick visual check |
| **Lighthouse A11y** | Score + recommendations | CI/CD integration |

### Browser Extensions (Install These)
- [ ] axe DevTools (Chrome/Firefox)
- [ ] WAVE Evaluation Tool
- [ ] HeadingsMap (heading hierarchy)
- [ ] Landmark Navigation (region check)

### Command Line Tools
```bash
# pa11y - CI-friendly automated testing
npm install -g pa11y
pa11y https://myhres.net

# With multiple URLs
pa11y-ci --config pa11y-ci.json

# axe-core CLI
npm install -g @axe-core/cli
axe https://myhres.net --save results.json
```

### pa11y-ci.json
```json
{
  "defaults": {
    "timeout": 30000,
    "wait": 1000,
    "standard": "WCAG2AA"
  },
  "urls": [
    "http://localhost:1313/",
    "http://localhost:1313/posts/",
    "http://localhost:1313/about/",
    "http://localhost:1313/posts/sample-post/"
  ]
}
```

---

## 🖐️ Manual Testing Checklist

### Keyboard Navigation Test
1. [ ] Start from URL bar, Tab into page
2. [ ] First focus lands on skip link
3. [ ] Skip link jumps to main content
4. [ ] Tab through ALL interactive elements
5. [ ] Focus visible on every element
6. [ ] Can operate menus with keyboard
7. [ ] Can close modals with Escape
8. [ ] No focus traps (can Tab out)
9. [ ] Tab order matches visual order

### Screen Reader Testing

#### macOS VoiceOver
```
Cmd + F5 → Enable VoiceOver
Ctrl + Option + arrows → Navigate
Ctrl + Option + Space → Activate
Ctrl + Option + U → Rotor (headings, links, landmarks)
```

Test points:
- [ ] Page title announced
- [ ] Landmarks discoverable
- [ ] Headings hierarchy correct
- [ ] Images described (or skipped if decorative)
- [ ] Links make sense out of context
- [ ] Form labels announced
- [ ] Buttons have names

#### Windows NVDA (Free)
```
Insert + Space → Toggle focus/browse mode
H → Next heading
D → Next landmark
Tab → Next focusable
Insert + F7 → Elements list
```

### Zoom Testing
- [ ] 200% browser zoom — layout intact
- [ ] 400% zoom — still usable
- [ ] Text-only zoom — no overlap
- [ ] Reflow works at 320px width

### Color & Contrast
- [ ] Test with Grayscale mode (check info isn't color-only)
- [ ] High contrast mode (Windows)
- [ ] Dark mode contrast verified
- [ ] Color blindness simulation (DevTools)

---

## ⚡ Performance Testing Workflow

### Local Testing
```bash
# Build production version
hugo --minify

# Serve and test
npx serve public -l 8080

# Run Lighthouse CLI
lighthouse http://localhost:8080 \
  --output=html \
  --output-path=./lighthouse-report.html \
  --preset=desktop
```

### Lighthouse Configuration
```json
// lighthouserc.json
{
  "ci": {
    "collect": {
      "url": [
        "http://localhost:1313/",
        "http://localhost:1313/posts/",
        "http://localhost:1313/posts/first-post/"
      ],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "categories:performance": ["error", {"minScore": 0.95}],
        "categories:accessibility": ["error", {"minScore": 0.95}],
        "categories:best-practices": ["error", {"minScore": 0.95}],
        "categories:seo": ["error", {"minScore": 0.95}],
        "largest-contentful-paint": ["warn", {"maxNumericValue": 2500}],
        "cumulative-layout-shift": ["error", {"maxNumericValue": 0.1}]
      }
    }
  }
}
```

### WebPageTest
- URL: https://webpagetest.org
- Test locations: Virginia (fast) + slower 3G mobile
- Run 3+ times for consistency
- Check filmstrip for visual loading

### Core Web Vitals Tools
| Tool | Best For |
|------|----------|
| PageSpeed Insights | Quick production check |
| Chrome DevTools Performance | Detailed waterfall |
| WebPageTest | Connection throttling, filmstrip |
| CrUX Dashboard | Real user data (after launch) |

---

## 🖥️ Browser & Device Test Matrix

### Desktop Browsers (Must Pass)
| Browser | Version | Priority |
|---------|---------|----------|
| Chrome | Latest | P0 |
| Firefox | Latest | P0 |
| Safari | Latest | P0 |
| Edge | Latest | P1 |

### Mobile Browsers (Must Pass)
| Browser | Device | Priority |
|---------|--------|----------|
| Safari iOS | iPhone 12+ | P0 |
| Chrome Android | Pixel/Samsung | P0 |
| Samsung Internet | Galaxy | P1 |

### Screen Sizes to Test
```
Mobile:      320px, 375px, 414px
Tablet:      768px, 1024px
Desktop:     1280px, 1440px, 1920px
```

### Device Testing Options
1. **BrowserStack** - Real devices, paid
2. **Chrome DevTools** - Device emulation, free
3. **Physical devices** - Most accurate, limited
4. **Responsively** - Multi-device preview, free

---

## 🔄 CI/CD Integration

### GitHub Actions Workflow
```yaml
# .github/workflows/a11y-perf.yml
name: Accessibility & Performance

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: 'latest'
          extended: true
      
      - name: Build
        run: hugo --minify
      
      - name: Lighthouse CI
        uses: treosh/lighthouse-ci-action@v10
        with:
          configPath: ./lighthouserc.json
          uploadArtifacts: true
          temporaryPublicStorage: true

  pa11y:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
      
      - name: Build & Serve
        run: |
          hugo --minify
          npx serve public -l 8080 &
          sleep 5
      
      - name: Run pa11y
        run: |
          npm install -g pa11y-ci
          pa11y-ci --config pa11y-ci.json
```

---

## 📋 Testing Schedule

### Pre-Commit
- [ ] Local Lighthouse check (quick)
- [ ] Keyboard navigation spot check

### Per Pull Request
- [ ] Automated Lighthouse CI
- [ ] Automated pa11y
- [ ] Visual diff (if available)

### Pre-Release
- [ ] Full manual keyboard test
- [ ] VoiceOver/NVDA walkthrough
- [ ] Cross-browser verification
- [ ] Mobile device testing
- [ ] WebPageTest deep dive

### Monthly
- [ ] PageSpeed Insights production check
- [ ] CrUX data review (if available)
- [ ] Accessibility audit refresh
- [ ] Dependency security updates

---

## 📊 Reporting Template

### Accessibility Issue Format
```markdown
## Issue: [Brief description]

**WCAG Criterion:** X.X.X Level A/AA
**Severity:** Critical / Major / Minor
**Page:** /path/to/page
**Element:** CSS selector or description

**Current:** What happens now
**Expected:** What should happen
**Fix:** Suggested solution

**Screenshot/Recording:** [if applicable]
```

### Performance Issue Format
```markdown
## Issue: [Metric] exceeds budget

**Metric:** LCP / CLS / INP / etc.
**Current Value:** X.Xs / X.XX
**Target:** < Y.Ys
**Page:** /path/to/page

**Root Cause:** [analysis]
**Recommended Fix:** [solution]
**Expected Impact:** [improvement estimate]
```
