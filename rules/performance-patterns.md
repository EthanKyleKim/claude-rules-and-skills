# Performance Patterns

Rules for keeping the app at 60fps, especially in animation- and virtualization-heavy paths. Distilled from real incidents on an animation- and virtualization-heavy screen (idle 30fps, scroll 40fps on a high-end mobile device).

## Paint vs Compositor — Pick the Right Property to Animate

The browser pipeline runs **style → layout → paint → composite**. Properties differ in which stages they trigger when animated:

| Property                         | Cost per frame              |
| -------------------------------- | --------------------------- |
| `opacity`, `transform`, `filter` | Composite only (cheap, GPU) |
| `background`, `background-color` | Paint (CPU/GPU, per frame)  |
| `box-shadow`, `border-color`     | Paint                       |
| `top/left/width/height`          | Layout + paint              |

**Rule**: animate compositor-only properties. If you must animate a visual that requires a paint property, do not interpolate the property — instead, **layer two static visuals and crossfade their opacity**.

### Static-layer crossfade pattern

```css
/* ❌ Paint per frame — interpolates box-shadow on every tick */
@keyframes glow {
    0%,
    100% {
        box-shadow: 0 0 6px 2px...;
    }
    50% {
        box-shadow: 0 0 12px 4px...;
    }
}

/* ✅ Static shadow on ::before, animate opacity only — compositor-only */
.glow {
    position: relative;
}
.glow::before {
    content: '';
    position: absolute;
    inset: 0;
    box-shadow: 0 0 6px 2px...; /* computed once */
    animation: fade 2s ease-in-out infinite;
    pointer-events: none;
}
@keyframes fade {
    0%,
    100% {
        opacity: 1;
    }
    50% {
        opacity: 0;
    }
}
```

Same pattern applies to `background`-driven hover intensity (use two stacked gradient layers + opacity crossfade), border color transitions (overlay border), etc.

## Re-render ≠ Paint — Be Specific About Which Cost You're Avoiding

Optimization comments often say "no re-render". That only addresses React reconciliation cost. **Paint cost is a separate axis** — a row that does not re-render can still trigger many concurrent paint transitions on hover. When commenting an optimization, name the axis:

> CSS variable swap so **no re-render** — but `transition-[background]` still triggers paint each frame during the 200ms transition.

A comment that says only "no re-render" while a paint-heavy transition is in play is misleading future readers.

## Virtualized List Hot Path

A virtualized row that lives inside `.map()` over ~20+ items is invoked many times per scroll commit (mount + unmount on overscan crossings). Anything paid per row compounds.

### Hoist hooks out of the row

Any hook called inside the row is paid N × M times (N rows × M hooks) on each mount cycle. Hoist to the parent and pass the result down as a prop.

```tsx
// ❌ Per-row hook subscription
const Row = (props) => {
    const { t } = useTranslation();        // × N rows
    const isMobile = useIsMobile();        // × N rows
    ...
};

// ✅ Hoisted to parent, threaded via props
const Body = () => {
    const { t } = useTranslation();
    const isMobile = useIsMobile();
    const i18n = useMemo(() => ({ tooltip: t('...') }), [t]);
    return rows.map(r => <Row {...r} i18n={i18n} isMobile={isMobile} />);
};
```

### Conditional heavy wrappers (Framer Motion etc.)

Reconciliation-heavy wrappers should branch — apply only to items that animate:

```tsx
{hasVolatility ? (
    <motion.div animate={...}>{children}</motion.div>
) : (
    <div>{children}</div>      // plain div — no Framer reconciliation
)}
```

The majority of rows usually don't need the wrapper. Pay the cost only where it's visible.

### CSS containment on the row container

`contain: layout style paint` on a virtualized row root prevents the row's own updates (price flash, hover overlay, micro state) from triggering layout/paint recalc on sibling rows. Apply at the row root, not at the table — the table itself is the boundary that needs reflow.

```tsx
<tr className="... [contain:layout_style_paint]">
```

## Optimization Decision Order

When perf work is needed, prefer cheaper interventions first:

1. **Switch property axis** — paint property → compositor property (opacity crossfade)
2. **Hoist work out of hot path** — hooks, expensive memos, derived state to parent
3. **Conditional rendering of heavy wrappers** — Framer Motion, Tooltip, Portal, etc.
4. **CSS containment / will-change** — isolate paint regions

Apply the cheapest, most-targeted cut that solves the observed problem. Do not stack five optimizations when one removes the cause. **Measure each cut independently** — an A/B test on a real device is the only signal that justifies the added complexity. Optimizations that look reasonable in theory but don't move the FPS needle should be reverted rather than kept "just in case".
