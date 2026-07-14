# React Enterprise Design System

This document defines the rules, conventions, and token usage for this project's design system. Every contributor should follow these rules to keep the codebase consistent.

---

## 1. Folder Structure Convention

Every reusable UI component lives in its own folder under `components/ui/`, following a strict one-folder-per-component pattern:

```
components/
  ui/
    Button/
      Button.tsx
      Button.module.css
      Button.types.ts
      index.ts
    Input/
      Input.tsx
      Input.module.css
      Input.types.ts
      index.ts
```

**Rules:**
- Never place multiple components' files directly inside `ui/` — each gets its own folder.
- `index.ts` re-exports the component and its types, so imports stay clean:
  ```ts
  export { default } from './Button';
  export * from './Button.types';
  ```
- Usage: `import Button, { ButtonProps } from '@/components/ui/Button';`
- Keep `components/ui/` for generic, reusable, "dumb" components only (Button, Input, Modal, Card, Badge). Feature-specific components (e.g. `UserProfileCard`, `InvoiceTable`) belong in `components/features/` or inside the relevant `pages/` folder — never in `ui/`.

---

## 2. Core Rule: No Hardcoded Values

**Never write a raw px, rem, hex color, or shadow value directly inside a component's `.module.css` file.**

Always reference a token defined in `styles/token.css`.

```css
/* ❌ Wrong */
.card {
  padding: 16px;
  color: #0f172a;
  border-radius: 6px;
}

/* ✅ Correct */
.card {
  padding: var(--space-4);
  color: var(--color-text-primary);
  border-radius: var(--radius-md);
}
```

If a value you need doesn't exist yet as a token, add it to `token.css` first — don't hardcode it locally.

---

## 3. Color Tokens

### Brand Colors
| Variable | Use For |
|---|---|
| `--color-primary` | Primary buttons, active links, main brand actions |
| `--color-primary-hover` | Hover state of primary elements |
| `--color-primary-active` | Active/pressed state of primary elements |
| `--color-secondary` | Secondary/less important buttons, neutral UI blocks |

### Status / Feedback Colors
| Variable | Use For |
|---|---|
| `--color-danger` | Delete/destructive actions, error states |
| `--color-success` | Success messages, confirmations, completed states |
| `--color-warning` | Caution states, unsaved changes, pending warnings |
| `--color-info` | Informational banners/messages |

### Text Colors
| Variable | Use For |
|---|---|
| `--color-text-primary` | Headings, main body text, primary readable content |
| `--color-text-secondary` | Captions, timestamps, helper text, less important info |
| `--color-text-disabled` | Text inside disabled buttons/inputs |
| `--color-text-inverse` | White text on dark/colored backgrounds (e.g. inside a primary button) |
| `--color-text-link` | Clickable inline text links |

**Rule of thumb:** if it's core content the user should read → `--color-text-primary`. If it's supporting/meta info → `--color-text-secondary`. Don't introduce more text colors than these two for hierarchy — use font-size/weight instead.

### Background Colors
| Variable | Use For |
|---|---|
| `--color-bg-primary` | Main page/app background |
| `--color-bg-secondary` | Sidebars, alternating table rows, subtle section separation |
| `--color-bg-elevated` | Cards, modals, dropdowns — floating surfaces (pairs with a shadow) |
| `--color-bg-disabled` | Background of disabled buttons/inputs |
| `--color-bg-overlay` | Semi-transparent dark backdrop behind modals |

### Border Colors
| Variable | Use For |
|---|---|
| `--color-border` | Default borders — inputs, cards, containers |
| `--color-border-light` | Subtle dividers, table row separators |
| `--color-border-focus` | Active/focused input border (on `:focus`) |
| `--color-border-danger` | Invalid/error form field border |

---

## 4. Spacing Scale

Base unit: 4px. **Kept in `px` intentionally** (not `rem`) — spacing is about visual rhythm, not text scaling.

| Variable | Value | Use For |
|---|---|---|
| `--space-1` | 4px | Icon-to-text gaps, tight spacing |
| `--space-2` | 8px | Compact button padding |
| `--space-3` | 12px | Input field padding |
| `--space-4` | 16px | Default spacing — most common value |
| `--space-5` | 20px | Medium section spacing |
| `--space-6` | 24px | Spacing between form groups / cards |
| `--space-8` | 32px | Spacing between major sections |
| `--space-10` | 40px | Large section gaps |
| `--space-12` | 48px | Page-level spacing |
| `--space-16` | 64px | Hero sections, big vertical gaps |

---

## 5. Typography

