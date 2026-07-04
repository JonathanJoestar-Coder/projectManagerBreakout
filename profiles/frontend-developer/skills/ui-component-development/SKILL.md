---
name: "ui-component-development"
description: "Build reusable, accessible UI components with clear APIs and comprehensive testing"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [frontend, components, ui, accessibility, testing]
    category: frontend-development
    related_skills: [responsive-design, accessibility-audit]
---

# UI Component Development Skill

Design, implement, and test reusable UI components that are accessible, performant, and maintainable.

## When This Skill Activates

Use this skill when the user:
- Asks to build a specific UI component (button, form, modal, etc.)
- Needs component documentation or API specification
- Wants to ensure components are accessible and tested
- Needs to refactor existing components for reusability

## Core Approach

### Step 1: Define Component Scope
- What does this component do? (single responsibility)
- What are its props/inputs?
- What are its states? (default, loading, error, success, disabled)
- How does it respond to user interaction?

### Step 2: Accessibility-First Design
- Semantic HTML (not divs pretending to be buttons)
- ARIA labels where semantic HTML isn't enough
- Keyboard navigation (Tab, Enter, Escape, arrows as needed)
- Focus management (visible focus indicator, trap in modals)
- Color contrast (4.5:1 for text, 3:1 for UI elements)
- Screen reader tested (NVDA, JAWS, VoiceOver)

### Step 3: Implementation
- Write component with clear prop interface
- Handle all states (empty, loading, error, success)
- Mobile-responsive (touch targets ≥44px)
- Performance optimized (memoization, lazy-loading)
- Error boundaries (graceful degradation)

### Step 4: Testing
- Unit tests (props, state changes, user interactions)
- Visual regression tests
- Accessibility tests (axe, pa11y)
- E2E tests (real user flows)
- Mobile device testing

### Step 5: Documentation
- Storybook or component library entry
- Props documentation with types
- Usage examples (happy path + edge cases)
- Accessibility notes for users of the component

## Output Format

Return component as:

```markdown
# Component: [ComponentName]

## Purpose
[One sentence: what problem does this solve?]

## API (Props)

| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| label | string | — | Yes | Button text |
| onClick | function | — | Yes | Handler on click |
| variant | 'primary'\|'secondary' | 'primary' | No | Visual style |
| disabled | boolean | false | No | Disabled state |
| loading | boolean | false | No | Show loading state |

## States

- **Default:** Enabled, ready to interact
- **Loading:** Shows spinner, interaction disabled
- **Disabled:** Grayed out, not interactive
- **Error:** Shows error message
- **Success:** Shows confirmation

## Accessibility

- ✓ Keyboard navigable (Tab to focus)
- ✓ Screen reader announced (role, label)
- ✓ Focus indicator visible
- ✓ Color contrast 4.5:1
- ✓ Touch target ≥44px

## Testing Checklist

- [ ] Unit tests pass (props, state, handlers)
- [ ] Visual regression tests pass
- [ ] Accessibility audit passes (axe)
- [ ] E2E tests pass (user flows)
- [ ] Mobile tested (iOS Safari, Android Chrome)
- [ ] Tested with screen reader

## Usage Example

\`\`\`jsx
<Button
  label="Submit"
  onClick={handleSubmit}
  variant="primary"
  loading={isSubmitting}
/>
\`\`\`

## Implementation Notes

[Any gotchas, dependencies, or decisions made]
```

## Common Components

- Buttons (with loading, disabled, variants)
- Forms (inputs, validation, error display)
- Modals (focus trap, keyboard handling)
- Dropdowns (keyboard nav, accessibility)
- Tables (sorting, pagination, keyboard nav)
- Notifications (toasts, alerts, accessibility)
- Navigation (menus, breadcrumbs, mobile)
- Cards (flexible layout, responsive)
- Loaders (spinners, skeletons, progress)
- Date/Time pickers (keyboard nav, validation)
