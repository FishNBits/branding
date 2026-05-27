# Motion Language

Motion is not decoration in the FNB system. It communicates the brand's character — the stability of the A-Side and the aliveness of the B-Side. Every motion choice should reinforce one of these two states.

---

## Core Principle

> Motion should feel intentional, not decorative.

Every animated element should communicate something about the brand. Motion for its own sake — spinning, bouncing, flashing — conflicts with the quiet confidence central to FNB's identity.

---

## A-Side Motion: Stable

**Motion state:** Stable
**Character:** Subtle movement. Quiet intelligence. Always in control. Always in motion — but never restless.

A-Side motion is purposeful and directional. Elements move because they're transitioning to a new state, not because they're performing. The movement communicates precision and control.

### Properties

| Property | Value |
|----------|-------|
| Easing | `cubic-bezier(0.25, 0, 0, 1)` — ease-out |
| Duration range | 200ms–400ms |
| Character | Clean, directional, purposeful |

### CSS Tokens — A-Side

```css
--ease-a: cubic-bezier(0.25, 0, 0, 1);
--duration-fast: 200ms;
--duration-med:  350ms;

/* Standard transition */
transition: all var(--duration-med) var(--ease-a);

/* Hover states */
transform: translateY(-2px);
opacity: 0.85;
```

### A-Side Motion Examples

**Page transitions:** Fade in over 300ms. No slide, no scale. Just presence appearing.

**Hover states:** `translateY(-2px)` with 200ms ease-out. Subtle lift — enough to signal interactivity, not enough to draw attention to itself.

**Content reveal:** Elements appear on scroll with `opacity 0 → 1` and `translateY(24px → 0)` over 500ms. Once revealed, they don't move again.

**Color transitions:** All color state changes (mode switch, hover, focus) use 200–400ms transitions. Never instant, never slow.

---

## B-Side Motion: Drifting, Environmental

**Motion state:** Drifting, environmental
**Character:** Movement that breathes. Traces that connect invisible worlds. The environment is alive — not performing.

B-Side motion is ambient and continuous. It exists in the background, creating the sense that the space FNB occupies is living and in motion. It is never chaotic — wonder without chaos is the mandate.

### Properties

| Property | Value |
|----------|-------|
| Easing | `cubic-bezier(0.45, 0, 0.55, 1)` — ease-in-out |
| Duration range | 800ms–4000ms |
| Character | Flowing, organic, continuous, ambient |

### CSS Tokens — B-Side

```css
--ease-b: cubic-bezier(0.45, 0, 0.55, 1);
--duration-slow:    1200ms;
--duration-ambient: 3000ms;

/* Ambient drift */
@keyframes drift {
  0%   { transform: translateY(0) rotate(0deg); opacity: 0.6; }
  50%  { transform: translateY(-16px) rotate(1.5deg); opacity: 0.9; }
  100% { transform: translateY(0) rotate(0deg); opacity: 0.6; }
}

animation: drift 4s ease-in-out infinite alternate;

/* Slow fade pulse */
@keyframes pulse-glow {
  0%   { opacity: 0.3; }
  50%  { opacity: 0.7; }
  100% { opacity: 0.3; }
}

animation: pulse-glow 3s ease-in-out infinite;
```

### B-Side Motion Examples

**Wave canvas:** Multiple layered sine wave traces drift across the canvas at different frequencies and speeds. Colors: Lavender, Iris, Azure. Opacity: 0.15–0.35. The effect is atmospheric — it feels like the background breathes.

**Particle system:** Small luminous particles (`radius: 0.3–2px`, opacity `0.05–0.4`) drift slowly across the canvas. Horizontal velocity `±0.25px/frame`, vertical `±0.18px/frame`.

**Element entrance (B-Side):** Elements drift in from a slight offset — `translateY(32px) → 0` over 1000ms with `ease-in-out`. Slightly slower and more organic than A-Side.

**Hover glow:** On interaction, an ambient glow expands radially from the element. Duration 400ms, easing ease-out. Color matches the nearest B-Side accent (`rgba(167,139,250,0.3)` for Lavender glow).

---

## What to Avoid

| Pattern | Why |
|---------|-----|
| Spinning or rotating logos | Contradicts the stability of the mark — undermines trust |
| Bounce easing | Feels playful/childish — conflicts with quiet confidence |
| Flash or strobe effects | Conflicts with the smooth, continuous nature of B-Side motion |
| Rapid sequences under 100ms | Too fast to register — reads as a glitch, not intent |
| Parallax at aggressive speeds | Creates disorientation — wonder requires legibility |
| Looping motion that demands attention | B-Side ambient motion should recede, not attract |

---

## Motion & Accessibility

- Respect `prefers-reduced-motion` — provide static fallbacks for all ambient animations
- Never use motion as the only signal for state changes (hover, focus, active)
- Keep B-Side ambient animations outside of focus areas so they don't interfere with reading

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Further Reading

- [Identity System](./identity.md) — A-Side vs B-Side context
- [Color System](./colors.md) — motion uses color tokens for glow and trace colors
