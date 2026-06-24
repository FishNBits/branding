# brand-kit.json — Reference & Usage

The `brand-kit.json` file is the machine-readable version of the complete FNB brand system. It is designed to be consumed by AI agents, internal tooling, design systems, and any other system that needs structured access to brand data.

**File:** [`brand-kit.json`](../../brand-kit.json)
**Download:** [Latest Release](https://github.com/FishNBits/branding/releases/latest)
**View interactively:** [Brand Kit Page → `brand-kit.json` button](https://fishnbits.github.io/branding/)

---

## Schema Overview

```
brand-kit.json
├── brand              Brand metadata (name, version, repo)
├── philosophy         Mission, three pillars, Authority+Warmth balance
├── identity           One Identity, Two Expressions — A-Side and B-Side
│   └── sides
│       ├── a-side     Current: character, tone, applications, rules
│       └── b-side     Flow: character, tone, applications, rules
├── colors
│   ├── a-side         Structural tones palette (7 colors with hex, RGB, token, usage)
│   ├── b-side         Luminous palette (8 core colors + electric accents + gradients)
│   └── restricted     Colors to avoid + rationale
├── typography         Type families, scale, weights, principles
├── logos              Variations, file paths, usage rules
├── motion             A-Side and B-Side motion states, CSS tokens
├── diagnosticMatrix   Side-by-side comparison across 6 dimensions
├── voice              A-Side and B-Side voice registers, examples, avoidances
└── skills             Available agent skills with file paths and raw URLs
```

---

## Top-Level Fields

### `brand`

```json
{
  "name": "Fish N Bits",
  "abbreviation": "FNB",
  "tagline": "Navigators of Invisible Worlds",
  "version": "1.1",
  "released": "2026-06",
  "repository": "https://github.com/FishNBits/branding"
}
```

### `colors.a-side.palette`

Each color entry follows this shape:

```json
{
  "name": "Cream",
  "token": "a-cream",
  "hex": "#F3F2EE",
  "rgb": "243, 242, 238",
  "usage": "Primary background"
}
```

### `colors.b-side.gradients`

Each gradient entry:

```json
{
  "name": "Flow Primary",
  "description": "Continuous flowing organic gradient — used for B-side hero backgrounds",
  "css": "linear-gradient(135deg, #080612 0%, #1E1040 40%, #4A2C8A 70%, #60A5FA 100%)"
}
```

### `colors.b-side.electricAccents`

The v1.1 Flow expansion adds three contextual accents for high-energy B-Side work. Each entry uses the same color shape as the core palette. These colors are for accents and glow over the indigo base, not full-surface fills.

### `diagnosticMatrix.dimensions`

Array of dimension objects:

```json
{
  "name": "Tone",
  "a-side": "Quiet confidence, precision",
  "b-side": "Alive, responsive, expressive"
}
```

### `skills.available`

Each skill entry:

```json
{
  "id": "brand-voice",
  "name": "Brand Voice",
  "description": "Write and evaluate content in the FNB voice...",
  "file": "skills/brand-voice.md",
  "rawUrl": "https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md"
}
```

---

## Usage Examples

### Fetch in JavaScript

```javascript
const brandKit = await fetch('https://raw.githubusercontent.com/FishNBits/branding/main/brand-kit.json')
  .then(r => r.json());

// Get A-Side colors
const aSideColors = brandKit.colors['a-side'].palette;

// Get the Flow Primary gradient
const flowGradient = brandKit.colors['b-side'].gradients
  .find(g => g.name === 'Flow Primary');

console.log(flowGradient.css);
// linear-gradient(135deg, #080612 0%, #1E1040 40%, #4A2C8A 70%, #60A5FA 100%)
```

### Load in Python

```python
import requests

brand = requests.get(
    'https://raw.githubusercontent.com/FishNBits/branding/main/brand-kit.json'
).json()

# Get all B-side hex values
b_colors = {c['name']: c['hex'] for c in brand['colors']['b-side']['palette']}
print(b_colors)
# {'Void': '#080612', 'Deep': '#0D0A1C', 'Indigo': '#1E1040', ...}
```

### Provide to an AI Agent

```
Here is the complete FNB brand system as JSON. Use it to answer brand questions and make design decisions:

{paste brand-kit.json content}

Based on this, help me choose the correct color palette for an investor presentation.
```

Or use the raw URL directly if your agent supports URL-based context:

```
Load the FNB brand system from:
https://raw.githubusercontent.com/FishNBits/branding/main/brand-kit.json

Then help me determine which brand expression to use for our upcoming event.
```

### Build a Design Token File

```javascript
const brandKit = require('./brand-kit.json');

const tokens = {};

// A-Side tokens
brandKit.colors['a-side'].palette.forEach(color => {
  tokens[`color-${color.token}`] = color.hex;
});

// B-Side tokens
brandKit.colors['b-side'].palette.forEach(color => {
  tokens[`color-${color.token}`] = color.hex;
});

// Typography weights
Object.entries(brandKit.typography.primary.weights).forEach(([name, value]) => {
  tokens[`font-weight-${name}`] = value;
});
```

---

## Versioning

The JSON file is versioned alongside the repository. Check `brand.version` to confirm you're working with the correct version. Breaking changes (e.g., renamed keys) will increment the major version.

Current version: `1.1`

---

## Further Reading

- [Agent Skills Guide](./agent-skills.md) — how to use the structured AI skills
- [Brand Kit Page](https://fishnbits.github.io/branding/) — interactive JSON viewer with download
- [Latest Release](https://github.com/FishNBits/branding/releases/latest) — download the JSON
