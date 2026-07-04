---
name: "accessibility-audit"
description: "Audit UIs for WCAG 2.1 compliance; identify and fix accessibility issues"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [frontend, accessibility, wcag, testing, audit]
    category: frontend-development
---

# Accessibility Audit Skill

Systematically audit user interfaces against WCAG 2.1 AA standards. Identify issues and provide fixes.

## When This Skill Activates

Use this skill when the user:
- Asks to audit a component or page for accessibility
- Wants to meet WCAG 2.1 AA compliance
- Needs guidance on fixing specific accessibility issues
- Wants accessibility testing in the pipeline

## WCAG 2.1 Quick Reference

### Perceivable
- **Text alternatives:** Images have alt text
- **Captions & audio descriptions:** Video/audio captioned
- **Adaptable:** Content reflows at 200% zoom
- **Distinguishable:** Color contrast ≥4.5:1 for normal text, ≥3:1 for large text

### Operable
- **Keyboard accessible:** All interactive elements keyboard navigable
- **No keyboard traps:** Focus can move to/from all elements
- **Pause/stop controls:** Autoplay content can be paused
- **No seizure risk:** No flashing >3 times/sec

### Understandable
- **Readable language:** Page language identified, uncommon words defined
- **Predictable:** Navigation consistent, no unexpected context changes
- **Input assistance:** Form errors identified clearly, labels present

### Robust
- **Compatible:** Valid HTML, ARIA used correctly
- **Works with assistive tech:** Screen readers, speech recognition, etc.

## Audit Process

### Step 1: Automated Testing
```bash
# Using axe DevTools
axe scan [URL]
# Generates report of issues
```

### Step 2: Manual Testing

**Keyboard Navigation:**
- Tab through all interactive elements
- Can reach everything? Can leave everything?
- Logical tab order?

**Screen Reader:**
- NVDA (Windows), JAWS (Windows), VoiceOver (Mac/iOS)
- Test: Can a screen reader user understand the page?
- Role, name, state of each interactive element clear?

**Color Contrast:**
- Use WebAIM contrast checker
- Text: 4.5:1 normal, 3:1 large
- UI components: 3:1 for boundaries

**Zoom & Reflow:**
- Test at 200% zoom
- Does text reflow or do you need horizontal scroll?
- Is spacing maintained?

### Step 3: Document Findings

Report as:

```markdown
# Accessibility Audit: [Component/Page]

## Summary
- WCAG 2.1 Level: [A/AA/AAA]
- Total Issues: [N]
- Critical: [N] | Major: [N] | Minor: [N]

## Critical Issues (MUST FIX)

### Issue 1: Missing alt text on images
**Impact:** Screen reader users can't understand image content
**Fix:** Add alt="[description]" to all img tags

### Issue 2: Color contrast too low
**Impact:** Low-vision users can't read text
**Current:** 3:1 (fail)
**Required:** 4.5:1
**Fix:** Darken text or lighten background

## Major Issues (SHOULD FIX)

### Issue 3: Form labels not associated with inputs
**Impact:** Screen reader announces unlabeled fields
**Fix:** Use <label for="fieldId"> linked to input id

## Minor Issues (NICE TO FIX)

### Issue 4: Focus indicator not visible
**Impact:** Keyboard users can't see where focus is
**Fix:** Add :focus-visible with clear indicator

## Testing Results

- [x] Keyboard navigation
- [x] Screen reader (NVDA)
- [x] Color contrast
- [x] Zoom & reflow
- [x] Form validation

## Remediation Priority

1. Fix critical issues before launch
2. Address major issues within 1 sprint
3. Plan minor improvements in backlog
```

### Step 4: Remediation

Provide code fixes with explanations:

```html
<!-- BEFORE: No accessibility -->
<div onclick="handleClick()">Click me</div>

<!-- AFTER: Accessible -->
<button onclick="handleClick()">Click me</button>
```

```html
<!-- BEFORE: No alt text -->
<img src="chart.png">

<!-- AFTER: Descriptive alt -->
<img src="chart.png" alt="Revenue by quarter, Q1 $50K, Q2 $75K, Q3 $100K">
```

```html
<!-- BEFORE: Label not associated -->
<label>Email</label>
<input type="email">

<!-- AFTER: Label linked -->
<label for="email">Email</label>
<input type="email" id="email">
```

## Common Issues & Fixes

| Issue | WCAG | Fix |
|-------|------|-----|
| Missing alt text | 1.1.1 | Add alt attribute with description |
| Poor color contrast | 1.4.3 | Increase contrast to 4.5:1 |
| Keyboard not accessible | 2.1.1 | Make all interactive elements keyboard operable |
| No focus indicator | 2.4.7 | Add visible :focus-visible style |
| Form labels missing | 1.3.1 | Associate labels with inputs via `for` |
| Unlabeled buttons/icons | 4.1.2 | Add aria-label or visible text |
| Heading hierarchy broken | 1.3.1 | Use h1, h2, h3... in order |
| Link text not descriptive | 2.4.4 | Change "Click here" to "Download report" |
| Modal doesn't trap focus | 2.4.3 | Trap focus within modal, restore after close |
| Video without captions | 1.2.2 | Add captions/transcripts |

## Continuous Accessibility

- Add accessibility checks to CI/CD (axe, pa11y)
- Test with actual screen readers regularly
- Train team on accessible development
- Include accessibility in definition of done
