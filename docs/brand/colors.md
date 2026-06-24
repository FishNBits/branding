# Color System

FNB uses two distinct palettes — one for each side of the identity. The palettes are never mixed within a single piece.

**Core mandate:** Avoid oversaturated neon and aggressive cyberpunk aesthetics.

---

## A-Side Palette: Structural Tones

Neutral, structural tones that communicate confidence without coldness. Breathable, human, precise.

| Name | Hex | RGB | Token | Role |
|------|-----|-----|-------|------|
| Cream | `#F3F2EE` | 243, 242, 238 | `a-cream` | Primary background |
| Fog | `#ECEAE5` | 236, 234, 229 | `a-fog` | Surface, secondary bg |
| Stone | `#D4D1CB` | 212, 209, 203 | `a-stone` | Borders, dividers |
| Slate | `#4A4845` | 74, 72, 69 | `a-slate` | Secondary text, labels |
| Charcoal | `#1A1918` | 26, 25, 24 | `a-charcoal` | Primary text, logo mark |
| Sage | `#8BA08B` | 139, 160, 139 | `a-sage` | Neutral accent |
| Blush | `#D946EF` | 217, 70, 239 | `a-blush` | Logo wordmark accent only |

### A-Side Usage Rules

- **Cream is the default canvas.** Use Fog for surfaces that need differentiation (cards, sections).
- **Charcoal for all primary text.** Avoid pure black — it's too harsh for the brand's warmth.
- **Sage adds life without drawing attention.** Use it for decorative accents, subtle dividers, structural highlights.
- **Blush is used sparingly.** It appears on the logo wordmark ("FISH N BITS") and in rare accent moments. It should never dominate.
- **No gradients in A-Side contexts.** The palette should feel stable, grounded, structural.

### CSS Custom Properties — A-Side

```css
:root[data-mode="a"] {
  --color-bg:          #F3F2EE;
  --color-surface:     #ECEAE5;
  --color-border:      #D4D1CB;
  --color-text:        #1A1918;
  --color-text-muted:  #4A4845;
  --color-accent:      #8BA08B;
  --color-vivid:       #D946EF;
}
```

---

## B-Side Palette: Luminous Gradients

Subtle, luminous gradients with ambient depth. Colors flow continuously — indigo through violet into azure. Warm electric accents extend the system for select high-energy moments without becoming harsh or neon.

| Name | Hex | RGB | Token | Role |
|------|-----|-----|-------|------|
| Void | `#080612` | 8, 6, 18 | `b-void` | Primary background |
| Deep | `#0D0A1C` | 13, 10, 28 | `b-deep` | Surface, card backgrounds |
| Indigo | `#1E1040` | 30, 16, 64 | `b-indigo` | Mid tone, containers |
| Violet | `#4A2C8A` | 74, 44, 138 | `b-violet` | Primary accent |
| Iris | `#7B5DB5` | 123, 93, 181 | `b-iris` | Secondary accent |
| Lavender | `#A78BFA` | 167, 139, 250 | `b-lavender` | Highlight, glow, interactive |
| Azure | `#60A5FA` | 96, 165, 250 | `b-azure` | Blue accent, flow traces |
| Mist | `#E8E4F4` | 232, 228, 244 | `b-mist` | Text on dark backgrounds |

### Flow Expansion: Electric Accents

Introduced in v1.1 for high-energy B-Side moments: glitch states, social content, and late-night programming.

| Name | Hex | RGB | Token | Role |
|------|-----|-----|-------|------|
| Pulse Magenta | `#FF2D9B` | 255, 45, 155 | `b-pulse-magenta` | High-energy accent, glow, glitch states |
| Coral | `#FF6B5D` | 255, 107, 93 | `b-coral` | Warm accent, social and event moments |
| Amber | `#FFB23E` | 255, 178, 62 | `b-amber` | Warm highlight, ambient glow |

Layer these colors over the indigo base. Use them as accents and glow, never as flat fills across whole surfaces.

### B-Side Usage Rules

- **Void is the default canvas.** Deep for surfaces that need separation.
- **Mist for all body text.** Pure white reads too stark — Mist maintains warmth.
- **Gradients flow organically.** No hard color stops. Colors blend continuously, as if the background is alive.
- **Lavender and Azure work together** — use Lavender for warmth, Azure for energy. Avoid both at full opacity simultaneously.
- **Shadow and glow** should use the palette colors, not pure black or white. Violet glows (`rgba(74,44,138,0.4)`) work well for depth.
- **Electric accents are contextual.** Reserve Pulse Magenta, Coral, and Amber for high-energy B-Side work; they do not replace the core palette.

### B-Side Gradient Specifications

**Flow Primary** — hero backgrounds, full-bleed sections
```css
background: linear-gradient(135deg, #080612 0%, #1E1040 40%, #4A2C8A 70%, #60A5FA 100%);
```

**Flow Ambient** — atmospheric depth overlay (layered over Void)
```css
background:
  radial-gradient(ellipse at 30% 60%, rgba(74,44,138,0.4) 0%, transparent 60%),
  radial-gradient(ellipse at 70% 30%, rgba(96,165,250,0.2) 0%, transparent 50%);
```

**Flow Chaos** — high-energy and glitch contexts
```css
background: linear-gradient(115deg, #FF2D9B 0%, #7B5DB5 45%, #60A5FA 75%, #FFB23E 100%);
```

**Iris Sweep** — horizontal banners, dividers, section separators
```css
background: linear-gradient(90deg,
  transparent 0%,
  #4A2C8A 30%,
  #7B5DB5 60%,
  #60A5FA 80%,
  transparent 100%
);
```

### CSS Custom Properties — B-Side

```css
:root[data-mode="b"] {
  --color-bg:          #080612;
  --color-surface:     #0D0A1C;
  --color-border:      #1E1040;
  --color-text:        #E8E4F4;
  --color-text-muted:  #9B86C8;
  --color-accent:      #7B5DB5;
  --color-vivid:       #A78BFA;
  --color-blue:        #60A5FA;
  --color-pulse:       #FF2D9B;
  --color-coral:       #FF6B5D;
  --color-amber:       #FFB23E;
}
```

---

## Restricted Colors

These oversaturated colors are explicitly prohibited in all FNB applications. The sanctioned electric accents above are deliberately warmer and more controlled.

| Color | Hex | Reason |
|-------|-----|--------|
| Hot Pink | `#FF007F` | Overly aggressive, conflicts with brand warmth |
| Neon Green | `#00FF41` | Cyberpunk register — not aligned with brand tone |
| Electric Yellow | `#FFFF00` | Oversaturated, lacks sophistication |
| Aggressive Cyan | `#00FFFF` | Too synthetic, reduces emotional warmth |

**Why:** These colors undermine the quiet confidence and human warmth central to FNB's identity. The B-Side palette achieves luminosity and energy through subtlety — not through oversaturation. The restricted colors belong to a visual register that FNB deliberately moves away from.

---

## Accessibility

- All A-Side text (Charcoal on Cream) meets WCAG AA contrast requirements (minimum 4.5:1 for body text)
- All B-Side text (Mist on Void) meets WCAG AA contrast requirements
- Interactive states must maintain visible contrast — use Lavender or Azure highlights with sufficient opacity
- Never use Sage or Stone as the only differentiation for interactive elements — supplement with shape or label

---

## Further Reading

- [Typography](./typography.md) — how color tokens interact with type
- [Identity System](./identity.md) — which palette to use and when
- [brand-kit.json](../../brand-kit.json) — full machine-readable color data including RGB values