### Font Size — `rem`-based
Root uses the **62.5% trick**: `html { font-size: 62.5%; }` makes `1rem = 10px` (relative to the user's browser default, so accessibility/zoom settings are respected). Conversion: `px ÷ 10 = rem`.

| Variable | Value | Pixels | Use For |
|---|---|---|---|
| `--font-size-xs` | 1.2rem | 12px | Tiny labels, badges |
| `--font-size-sm` | 1.4rem | 14px | Helper text, captions |
| `--font-size-md` | 1.6rem | 16px | Default body text |
| `--font-size-lg` | 1.8rem | 18px | Subheadings |
| `--font-size-xl` | 2.4rem | 24px | Section headings |
| `--font-size-2xl` | 3.2rem | 32px | Page titles |
| `--font-size-3xl` | 4rem | 40px | Hero titles |

### Font Weight
| Variable | Value | Use For |
|---|---|---|
| `--font-weight-regular` | 400 | Normal body text |
| `--font-weight-medium` | 500 | Labels, button text, slight emphasis |
| `--font-weight-semibold` | 600 | Subheadings |
| `--font-weight-bold` | 700 | Headings, strong emphasis |

### Line Height
| Variable | Value | Use For |
|---|---|---|
| `--line-height-tight` | 1.2 | Headings (short text, compact look) |
| `--line-height-normal` | 1.5 | Body paragraphs, UI text (default) |
| `--line-height-loose` | 1.8 | Long-form article/blog content |

### Font Family
| Variable | Use For |
|---|---|
| `--font-family-base` | Default font for all UI text |
| `--font-family-mono` | Code snippets, technical/numeric displays |

---

## 6. Border Radius

| Variable | Value | Use For |
|---|---|---|
| `--radius-sm` | 4px | Badges, tags, checkboxes |
| `--radius-md` | 6px | Buttons, inputs, cards (default) |
| `--radius-lg` | 10px | Modals, large cards |
| `--radius-xl` | 16px | Large containers, hero cards |
| `--radius-full` | 9999px | Avatars, pill-shaped buttons |

---

## 7. Shadows (Elevation)

| Variable | Use For |
|---|---|
| `--shadow-sm` | Cards resting on the page |
| `--shadow-md` | Dropdowns, popovers |
| `--shadow-lg` | Modals, dialogs |
| `--shadow-xl` | Large floating panels |

Rule: the more "elevated"/on-top an element should feel, the bigger/darker the shadow.

---

## 8. Transitions

| Variable | Value | Use For |
|---|---|---|
| `--transition-fast` | 0.15s ease | Hover states, button color change |
| `--transition-normal` | 0.25s ease | Dropdown open/close, tooltip appearance |
| `--transition-slow` | 0.4s ease | Modal fade-in, page transitions |

---

## 9. Z-Index Scale

| Variable | Value | Use For |
|---|---|---|
| `--z-dropdown` | 100 | Dropdown menus |
| `--z-sticky` | 200 | Sticky headers/navbars |
| `--z-modal-backdrop` | 300 | Dark overlay behind a modal |
| `--z-modal` | 310 | The modal box itself (must be above its backdrop) |
| `--z-toast` | 400 | Notification popups (above modals) |
| `--z-tooltip` | 500 | Tooltips (always on top) |

Never use arbitrary z-index values (e.g. `z-index: 9999`) outside this scale.

---

## 10. Breakpoints

**Reference only** — cannot be used directly as `var()` inside `@media` queries in plain CSS. Hardcode the matching px value in the media query itself.

| Variable | Value | Use For |
|---|---|---|
| `--breakpoint-xs` | 320px | Smallest phones (reference only) |
| `--breakpoint-sm` | 640px | Mobile → tablet boundary |
| `--breakpoint-md` | 768px | Tablet |
| `--breakpoint-lg` | 1024px | Small laptop/desktop |
| `--breakpoint-xl` | 1280px | Desktop |
| `--breakpoint-2xl` | 1536px | Large desktops, wide monitors |

```css
/* ❌ Does not work */
@media (min-width: var(--breakpoint-md)) { }

/* ✅ Correct — hardcode the px value, matching the token's documented value */
@media (min-width: 768px) { }
```

---

## 11. Dark Theme

Activated by adding `data-theme="dark"` to the `<html>` element. Overrides live in `token.css` under `[data-theme='dark']` and only redefine background/text/border tokens — component CSS never needs to change since it always references the token variable, not a hardcoded color.

---

## 12. `base.css` Rules

- Universal box-sizing reset (`box-sizing: border-box`, zero margin/padding) applied to all elements.
- `html { font-size: 62.5%; }` sets the rem baseline (see Typography section above).
- `body` sets the actual base font-size (`var(--font-size-md)`), font-family, line-height, text color, and background — always via tokens, never hardcoded.
- Import order matters: `token.css` must be imported **before** `base.css` in `main.tsx`, since `base.css` depends on token variables.

```tsx
// main.tsx
import './styles/token.css';
import './styles/base.css';
```

---

## 13. General Rules Checklist

Before committing any component CSS, check:
- [ ] No hardcoded px/rem/hex values — everything references a token.
- [ ] Component lives in its own folder under `components/ui/` with `index.ts` barrel export.
- [ ] Text color follows the 2-tier rule (`primary` for core content, `secondary` for supporting info).
- [ ] Elevated surfaces (cards, modals, dropdowns) use `--color-bg-elevated` + an appropriate `--shadow-*`.
- [ ] Z-index values only come from the defined scale, never arbitrary numbers.
- [ ] New values needed but missing from `token.css`? Add them there first, not inline.