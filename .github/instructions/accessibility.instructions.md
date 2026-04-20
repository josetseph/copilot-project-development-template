---
applyTo: "**/*.{tsx,jsx,html,vue,svelte}"
---

## Accessibility Standards

Accessibility is not a feature — it is a baseline requirement. All frontend code must meet **WCAG 2.1 Level AA** as a minimum. These rules apply whenever writing or reviewing HTML, JSX, Vue, or Svelte components.

### Semantic HTML first

Use the correct HTML element for the job. Native elements have built-in accessibility semantics — do not override them with ARIA when the right element exists.

```html
<!-- WRONG — div with click handler, no keyboard access, no role -->
<div onClick="{handleSubmit}">Submit</div>

<!-- CORRECT — button is keyboard-accessible and announces as a button -->
<button onClick="{handleSubmit}">Submit</button>
```

Use landmark elements to structure the page:

| Element     | Purpose                             |
| ----------- | ----------------------------------- |
| `<header>`  | Page or section header              |
| `<nav>`     | Navigation links                    |
| `<main>`    | Primary content (only one per page) |
| `<aside>`   | Supplementary content               |
| `<footer>`  | Page or section footer              |
| `<section>` | Thematic grouping with a heading    |
| `<article>` | Self-contained content              |

Use heading levels (`<h1>`–`<h6>`) to create a logical document outline. Never skip levels (e.g. `<h1>` → `<h3>`). Never use headings just for visual size — use CSS instead.

### Images and icons

Every `<img>` must have an `alt` attribute:

```html
<!-- Informative image — describe what it conveys -->
<img src="chart.png" alt="Bar chart showing Q1 revenue up 12% year-over-year" />

<!-- Decorative image — empty alt hides it from screen readers -->
<img src="decorative-divider.svg" alt="" role="presentation" />

<!-- WRONG — missing alt entirely -->
<img src="logo.png" />
```

Icon-only buttons must have an accessible label:

```html
<!-- CORRECT — aria-label describes the action -->
<button aria-label="Close dialog">
  <CloseIcon aria-hidden="true" />
</button>
```

### Colour and contrast

- **Normal text** (< 18pt / 14pt bold): minimum contrast ratio of **4.5:1**
- **Large text** (≥ 18pt / 14pt bold): minimum contrast ratio of **3:1**
- **UI components and focus indicators**: minimum contrast ratio of **3:1** against adjacent colours
- Never convey information through colour alone — pair with text, icon, or pattern

Use a contrast checker (axe DevTools, Colour Contrast Analyser) before finalising any colour choice.

### Keyboard navigation

Every interactive element must be reachable and operable using the keyboard alone.

```css
/* WRONG — removes focus indicator with no replacement */
*:focus {
  outline: none;
}

/* CORRECT — replaces default with a visible custom indicator */
*:focus-visible {
  outline: 2px solid #0066cc;
  outline-offset: 2px;
}
```

Rules:

- Tab order must follow the visual reading order — do not use `tabindex` values greater than `0`
- Use `tabindex="0"` to make a non-interactive element focusable only when there is no appropriate HTML element
- Use `tabindex="-1"` to make an element programmatically focusable (e.g. focus management in modals)
- Modal dialogs must trap focus — when open, Tab must not leave the modal

### ARIA

Use ARIA sparingly. Native HTML elements are preferred in all cases.

```html
<!-- WRONG — redundant role on a native button -->
<button role="button">Click me</button>

<!-- CORRECT — no role needed -->
<button>Click me</button>

<!-- CORRECT — ARIA needed because there is no native element -->
<div role="tablist" aria-label="Account settings">
  <button role="tab" aria-selected="true" aria-controls="panel-1">
    Profile
  </button>
</div>
```

Rules:

- Never use `role="presentation"` or `aria-hidden="true"` on focusable elements
- `aria-label` and `aria-labelledby` must not be empty strings
- Dynamic content changes must be announced with `aria-live` regions where appropriate
- Follow the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) for complex widgets (menus, comboboxes, dialogs)

### Forms

Every form input must have an associated label. Placeholder text is not a label.

```html
<!-- WRONG — placeholder is not a label; it disappears on input -->
<input type="email" placeholder="Enter your email" />

<!-- CORRECT — label is always visible -->
<label for="email">Email address</label>
<input type="email" id="email" />

<!-- CORRECT — visually hidden label for icon-only search fields -->
<label for="search" class="sr-only">Search</label>
<input type="search" id="search" />
```

Error messages must be programmatically associated with their field:

```html
<label for="email">Email address</label>
<input
  type="email"
  id="email"
  aria-describedby="email-error"
  aria-invalid="true"
/>
<span id="email-error" role="alert">Must be a valid email address</span>
```

### Motion and animation

Respect the user's motion preference:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Never auto-play animations that last more than 5 seconds without providing a pause control.

### Testing

Automated tools catch approximately 30% of accessibility issues. Manual testing is required.

1. **Automated**: run axe-core (via axe DevTools browser extension or `@axe-core/react`, `jest-axe`, `vitest-axe`) on every component and page
2. **Keyboard walkthrough**: tab through every interactive flow without using a mouse
3. **Screen reader smoke test**: test primary user journeys with VoiceOver (macOS/iOS) or NVDA (Windows)

Include accessibility checks in the component test suite:

```ts
import { axe } from 'jest-axe'

it('has no accessibility violations', async () => {
  const { container } = render(<MyComponent />)
  expect(await axe(container)).toHaveNoViolations()
})
```

### Rules

- **WCAG 2.1 AA is the minimum** — not a stretch goal
- **No `outline: none` without a visible replacement** — keyboard users must always see where focus is
- **Every image needs `alt`** — empty string is valid for decorative images; missing is not
- **Placeholder is not a label** — every input needs a `<label>`
- **Never convey meaning through colour alone**
- **Test with a keyboard and a screen reader before shipping any UI feature**
