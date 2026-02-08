# Accessibility Checklist - myhres.net

WCAG 2.1 AA compliance checklist for Hugo/Blowfish dark-mode site.

---

## 🎨 Color & Contrast

### Dark Mode Requirements (Primary)
| Element | Min Ratio | Notes |
|---------|-----------|-------|
| Body text on background | 4.5:1 | Normal text (<18px) |
| Large text (18px+ bold, 24px+) | 3:1 | Headings, hero text |
| UI components & graphics | 3:1 | Buttons, icons, form borders |
| Focus indicators | 3:1 | Against adjacent colors |
| Links vs surrounding text | 3:1 | Or underline always visible |

### Blowfish Dark Mode Palette Check
```
Background (neutral-800): #262626
Text (neutral-100): #f5f5f5
Primary accent: [verify against both modes]
Secondary text (neutral-400): #a3a3a3 → CHECK: may fail 4.5:1
```

### ⚠️ Critical Checks
- [ ] Syntax highlighting blocks meet contrast
- [ ] Code inline `backticks` readable
- [ ] Blockquote styling visible
- [ ] Table borders/alternating rows distinguishable
- [ ] Form placeholder text (often fails!)
- [ ] Disabled states still perceivable (3:1 minimum)

---

## ⌨️ Keyboard Navigation

### Required Functionality
- [ ] All interactive elements focusable via Tab
- [ ] Logical tab order (matches visual order)
- [ ] No keyboard traps
- [ ] Skip link to main content (first focusable element)
- [ ] Escape closes modals/dropdowns
- [ ] Arrow keys work in menus/carousels

### Focus States
```css
/* Minimum visible focus indicator */
:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}

/* Never remove focus entirely */
:focus:not(:focus-visible) {
  outline: none; /* OK - mouse users */
}
```

### Test Sequence
1. Tab through entire page without mouse
2. Verify focus visible on EVERY stop
3. Test mobile menu keyboard operation
4. Test search functionality
5. Test any JavaScript widgets

---

## 🔊 Screen Reader Considerations

### Semantic HTML Requirements
- [ ] Single `<main>` element per page
- [ ] Proper heading hierarchy (h1 → h2 → h3, no skips)
- [ ] `<nav>` with aria-label for multiple navs
- [ ] `<article>` for blog posts
- [ ] `<aside>` for sidebar content
- [ ] `<footer>` for site footer

### Images
- [ ] All `<img>` have `alt` attribute
- [ ] Decorative images: `alt=""`
- [ ] Complex images: longer `aria-describedby`
- [ ] SVG icons: `aria-hidden="true"` + visible label OR `role="img" aria-label="..."`

### Links & Buttons
- [ ] Link text is descriptive (no "click here")
- [ ] Links that open new window: indicate with text or `aria-label`
- [ ] Icon-only buttons have accessible names
- [ ] Button vs link: buttons for actions, links for navigation

### Forms
- [ ] All inputs have associated `<label>`
- [ ] Required fields indicated (not just color)
- [ ] Error messages linked to inputs via `aria-describedby`
- [ ] Form validation announced to screen readers

### Dynamic Content
- [ ] `aria-live` regions for updates
- [ ] Modal focus management
- [ ] Loading states announced

---

## 📱 Touch & Mobile

- [ ] Touch targets minimum 44x44px
- [ ] Adequate spacing between targets (8px+)
- [ ] No hover-only functionality
- [ ] Pinch zoom not disabled
- [ ] Orientation not locked

---

## 🎬 Motion & Animation

### Reduced Motion Support
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

- [ ] No auto-playing video/audio
- [ ] Animations respect `prefers-reduced-motion`
- [ ] No flashing content (>3 flashes/sec)
- [ ] Parallax effects disabled with preference

---

## 📋 Content Requirements

- [ ] Language declared: `<html lang="en">`
- [ ] Page titles unique and descriptive
- [ ] Consistent navigation across pages
- [ ] Error identification clear
- [ ] Instructions don't rely solely on sensory characteristics

---

## ✅ Pre-Launch Checklist

### Automated Testing
- [ ] axe DevTools: 0 critical/serious issues
- [ ] WAVE: 0 errors
- [ ] Lighthouse Accessibility: 95+

### Manual Testing
- [ ] Keyboard-only navigation complete
- [ ] Screen reader test (NVDA or VoiceOver)
- [ ] 200% zoom functional
- [ ] High contrast mode usable

### Documentation
- [ ] Accessibility statement published
- [ ] Contact method for a11y issues provided
