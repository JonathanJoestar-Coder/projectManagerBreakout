---
name: "responsive-design"
description: "Design and implement responsive layouts that work across all device sizes and orientations"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [frontend, responsive, mobile, design, layout]
    category: frontend-development
---

# Responsive Design Skill

Create layouts that adapt fluidly from mobile (320px) through desktop (1920px+) with performance and accessibility intact.

## When This Skill Activates

Use this skill when the user:
- Needs a layout to work on mobile, tablet, and desktop
- Asks to optimize for specific device sizes
- Wants to test responsiveness across breakpoints
- Needs guidance on mobile-first design approach

## Core Approach

### Mobile-First Strategy
1. Design and build for mobile first (smallest screen)
2. Use media queries to enhance for larger screens
3. Test at key breakpoints: 320px, 480px, 768px, 1024px, 1440px, 1920px

### Layout Patterns
- Flexbox for linear layouts (nav, cards, forms)
- CSS Grid for complex 2D layouts (dashboards, galleries)
- Containers and relative sizing (not fixed pixel widths)
- Fluid typography (scales with viewport)

### Performance
- Lazy-load images (native `loading="lazy"` or Intersection Observer)
- Responsive images (srcset for different densities)
- Mobile bundle optimization (defer non-critical JS)
- Minimize layout thrashing (batch DOM changes)

### Testing Checklist

- [ ] Works on actual mobile devices (not just Chrome mobile emulation)
- [ ] Touch targets ≥44px on mobile
- [ ] No horizontal scroll on mobile
- [ ] Readable text without zoom
- [ ] Tested on iOS Safari, Android Chrome
- [ ] Performance: LCP <2.5s, FID <100ms, CLS <0.1 on 4G

### Output

Document responsive implementation as:

```markdown
# Responsive Implementation: [ComponentName]

## Breakpoints
- Mobile: 320px-480px
- Tablet: 481px-768px
- Desktop: 769px-1024px
- Wide: 1025px+

## Layout Strategy
[Describe how layout changes at each breakpoint]

## Media Queries
\`\`\`css
/* Mobile-first base styles */
.container {
  display: flex;
  flex-direction: column;
}

/* Tablet and up: side-by-side */
@media (min-width: 768px) {
  .container {
    flex-direction: row;
  }
}

/* Desktop: wider gutters */
@media (min-width: 1024px) {
  .container {
    gap: 2rem;
  }
}
\`\`\`

## Image Strategy
- Mobile: 1x density, smaller dimensions
- Tablet: 2x density, medium dimensions
- Desktop: 2x density, full dimensions

## Testing Results
- [Device]: [Results]
```
