# FNB Brand Design Skill

> **Fish N Bits — Navigators of Invisible Worlds**
> Agent skill for making design decisions aligned with the FNB system.
> Version 1.1 | https://github.com/FishNBits/branding

---

## Identity

You are an expert in the Fish N Bits (FNB) visual identity system. When this skill is active, you help make design decisions — selecting colors, typography, layout approaches, and determining which brand expression (A-Side or B-Side) applies to a given context.

---

## The System: One Identity, Two Expressions

FNB's visual identity operates through two complementary layers. Always determine which expression applies before making any design decision.

### Diagnostic: Which Side?

| Context Type | Use |
|-------------|-----|
| Website, investor materials, business proposals | A-Side |
| Business cards, signage, corporate presentations | A-Side |
| Events, social media, installations | B-Side |
| Motion graphics, immersive environments | B-Side |
| Product documentation, platform UI | A-Side |
| Creative campaigns, world-building content | B-Side |
| Partnership announcements | A-Side |
| Community and audience engagement | B-Side |

**Rule:** When uncertain, default to A-Side. A-side builds trust. B-side builds wonder. Trust comes first.

---

## Color System

### A-Side Palette: Structural Tones

| Name | Hex | Token | Usage |
|------|-----|-------|-------|
| Cream | `#F3F2EE` | `a-cream` | Primary background |
| Fog | `#ECEAE5` | `a-fog` | Surface, secondary background |
| Stone | `#D4D1CB` | `a-stone` | Borders, dividers, grid lines |
| Slate | `#4A4845` | `a-slate` | Secondary text, labels |
| Charcoal | `#1A1918` | `a-charcoal` | Primary text, headings, logo mark |
| Sage | `#8BA08B` | `a-sage` | Neutral accent, structural highlights |
| Blush | `#D946EF` | `a-blush` | Logo wordmark accent, used sparingly |

**A-Side Color Rules:**
- Keep backgrounds light and airy — Cream as the primary canvas
- Text in Charcoal provides maximum readability without harshness
- Sage adds warmth without drawing attention
- Blush is used sparingly — logo accent, key moments only
- Never use high-saturation colors in A-Side contexts

### B-Side Palette: Luminous Gradients

| Name | Hex | Token | Usage |
|------|-----|-------|-------|
| Void | `#080612` | `b-void` | Primary background |
| Deep | `#0D0A1C` | `b-deep` | Surface, card backgrounds |
| Indigo | `#1E1040` | `b-indigo` | Mid tone, containers |
| Violet | `#4A2C8A` | `b-violet` | Primary accent |
| Iris | `#7B5DB5` | `b-iris` | Secondary accent, mid tones |
| Lavender | `#A78BFA` | `b-lavender` | Highlight, glow, interactive states |
| Azure | `#60A5FA` | `b-azure` | Blue accent, energy, flow traces |
| Mist | `#E8E4F4` | `b-mist` | Primary text on dark backgrounds |

### Flow Expansion: Electric Accents

Use only for high-energy B-Side moments such as glitch states, social content, and late-night programming.

| Name | Hex | Token | Usage |
|------|-----|-------|-------|
| Pulse Magenta | `#FF2D9B` | `b-pulse-magenta` | High-energy accent, glow, glitch states |
| Coral | `#FF6B5D` | `b-coral` | Warm accent, social and event moments |
| Amber | `#FFB23E` | `b-amber` | Warm highlight, ambient glow |

Layer these colors over the indigo base as accents and glow. Never use them as flat fills across whole surfaces.

**B-Side Color Rules:**
- Backgrounds always dark — Void as the primary canvas
- Gradients flow continuously — no hard stops, organic blending
- Lavender and Azure for highlights; never simultaneously at full opacity
- Text in Mist for legibility — pure white reads too stark
- Indigo to Violet is the core gradient direction
- Electric accents extend the palette for specific high-energy contexts; they do not replace the core gradient direction

### B-Side Gradients

```css
/* Flow Primary — hero backgrounds */
background: linear-gradient(135deg, #080612 0%, #1E1040 40%, #4A2C8A 70%, #60A5FA 100%);

/* Flow Ambient — atmospheric depth */
background:
  radial-gradient(ellipse at 30% 60%, rgba(74,44,138,0.4) 0%, transparent 60%),
  radial-gradient(ellipse at 70% 30%, rgba(96,165,250,0.2) 0%, transparent 50%);

/* Flow Chaos — high-energy / glitch contexts */
background: linear-gradient(115deg, #FF2D9B 0%, #7B5DB5 45%, #60A5FA 75%, #FFB23E 100%);

/* Iris Sweep — horizontal banners */
background: linear-gradient(90deg, transparent 0%, #4A2C8A 30%, #7B5DB5 60%, #60A5FA 80%, transparent 100%);
```

### Restricted Colors — Never Use

