# Design-System Styling

Universal styling rules for any project that uses a design-token system and a component library. (Distilled to the project-agnostic kernel — look up your own token names and component paths before applying.)

## No Hardcoded Colors

Never write hex (`#RRGGBB`), `rgb()`, or `rgba()` in component code. Always use semantic design tokens (CSS variables or token-backed utility classes).

**Before adding any color value:**

1. Search the stylesheet for an existing CSS variable with that value.
2. Search the design tokens for an existing semantic token.
3. If found → use `var(--token-name)` (style prop) or the matching utility class.
4. If not found → add a new CSS variable for **both** themes before using it.

**Exceptions** (inline literals OK): SVG primitives where CSS variables don't apply, and palette/token-definition files themselves.

## Dark Mode: Every Color Must Work in Both Themes

CSS variables switch with the theme automatically; hardcoded hex/rgba will **not** — this is the #1 source of dark-mode bugs. When you add a new color variable, always define it in **both** the light and dark scopes.

| Bad | Why it breaks |
| --- | --- |
| `rgba(...)` directly in a style prop | Won't switch with dark mode |
| Hex literal in `className` (`bg-[#...]`, `text-[#...]`) | Theme-unaware; bypasses semantic tokens |
| `shadow-[...]` arbitrary shadow | Bypasses the token system |

## Use Design-System Components, Not Raw HTML

**Forbidden raw elements** when a component exists: `<button>`, `<input>`, `<textarea>`, `<select>`, `<a>` (for button-like links). Before writing any interactive or form element, search the component directory for an existing one and use it. Raw HTML is allowed only when no matching component exists.

## Typography via Utility Classes

Never set `fontSize`, `fontFamily`, `lineHeight`, or `letterSpacing` directly via `style` or arbitrary classes. Use the design system's typography utility classes. Likewise use the design system's radius and spacing scales, not arbitrary values.

> When a design value has no exact token match, allow **one** arbitrary override alongside a design-system class (e.g. a typography class plus a `tracking-[...]` override). Never use fully arbitrary styles (`text-[14px]`, `bg-[#333]`).

## One Canonical Mapping per Value Domain

Mapping functions (score → color, value → label, status → icon) tend to get reimplemented across a codebase. Before writing one: search for an existing function over the same input domain; if it exists, import it; if it almost fits, extend it — don't fork it. A value with one canonical meaning should have one canonical mapping function.

## Check Before Defining / Creating

- **Shared constants**: before defining a value that looks shareable (a class string, animation string, layout offset, color), grep the codebase — if it already exists as a named constant, import it.
- **Shared components**: before creating a new UI element (avatar, toggle, sparkline, skeleton, table primitive), search the shared component directory — reuse or extend rather than building a parallel implementation.

## Inline Styles vs Utility Classes

| Situation | Use |
| --- | --- |
| Static styling | Utility class (design-system atomic utilities) |
| Dynamic value computed at runtime | `style` prop |
| Typography (font / size / spacing) | Utility class — never `style` |
| Animation string | Imported named constant, not an inline literal |
