# Typography

FNB uses a two-family type system built around geometric, rounded letterforms that balance authority with warmth.

---

## Type Families

### Primary: DM Sans

The primary typeface for all FNB communications.

- **Source:** [Google Fonts — DM Sans](https://fonts.google.com/specimen/DM+Sans)
- **Classification:** Geometric sans-serif with rounded terminals
- **Character:** Spacious, open, approachable — structure without coldness

DM Sans was selected because its rounded geometric character matches the FNB brand balance exactly: it reads as confident and precise, but the rounded terminals and generous proportions introduce warmth. It avoids the coldness of a purely constructed geometric sans (like Futura) and the informality of a humanist sans.

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap');

font-family: 'DM Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Mono: DM Mono

Used exclusively for technical, data-driven, and code content.

- **Source:** [Google Fonts — DM Mono](https://fonts.google.com/specimen/DM+Mono)
- **Usage:** Code blocks, data displays, version numbers, system labels, JSON output
- **Never use for:** Body copy, headlines, marketing content

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&display=swap');

font-family: 'DM Mono', 'Courier New', Courier, monospace;
```

---

## Type Scale

| Role | Family | Weight | Size | Tracking | Usage |
|------|--------|--------|------|---------|-------|
| Display | DM Sans | 300 Light | clamp(72px, 12vw, 160px) | 0.08em | Logo mark, hero letterforms |
| H1 | DM Sans | 300 Light | clamp(40px, 6vw, 64px) | 0.04em | Page and section titles |
| H2 | DM Sans | 400 Regular | clamp(28px, 4vw, 44px) | 0.02em | Subsection headings |
| H3 | DM Sans | 400 Regular | clamp(20px, 2.5vw, 28px) | 0.01em | Card headings, feature titles |
| Body | DM Sans | 400 Regular | 16–18px | 0 | All body copy |
| Small | DM Sans | 400 Regular | 14px | 0 | Captions, metadata, footnotes |
| Label | DM Sans | 500 Medium | 11px | 0.10em | Navigation, tags, system labels (uppercase) |
| Code | DM Mono | 400 Regular | 14px | 0 | Technical content |

### CSS Type Tokens

```css
/* Font families */
--font-sans: 'DM Sans', system-ui, sans-serif;
--font-mono: 'DM Mono', monospace;

/* Weights */
--weight-light:    300;
--weight-regular:  400;
--weight-medium:   500;
--weight-semibold: 600;

/* Tracking */
--track-display: 0.08em;
--track-heading: 0.04em;
--track-label:   0.10em;

/* Line heights */
--leading-tight:  1.15;
--leading-heading: 1.3;
--leading-body:   1.75;
```

---

## Typography Principles

### 1. Light weights lead

300 (Light) is the default for display and headline text. 400 (Regular) for body. 500 (Medium) reserved for labels and UI elements. Bold weights (600+) are used only in exceptional cases — they conflict with the brand's quiet confidence.

### 2. Spacious letter-spacing is structural

The generous tracking applied to display and headline text is intentional. It creates the open, breathable quality that defines the brand. Do not reduce tracking to make text fit — adjust the size or break the line instead.

### 3. All-caps is functional, not decorative

Uppercase text is used for:
- Navigation items
- Section labels (e.g., "A-Side", "Typography")
- System metadata (versions, categories, tags)
- Short interface labels

It is **not** used for headlines, body copy, or expressive text. All-caps at scale reads as demanding — it conflicts with the brand's invitational character.

### 4. Typography invites rather than demands

The overall typographic system should make the reader feel welcomed, not lectured. This means:
- Adequate line height (1.7–1.75 for body)
- Comfortable line length (60–75 characters for body)
- Text that doesn't feel crowded or compressed
- Avoid centered body copy at length — it creates reading friction

### 5. DM Mono is technical-only

DM Mono signals "this is data or code." Using it for marketing copy, callouts, or creative text sends the wrong signal — it feels overly technical and removes warmth.

---

## A-Side vs B-Side Typography

The same type system applies to both sides. What changes is the color and visual weight of the type in context.

**A-Side:** Text in Charcoal (`#1A1918`) on Cream (`#F3F2EE`). Calm, precise, high contrast. The type feels grounded and structural.

**B-Side:** Text in Mist (`#E8E4F4`) on Void (`#080612`). Slightly soft, luminous. The type feels like it floats in the environment — part of the flow rather than imposed on it.

In both cases, the same font, the same scale, the same tracking. The context changes the feeling.

---

## What to Avoid

| Avoid | Why |
|-------|-----|
| Bold weights (700+) for headlines | Conflicts with quiet confidence — reads as aggressive |
| Condensed or compressed variants | Removes the spacious, breathable quality |
| Decorative or display fonts | The mark's letterforms are the only display statement FNB makes |
| Tight letter-spacing (negative tracking) | Conflicts with the brand's open, invitational character |
| Centered long-form body copy | Creates reading friction — undermines the human connection |
| Multiple font families in one piece | DM Sans + DM Mono only. Introducing a third family fragments the system |

---

## Further Reading

- [Color System](./colors.md) — color tokens for type on each side
- [Identity System](./identity.md) — when to apply A-Side vs B-Side type treatment