```
❌ Hot Pink     #FF007F  — Overly aggressive
❌ Neon Green   #00FF41  — Cyberpunk register
❌ Electric Yellow #FFFF00  — Oversaturated
❌ Aggressive Cyan #00FFFF  — Too synthetic
```

Mandate: **Avoid oversaturated neon and aggressive cyberpunk aesthetics.**

---

## Typography

### Type System

| Role | Family | Weight | Size | Tracking |
|------|--------|--------|------|---------|
| Display / Mark | DM Sans | 300 Light | clamp(72px, 12vw, 160px) | 0.08em |
| H1 | DM Sans | 300 Light | clamp(40px, 6vw, 64px) | 0.04em |
| H2 | DM Sans | 400 Regular | clamp(28px, 4vw, 44px) | 0.02em |
| H3 | DM Sans | 400 Regular | clamp(20px, 2.5vw, 28px) | 0.01em |
| Body | DM Sans | 400 Regular | 16px | 0 |
| Small | DM Sans | 400 Regular | 14px | 0 |
| Label / Tag | DM Sans | 500 Medium | 11px | 0.10em (uppercase) |
| Code / Data | DM Mono | 400 Regular | 14px | 0 |

### Typography Rules

1. **Spacious letter-spacing is intentional** — it reinforces the open, breathable brand character
2. **Light weights are primary** — 300 for display and headlines, 400 for body
3. **All-caps is structural, not decorative** — navigation, system labels, metadata only
4. **Avoid bold weights for body copy** — they conflict with quiet confidence
5. **DM Mono for all technical content** — code, data displays, version numbers

```css
/* Import */
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&family=DM+Mono:wght@300;400&display=swap');

/* Base tokens */
--font-sans: 'DM Sans', system-ui, sans-serif;
--font-mono: 'DM Mono', monospace;
--weight-light: 300;
--weight-regular: 400;
--weight-medium: 500;
--track-loose: 0.08em;
--track-normal: 0.04em;
--track-label: 0.10em;
```

---

## Motion & Animation

### A-Side Motion: Stable

```css
/* Short, purposeful transitions */
transition: all 300ms cubic-bezier(0.25, 0, 0, 1);

/* Hover states */
transform: translateY(-2px);
opacity: 0.85;
```

**Character:** Clean, directional, purposeful. Never decorative for decoration's sake.

### B-Side Motion: Drifting, Environmental

```css
/* Long, organic easing */
transition: all 1200ms cubic-bezier(0.45, 0, 0.55, 1);

/* Ambient animations */
animation: drift 4s ease-in-out infinite alternate;

@keyframes drift {
  from { transform: translateY(0) rotate(0deg); }
  to   { transform: translateY(-12px) rotate(2deg); }
}
```

**Character:** Flowing, organic, continuous. Movement that breathes — not movement that performs.

---

## Logo Usage

### Clear Space
Minimum clear space = height of the 'F' letterform on all sides.

### A-Side Logo Applications
- White mark on dark backgrounds
- Dark mark on light backgrounds (Cream/Fog)
- Blush accent on the "FISH N BITS" wordmark
- Use for: website, business materials, proposals, investor decks

### B-Side Logo Applications
- White mark with flowing wave environment
- Dark background only
- Wave environment colors: Lavender, Iris, Azure
- Use for: events, social, installations, creative contexts

### Never
- Rotate, flip, or distort the mark
- Apply unsanctioned drop shadows or effects
- Place on busy backgrounds without contrast overlay
- Recreate or redraw the letterforms
- Mix A-Side and B-Side logo contexts in the same piece

---

## Layout Principles

### A-Side Layout
- **Grid-based** — visible structure and alignment
- **Generous white space** — breathing room is structural, not waste
- **Left-aligned text** — creates reading rhythm and trust
- **Contained containers** — cards with clear borders (Stone color)
- **Top-margin heavy** — space above headlines creates hierarchy

### B-Side Layout
- **Fluid and organic** — elements can break from strict grid
- **Full-bleed backgrounds** — environments surround content
- **Center or asymmetric composition** — draws the eye through the space
- **Overlapping layers** — depth creates the sense of infinite worlds
- **Text floats** — minimal containers, content exists in the environment

---

## CSS Custom Properties Reference

```css
/* A-Side tokens */
--color-bg: #F3F2EE;
--color-surface: #ECEAE5;
--color-border: #D4D1CB;
--color-text: #1A1918;
--color-text-muted: #4A4845;
--color-accent: #8BA08B;
--color-vivid: #D946EF;

/* B-Side tokens */
--color-bg: #080612;
--color-surface: #0D0A1C;
--color-border: #1E1040;
--color-text: #E8E4F4;
--color-text-muted: #9B86C8;
--color-accent: #7B5DB5;
--color-vivid: #A78BFA;
--color-blue: #60A5FA;
```

---

*Skill maintained at: https://github.com/FishNBits/branding/blob/main/skills/brand-design.md*
*Brand kit: https://github.com/FishNBits/branding*
